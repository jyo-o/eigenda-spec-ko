
# 라이프사이클 단계

롤업과 EigenDA 사이의 안전한 상호작용은 세 가지 별개의 시스템 흐름으로 구성된다.

1. [**분산 전송 (Dispersal)**](#secure-dispersal): DA 네트워크에 페이로드 데이터를 제출
2. [**조회 (Retrieval)**](#secure-retrieval): DA 네트워크에서 페이로드 데이터를 가져옴
3. **검증 (Verification)**: 데이터 가용성의 무결성과 쿼럼 (quorum) 기반 인증을 보장. 검증이 어디서 어떻게 수행되는지는 통합 구현 방식에 따라 달라진다. 예:
    - *페시미스틱 검증 (Pessimistic Verification)*: `DACert`가 시퀀서 (sequencer) 인박스 (inbox)에 포함되기 전 사전 검사로서 검증되는 경우
    - *옵티미스틱 검증 (Optimistic Verification)*: `DACert`가 최악의 경우 챌린지에서만 검증되는 경우


## 안전한 분산 전송 (Secure Dispersal)

### 다이어그램
![image.png](../../assets/integration/secure-blob-dispersal.png)


### 시스템 흐름
1. *[EigenDA Client](../../glossary.md#eigenda-client)*가 원시 [payload](./3-data-structs.md#payload) 바이트를 받아 [blob](./3-data-structs.md#blob)으로 [변환](#payload-to-blob-encoding)한다.

2. ETH RPC 노드에서 가져온 `latest_block_number` (lbn)를 사용해, *[EigenDA Client](../../glossary.md#eigenda-client)*는 router를 호출하여 EigenDA 디스퍼서가 반환할 `reference_block_number` (rbn)에 *가장 가능성 높게* 커밋될 (만약 [`EigenDACertVerifierRouter`](./4-contracts.md#eigendacertverifierrouter)를 사용한다면) `EigenDACertVerifier` [contract](./4-contracts.md#eigendacertverifier) 주소를 얻는다.

3. `verifier`를 사용해 *[EigenDA Client](../../glossary.md#eigenda-client)*는 `required_quorums`를 가져와 disperser 요청의 일부로 [`BlobHeader`](./3-data-structs.md#blobheader)에 임베드한다.

4. *[EigenDA Client](../../glossary.md#eigenda-client)*는 `DisperseBlob` [endpoint](./../../protobufs/generated/disperser_v2.md#disperserv2disperser_v2proto###disperser)를 통해 페이로드 블롭 요청을 EigenDA 디스퍼서에 제출하고 [`BlobStatusReply`](../../protobufs/generated/disperser_v2.md#blobstatusreply) (BSR)를 폴링한다.

5. 디스퍼서의 `GetBlobStatus` [endpoint](./../../protobufs/generated/disperser_v2.md#disperserv2disperser_v2proto###disperser)를 쿼리하면서, *[EigenDA Client](../../glossary.md#eigenda-client)*는 임계값을 가져오기 위해 `BlobStatusReply`에서 반환된 rbn을 사용해 디스퍼서가 실시간으로 업데이트하는 confirmation threshold를 주기적으로 검사한다. ([ref](#blob-dispersal-with-eigenda-disperser))

6. confirmation threshold가 충족되면, *[EigenDA Client](../../glossary.md#eigenda-client)*는 `verifier`의 `certVersion()` 메서드를 호출해 `cert_version`을 얻고, 이 `cert_version`을 사용해 어떤 인증서 표현을 사용할지 결정해 `DACert`를 구조화된 ABI 바인딩 타입으로 변환한다. ([ref](#blobstatusreply-→-cert))

7. *[EigenDA Client](../../glossary.md#eigenda-client)*는 그 후 `verifier`의 `checkDACert` 함수를 호출해 ABI 인코딩된 cert 바이트를 전달한다. 이 함수는 온체인 cert 검증 [logic](./6-secure-integration.md#2-cert-validation)을 수행하고 uint `verification_status_code`를 반환한다.

8. `verification_status_code`를 사용해 *[EigenDA Client](../../glossary.md#eigenda-client)*는 다음 중 무엇을 할지 결정한다.
   - 인증서를 (즉, `CertV2Lib.StatusCode.SUCCESS`) *Rollup Batcher*에 반환, 또는
   - 다른 status code가 반환된 경우 [Failover](#failover-to-native-rollup-da).

### 페이로드를 블롭으로 인코딩

이 단계는 eigenda-proxy 내부에서 일어난다. 프록시가 Rollup Domain과 Data Availability Domain 사이의 "브릿지" 역할을 하기 때문이다([lifecycle](./2-rollup-payload-lifecycle.md) 다이어그램 참고).

`payload`는 임의의 바이트 배열로 구성된다. DisperseBlob 엔드포인트는 인코딩된 bn254 필드 원소 배열이어야 하는 `blob`을 받는다.


### Disperser 폴링

[`DisperseBlob`](../../protobufs/generated/eigenda-protos.md#disperser) 메서드는 `blob`과 `blob_header`를 입력으로 받는다. `blob_header`의 해시([`blobKey`](./3-data-structs.md#blobkey-blob-header-hash)로 알려짐)가 분산 전송 상태를 추적하기 위한 고유 식별자 역할을 한다. 내부적으로 디스퍼서는 다음 단계를 수행한다.

1. **배치화**: 블롭이 다른 블롭들과 함께 머클 트리로 집계된다.
2. **Reed-Solomon 인코딩**: 블롭이 결함 허용성을 위해 청크들로 소거 부호화된다.
3. **밸리데이터로의 분산 전송**: 청크들이 필요한 쿼럼 설정에 따라 EigenDA 밸리데이터 노드들로 분배된다.
4. **서명 수집**: 디스퍼서가 참여 밸리데이터들로부터 BLS 서명을 수집한다.
5. **상태 보고**: 진행 상황 또는 종결 상태를 반영하기 위해 `BlobStatusReply`가 클라이언트에 반환된다.

디스퍼서는 노드로 분산 전송하기 전에 몇 초간 블롭을 배치로 묶기 때문에, 전체 분산 전송 과정은 10초를 초과할 수 있다. 이러한 이유로 API는 두 개의 관련 메서드를 가진 비동기 형태로 설계되었다.

```protobuf
// Async call which queues up the blob for processing and immediately returns.
rpc DisperseBlob(DisperseBlobRequest) returns (DisperseBlobReply) {}
// Polled for the blob status updates, until a terminal status is received
rpc GetBlobStatus(BlobStatusRequest) returns (BlobStatusReply) {}


// Intermediate states: QUEUED, ENCODED, GATHERING_SIGNATURES
// Terminal states: UNKNOWN, COMPLETE, FAILED
enum BlobStatus {
  UNKNOWN = 0; // functionally equivalent to FAILED but for unknown unknown bugs
  QUEUED = 1; // Initial state after a DisperseBlob call returns
  ENCODED = 2; // Reed-Solomon encoded into chunks ready to be dispersed to DA Nodes
  GATHERING_SIGNATURES = 3; // blob chunks are actively being transmitted to validators
  COMPLETE = 4; // blob has been dispersed and attested by DA nodes
  FAILED = 5;
}
```

성공적인 *DisperseBlob* RPC 호출 후, 디스퍼서는 `BlobStatus.QUEUED`를 반환한다. 유효한 `BlobStatusResponse`를 얻으려면 종결 상태에 도달할 때까지 *GetBlobStatus* RPC [endpoint](./../../protobufs/generated/disperser_v2.md#disperserv2disperser_v2proto###disperser)를 폴링해야 한다.

`BlobStatus.GATHERING_SIGNATURES`가 반환되면 `BlobStatusReply`에 `signed_batch`와 `blob_verification_info` 필드가 존재한다. 이를 사용해 `DACert`를 구성할 수 있으며, 이는 `EigenDACertVerifier` 컨트랙트에 저장된 설정 임계값 파라미터에 대해 즉시 검증될 수 있다. 검증을 통과하면 인증서를 일찍 받아들일 수 있다. 검증에 실패하면 폴링을 계속해야 한다.

`BlobStatus.COMPLETE`가 반환되면, 이는 디스퍼서가 보통 타임아웃에 도달했거나 문제를 만나서 추가 서명 수집을 중단했음을 의미한다. `signed_batch`와 `blob_verification_info` 필드는 채워져 있고 `DACert`를 구성하는 데 사용할 수 있지만, 임계값 파라미터에 비해 충분한 양의 서명이 수집되지 않았다면 `DACert`는 여전히 무효일 수 있다.

다른 종결 상태는 실패를 나타내며, 새로운 블롭 분산 전송이 필요하다.

#### 네이티브 롤업 DA로의 Failover

*Proxy*는 `BlobStatus.UNKNOWN`, `BlobStatus.FAILED`, `BlobStatus.COMPLETE`(임계값 검사가 실패한 경우)에 대해 분산 전송을 `n`회 재시도하도록 설정할 수 있으며, 그 이후 롤업으로 `503` HTTP 상태 코드를 반환한다. 롤업 배처는 이를 사용해 EthDA나 네이티브 롤업 DA(예: arbitrum anytrust)로 failover할 수 있다.

*Proxy*는 *Disperser*에 대한 분산 전송은 성공하지만 `EigenDACertVerifier` 컨트랙트에 대한 검증이 실패한 경우(즉, status code가 `SUCCESS`가 아닌 경우) `503 Service Unavailable` 상태 코드를 반환한다.


*OP 구현에 대한 자세한 내용은 [here](https://github.com/ethereum-optimism/specs/issues/434), Arbitrum에 대한 자세한 내용은 [here](https://hackmd.io/@epociask/SJUyIZlZkx)를 참고하라.*

### BlobStatusReply → Cert (블롭 상태 응답 → 인증서)

> **구현 노트**: EigenDA 스펙이 의무화하지는 않지만, 디스퍼서가 cert를 직접 반환하지 않으므로 클라이언트는 현재 `BlobStatusReply`의 필드들로부터 `DACert`를 재구성해야 한다. 이 변환은 [Ultra High Res Diagram](../spec.md#ultra-high-resolution-diagram)에서 시각화되어 있다.

업데이트된 구현에서는 `CertBuilder`가 [`OperatorStateRetriever`](./4-contracts.md#eigenda-managed-contracts) 컨트랙트와 직접 통신하여 DA Cert를 구성한다. 이 컨트랙트는 오퍼레이터 스테이크 상태에 대한 필요한 정보를 제공한다. 이 접근법은 인증서 검증을 위한 정확한 온체인 데이터를 보장한다. 다음 의사코드가 이 과정을 보여준다.

```python
class DACert:
    batch_header: any
    blob_verification_proof: any
    nonsigner_stake_sigs: any
    cert_version: uint8
    signedQuorumNumbers: bytes

def get_da_cert(blob_header_hash, operator_state_retriever, cert_version_uint8) -> DACert:
    """
    DA Cert construction pseudocode with OperatorStateRetriever
    @param blob_header_hash: key used for referencing blob status from disperser
    @param operator_state_retriever: ABI contract binding for retrieving operator state data
    @param cert_version_uint8: uint8 version of the certificate format to use
    @return DACert: EigenDA certificate used by rollup 
    """
    # Call the disperser for the info needed to construct the cert
    blob_status_reply = disperser_client.get_blob_status(blob_header_hash)
    
    # Validate the blob_header received, since it uniquely identifies
    # an EigenDA dispersal.
    blob_header_hash_from_reply = blob_status_reply.blob_verification_info.blob_certificate.blob_header.Hash()
    if blob_header_hash \!= blob_header_hash_from_reply:
        throw/raise/panic
    
    # Extract first 2 cert fields from blob status reply
    batch_header = blob_status_reply.signed_batch.batch_header
    blob_verification_proof = blob_status_reply.blob_verification_info
    
    # Get the reference block number from the batch header
    reference_block_number = batch_header.reference_block_number
    
    # Get quorum IDs from the blob header
    quorum_numbers = blob_verification_info.blob_certificate.blob_header.quorum_numbers
    
    # Retrieve operator state data directly from the OperatorStateRetriever contract
    operator_states = operator_state_retriever.getOperatorState(
        reference_block_number,
        quorum_numbers,
        blob_status_reply.signed_batch.signatures
    )
    
    # Construct NonSignerStakesAndSignature using the operator state data
    nonsigner_stake_sigs = construct_nonsigner_stakes_and_signature(
        operator_states,
        blob_status_reply.signed_batch.signatures
    )

    signed_quorum_numbers = blob_status_reply.signed_batch.quorum_numbers
    
    return DACert(batch_header, blob_verification_proof, nonsigner_stake_sigs, cert_version_uint8, signed_quorum_numbers)
```


## 안전한 조회 (Secure Retrieval)

### 시스템 다이어그램
![image.png](../../assets/integration/secure-blob-retrieval.png)


### 시스템 흐름

1. *Rollup Node*가 *Proxy*의 `/get` 엔드포인트를 쿼리해 인코딩된 DA 커미트먼트와 연관된 배치 내용을 가져온다.

2. *Proxy*는 DA 커미트먼트의 `cert_version`을 디코딩하고, `cert_version` ⇒ `cert_abi_struct`라는 내부 매핑을 사용해 구조화된 바인딩 cert 타입으로 역직렬화한다.

3. *Proxy*는 ABI 인코딩된 cert 바이트를 `checkDAcert` 메서드를 통해 `EigenDACertVerifier` 읽기 호출에 제출하며, 이는 `verification_status_code`를 반환한다.

4. *Proxy*는 인증서 유효성을 인지하는 방법을 이해하기 위해 `verification_status_code`를 해석한다. 검증이 실패하면 *Proxy*는 HTTP **418 I'm a teapot** 상태 코드를 반환하며, 이는 보안 롤업이 인증서를 무시하고 도출 파이프라인에서 빈 배치로 처리해야 함을 알린다.

5. 인증서가 유효하다고 가정하면, *Proxy*는 EigenDA [retrieval paths](#retrieval-paths)에 기본 블롭 내용을 쿼리한다.

6. 가져온 후 *Proxy*는 변조 저항성을 보장하기 위해 블롭의 KZG 커미트먼트를 검증한다(즉, EigenDA에서 반환된 것이 분산 전송 시 커밋된 것과 일치하는지 확인).

7. *Proxy*는 기본 블롭을 `payload` 타입으로 [디코딩](#decoding)하여 *Rollup Node*에 반환한다.

### 조회 경로

블롭 조회 경로는 두 가지가 있다.

1. **탈중앙화 조회:** 밸리데이터로부터 소거 부호화된 청크를 가져와 그것들로부터 `blob`을 재생성한다.
2. **중앙화 조회:** 밸리데이터가 청크 다운로드에 사용하는 동일한 [Relay API](https://docs.eigenda.xyz/releases/v2#relay-interfaces)를 전체 블롭 조회에도 사용할 수 있다.

EigenDA V2에는 디스퍼서에서 블롭을 조회하기 위한 새로운 [Relay API](https://docs.eigenda.xyz/releases/v2#relay-interfaces)가 있다. `GetBlob` 메서드는 `BlobHeader`로부터 계산된 [`blobKey`](./3-data-structs.md#blobkey-blob-header-hash) (`blob_header_hash`라고도 함)인 `blob_key`를 입력으로 받는다. `BlobCertificate`(`DACert`와는 **다름**)는 해당 블롭을 제공할 수 있는 relay들인 `relay_keys` 배열을 담고 있다는 점에 유의하라. relay의 URL은 EigenDARelayRegistry.sol 컨트랙트의 [relayKeyToUrl](https://github.com/Layr-Labs/eigenda/blob/9a4bdc099b98f6e5116b11778f0cf1466f13779c/contracts/src/core/EigenDARelayRegistry.sol#L35) 함수에서 가져올 수 있다.

### 디코딩

디코딩은 [Encoding](#encoding)이 수행한 작업의 정확한 역을 수행한다.
