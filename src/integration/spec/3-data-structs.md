## 데이터 구조체

아래 다이어그램은 롤업 `payload`가 분산 전송 (dispersal)이 허용되는 다양한 구조체로 변환되는 과정을 나타낸다.

![image.png](../../assets/integration/payload-to-blob-encoding.png)

### Payload (페이로드)

클라이언트의 `payload`는 EigenDA 클라이언트가 사용 가능하게 만들고 싶은 어떤 데이터 조각이든 될 수 있다. 옵티미스틱 (optimistic) 롤업에서는 압축된 트랜잭션 배치(frame)일 것이다. (대부분의) zk-롤업에서는 압축된 상태 전이가 될 것이다. AVS의 경우 증명, 사진, 또는 임의의 데이터일 수 있다.

`payload`는 분산 전송되기 위해 EigenDA 블롭 (blob) 안에 들어갈 수 있어야 한다. 허용되는 블롭 크기는 [Blob](#blob) 섹션을 참고하라.

### EncodedPayload (인코딩된 페이로드)

`encodedPayload`는 인코딩된 페이로드 헤더가 prefix로 붙은 `payload`의 bn254 인코딩이다. 명확성을 위해 이름이 붙여진 중간 처리 산출물이다. 인코딩은 EigenDA 블롭과 동일한 제약을 따른다.

> 데이터의 매 32바이트는 빅엔디안 정수로 해석된다. 그런 정수는 bn254 곡선 (bn254 curve) 위의 필드 원소 (field element)로 해석되기 위해 유효한 범위 안에 있어야 한다. 유효한 범위는 0 <= x < 21888242871839275222246405745257275088548364400416034343698204186575808495617이다.

#### 인코딩된 페이로드 헤더

헤더는 원래 페이로드로 다시 디코딩하기 위해 필요한 메타데이터를 담는다. encoded payload 안에 포함되므로 헤더 역시 유효한 필드 원소들로 표현 가능해야 한다. 현재 헤더는 32바이트를 차지한다. 첫 바이트는 0x00(유효한 필드 원소를 이루도록), 그 뒤에 인코딩 version_byte와 원래 페이로드 크기를 나타내는 4바이트가 따른다. eigenda 저장소에 제공된 golang 페이로드 클라이언트는 현재 [encoding version 0x0](https://github.com/Layr-Labs/eigenda/blob/f591a1fe44bced0f17edef9df43aaf13929e8508/api/clients/codecs/blob_codec.go#L12)만 지원한다. 나머지 26바이트는 0이어야 한다.

#### 페이로드 인코딩 버전 0x0 (Encoding Payload Version 0x0)

Version 0x0은 원래 페이로드를 필드 원소 시퀀스로 변환하는 다음과 같은 절차를 명시한다.
- 페이로드의 매 31바이트마다 0 바이트를 하나 삽입해 유효한 필드 원소가 되는 32바이트 값을 생성한다.
- 위 출력을 더 패딩하여 최종 길이가 32바이트의 배수이고 32바이트 필드 원소의 개수가 2의 거듭제곱(32, 64, 128, 256, …)이 되도록 만든다(EigenDA 블롭 크기에 맞추기 위함). 패딩은 모두 0이어야 한다.

```solidity
[0x00, version_byte, big-endian uint32 len(payload), 0x00, 0x00,...] +
    [0x00, payload[0:31], 0x00, payload[32:63],..., 
        0x00, payload[n:len(payload)], 0x00, ..., 0x00]
```

예를 들어, 페이로드 `hello`는 다음과 같이 인코딩된다.

```solidity
[0x00, 0x00, 0x00, 0x00, 0x00, 0x05, 0x00, 0x00,...] +
    [0x00, 'h', 'e', 'l', 'l', 'o', 0x00 * 26]
```

### PayloadPolynomial (페이로드 다항식)

EigenDA는 [KZG commitments](https://dankradfeist.de/ethereum/2020/06/16/kate-polynomial-commitments.html)를 사용하며, 이는 함수에 대한 커미트먼트를 나타낸다. 추상적으로 말하면, encodedPayload를 다항식으로 표현해야 한다. 두 가지 선택지가 있다. 데이터를 다항식의 coefficient로 보거나, evaluation으로 보는 것이다. 두 표현 사이를 변환하기 위해 [FFTs](https://vitalik.eth.limo/general/2019/05/12/fft.html)를 사용하며, 이는 데이터가 2의 거듭제곱 길이여야 한다. 따라서 `PolyEval`과 `PolyCoeff`는 모두 `encodedPayload`이며 원하는 대로 해석된다고 정의한다.

데이터의 해석이 결정되면, 다음과 같이 변환할 수 있다.

```solidity
PolyCoeff --FFT--> PolyEval
PolyCoeff <--IFFT-- PolyEval
```

Ethereum이 4844 블롭을 다항식의 evaluation으로 다루는 반면, EigenDA는 EigenDA 블롭을 다항식의 coefficient로 해석한다. 따라서 `PolyCoeff`만이 디스퍼서 (disperser)에 `blob`으로 제출될 수 있다. 그러므로 각 롤업 통합은 자신의 `encodedPayload`를 직접 분산 전송할 수 있는 `PolyCoeff`로 해석할지, 아니면 분산 전송 전에 IFFT를 거쳐 `PolyCoeff`로 변환해야 하는 `PolyEval`로 해석할지 결정해야 한다.

일반적으로 옵티미스틱 롤업은 데이터를 evaluation으로 해석한다. 이렇게 하면 한 번에 하나의 필드 원소(32바이트 청크)를 드러내는 점 오프닝 증명을 만들 수 있어, 인터랙티브 부정 증명에 필요하다(예: [optimism이 4844 블롭을 부정 증명하는 방식](https://specs.optimism.io/fault-proof/index.html#type-5-global-eip-4844-point-evaluation-key) 참고). 반면 ZK 롤업은 점 오프닝 증명이 필요 없으므로 추가 IFFT 계산 비용을 절약하고 데이터를 직접 coefficient로 해석할 수 있다.

### Blob (블롭)

`blob`은 길이가 2의 거듭제곱인 bn254 필드 원소 배열이다. EigenDA 네트워크는 이를 다항식의 coefficient를 담는 것으로 해석한다(반면 Ethereum은 [블롭을 다항식의 evaluation으로 다룬다](https://github.com/ethereum/consensus-specs/blob/dev/specs/deneb/polynomial-commitments.md#cryptographic-types)).

`encodedPayload`는 직접 또는 자체에 IFFT를 적용해 `blob`으로 변환될 수 있다. 현재 크기는 16MiB로 제한된다. 최소 크기는 없지만, 128KiB보다 작은 블롭도 128KiB로 과금된다.

### BlobHeader (블롭 헤더)

`blobHeader`는 `DisperseBlob` 요청의 일부로 `blob`과 함께 제출되며, 그 ABI 인코딩의 해시([`blobKey`](#blobkey-blob-header-hash), `blobHeaderHash`라고도 함)가 블롭 분산 전송의 고유 식별자 역할을 한다. 이 식별자는 블롭을 조회하는 데 사용된다.

`BlobHeader`는 구성해야 할 네 가지 주요 섹션을 담는다. 이는 `DisperseBlobRequest`에 전달되며 결제 인가를 위해 서명된다.

이 구조체에 대한 자세한 내용은 eigenda [protobufs](https://github.com/Layr-Labs/eigenda/blob/master/api/proto/disperser/v2/disperser_v2.proto)를 참고하라.

#### Version (버전)
`blobHeader` 버전은 [`EigenDAThresholdRegistry`](./4-contracts.md#eigendathreshold-registry) 컨트랙트에 정의된 `versionedBlobParams` 구조체 중 하나를 가리킨다.

#### QuorumNumbers (쿼럼 번호)

`QuorumNumbers`는 블롭에 서명하고 사용 가능하게 만드는 데 필요한 쿼럼 (quorum) 목록을 나타낸다. Quorum 0은 ETH 쿼럼, Quorum 1은 EIGEN 쿼럼을 나타내며 둘 다 항상 필요하다. 커스텀 쿼럼도 이 목록에 추가할 수 있다.

#### BlobCommitment (블롭 커미트먼트)

`BlobCommitment`는 EigenDA Blob에 대한 binding 커미트먼트다. length 필드 덕분에 `BlobCommitment`는 단일 `Blob`을 고유하게 표현한다. binding 속성을 만족시키기 위해 length 필드가 kzgCommitment에 추가된다. 이는 디스퍼서가 EigenDA 밸리데이터에게 받은 청크가 원래 블롭(또는 그 Reed-Solomon 확장)에 속한다는 것을 증명하는 데 사용된다.


```protobuf
message BlobCommitment {
  // A G1 commitment to the blob data.
  bytes commitment = 1;
  // A G2 commitment to the blob data.
  bytes length_commitment = 2;
    // Used with length_commitment to assert the correctness of the `length` field below.
  bytes length_proof = 3;
  // Length in bn254 field elements (32 bytes) of the blob. Must be a power of 2.
  uint32 length = 4;
}
```

모두 128KiB인 Ethereum 블롭과 달리, EigenDA 블롭은 (현재) 32KiB와 16MiB 사이의 어떤 2의 거듭제곱 길이도 될 수 있다. 따라서 `commitment`만으로는 특정 공격을 막을 수 없다.

- 블롭 길이에 대한 커미트먼트가 왜 필요한가?

    공격에는 다양한 변형이 있다. 시스템이 만족시켜야 하는 기본 불변식은, 충분한 밸리데이터 집합의 청크로 전체 블롭을 복원할 수 있어야 한다는 것이다. 그래서 이 밸리데이터들이 보유한 청크의 총 크기가 블롭 크기를 초과해야 한다. 만약 블롭 크기(또는 적어도 상한)를 모른다면, 시스템이 이 불변식을 검증할 방법이 없다.
    간단한 예를 들어보자. 8개의 DA 노드와 1/2 부호화율 (coding rate)을 가진 네트워크를 가정한다. 128 필드 원소(FE)를 담은 `blob`에 대해 각 노드는 128*2/8=32 FE를 받으므로, 임의의 4개 노드가 협력하면 데이터를 재구성할 수 있다. 이제 length proof가 없는 세상을 가정해보자. 악의적 디스퍼서는 동일한 블롭을 받아 동일한 commitment를 사용하지만 블롭 길이가 4 FE에 불과하다고 주장한다. 그는 각 노드에 4*2/8=1 FE만 전송한다. 노드에 제출된 청크는 commitment와 일치하므로 노드들은 블롭 배치에 서명한다. 하지만 이제 시스템에는 8 FE만 있어 원래 블롭을 재구성하기에 충분하지 않다(최소 128이 필요).


> 여기서 length는 블롭의 길이(2의 거듭제곱)이며, 이는 `blob` 내부에서 `PayloadHeader`의 일부로 인코딩되는 payload_length와는 다르다([encoding section](#encoding) 참고).
> 

**PaymentHeader (결제 헤더)**

paymentHeader는 네트워크로의 블롭 분산 전송이 어떻게 결제될지를 명시한다. 결제 모드는 두 가지로, 무허가형 pay-per-blob 모델과 허가형 reserved-bandwidth 방식이 있다. 자세한 내용은 [Payments](https://docs.eigenda.xyz/core-concepts/payments#high-level-design) 릴리스 문서를 참고하라. 여기서는 이 3개 필드를 어떻게 설정하는지만 설명한다.

```protobuf
message PaymentHeader {
  // The account ID of the disperser client. This should be a hex-encoded string of the ECDSA public key
  // corresponding to the key used by the client to sign the BlobHeader.
  string account_id = 1;
  // UNIX timestamp in nanoseconds at the time of the dispersal request.
  // Used to determine the reservation period, for the reserved-bandwidth payment model.
  int64 timestamp = 2;
  // Total amount of tokens paid by the requesting account, including the current request.
  // Used for the pay-per-blob payment model.
  bytes cumulative_payment = 3;
}
```

pay-per-blob을 원하는 사용자는 cumulative_payment를 설정해야 한다. `timestamp`는 reserved-bandwidth를 결제한 사용자에 의해 사용된다. 둘 다 설정되어 있으면 reserved-bandwidth가 먼저 사용되며, 현재 reservation period의 전체 대역폭이 모두 소진된 경우에만 cumulative_payment가 사용된다.

**참고:** 현재 적극적으로 작업 중인 새로운 separate-payment-per-quorum 모델을 통해 이 로직에 많은 미세 조정이 추가될 예정이다.

`account_id`의 현재 상태를 조회하기 위해 디스퍼서의 `GetPaymentState` 메서드에 RPC를 호출할 수 있다. 클라이언트는 시작 시 이 정보를 조회해 캐시한 다음, 분산 전송할 때 수동으로 업데이트할 수 있다. 이렇게 하면 자신의 reserved bandwidth 사용량과 현재 cumulative_payment를 추적해 다음 분산 전송 시 올바르게 설정할 수 있다.

### BlobKey (블롭 키, Blob Header Hash)

`blobKey`(`blob_header_hash` 또는 `blobHeaderHash`라고도 함)는 EigenDA 시스템 전반에서 _주 조회 키_ 역할을 한다. 블롭 분산 전송을 고유하게 식별하며, 분산 전송 상태 조회, 네트워크에서의 블롭 조회, 블롭과 그 인증서 연결에 사용된다. `blobKey`는 ABI 인코딩된 `BlobHeader`의 keccak256 해시로 계산되며, 온체인 (onchain) 검증에 사용되는 `blob_header_hash`와 암호학적으로 동일하다.

#### BlobKey 계산

해싱은 중첩된 구조를 따른다. 내부 해시는 블롭의 내용과 분산 전송 요구사항(version, quorums, commitment)을 다루며, 이후 결제 메타데이터 해시와 결합된다. 이는 동일한 블롭 내용을 분산 전송하더라도 각 분산 전송 요청이 고유한 `blobKey`를 생성하도록 보장한다. 디스퍼서는 이 고유성을 강제한다. 이전에 사용된 `blobKey`로 블롭을 분산 전송하려고 하면 거부된다.

```solidity
blobKey = keccak256(
    abi.encode(
        keccak256(abi.encode(blobHeader.version, blobHeader.quorumNumbers, blobHeader.commitment)),
        blobHeader.paymentHeaderHash
    )
)
```

**참고:** `paymentHeaderHash`는 `PaymentHeader` 구조체의 keccak256 해시다(위 [BlobHeader](#blobheader) 섹션에서 설명). 결제 메타데이터는 결제 세부사항을 간결하게 유지하면서 효율적인 온체인 검증을 가능하게 하기 위해 별도로 해싱된다. 또한 `quorumNumbers`는 쿼럼이 어떤 순서로 명시되든 일관성을 보장하기 위해 해싱 전에 오름차순으로 정렬된다.

롤업이 프록시로부터 인코딩된 DA 커미트먼트를 받으면, commitment 페이로드에서 BlobCertificate를 역직렬화한 뒤 그 BlobHeader를 추출하고 위와 같이 해시를 계산해 `blobKey`를 추출할 수 있다.

표준 분산 전송 흐름에서 디스퍼서는 `blobKey`를 계산해 `DisperseBlobReply`로 클라이언트에 반환한다. 클라이언트는 검증 목적이나 인증서에서 추출 시에 독립적으로 `blobKey`를 계산할 수 있다. 제공된 Go와 Solidity 구현 모두 클라이언트 측 계산과 온체인 계산을 모두 가능하게 한다.

#### 예시

설명을 위해 다음과 같은 파라미터로 블롭 분산 전송을 가정해보자.
- `version`: `0x0001`
- `quorumNumbers`: `[0, 1]` (정렬됨)
- `commitment`: 블롭 데이터에 대한 암호학적 커미트먼트(G1 점과 G2 length commitment)
- `paymentHeaderHash`: `0x1234...` (PaymentHeader의 32바이트 해시)

`blobKey` 계산은 두 단계로 진행된다.
1. 핵심 분산 전송 파라미터의 **내부 해시 계산**:
   ```
   innerHash = keccak256(abi.encode(version, quorumNumbers, commitment))
   ```
   이는 블롭의 내용과 분산 전송 요구사항을 나타내는 32바이트 해시를 생성한다.

2. 내부 해시와 결제를 결합한 **외부 해시 계산**:
   ```
   blobKey = keccak256(abi.encode(innerHash, paymentHeaderHash))
   ```
   이는 최종 32바이트 `blobKey`를 생성한다.

결과인 `blobKey`는 `GetBlobStatus`로 분산 전송 상태를 조회하거나, `GetChunks`를 통해 밸리데이터에서 청크를 가져오거나, `GetBlob`을 통해 relay에서 전체 블롭을 가져오는 데 고유 식별자로 사용된다.

#### 다른 데이터 구조체와의 관계

`BlobHeader`는 해시되어 `blobKey`를 생성한다. `BlobCertificate`는 `BlobHeader`를 서명 및 relay 키와 함께 감싼다. `BlobInclusionInfo`는 `BlobCertificate`를 담고, 머클 증명을 통해 그 인증서가 배치에 포함되어 있음을 증명하는 데 사용된다. `BatchHeader`는 `BlobCertificate`들의 해시를 잎(leaf)으로 하는 머클 트리의 root인 `batchRoot`를 담는다. 아래 [EigenDA Certificate](#eigenda-certificate-dacert) 섹션의 다이어그램이 이러한 관계를 보여준다.

#### 코드 참조

Solidity 구현은 [`hashBlobHeaderV2()`](https://github.com/Layr-Labs/eigenda/blob/d73a9fa66a44dd2cfd334dcb83614cd5c1c5e005/contracts/src/integrations/cert/libraries/EigenDACertVerificationLib.sol#L324)에서 확인할 수 있다.

Go 구현은 [`ComputeBlobKey()`](https://github.com/Layr-Labs/eigenda/blob/d73a9fa66a44dd2cfd334dcb83614cd5c1c5e005/core/v2/serialization.go#L42)에서 사용 가능하다.

EigenDA Go 클라이언트는 [`verifyReceivedBlobKey()`](https://github.com/Layr-Labs/eigenda/blob/6be8c9352c8e73c9f4f0ba00560ff3230bbba822/api/clients/v2/payloaddispersal/payload_disperser.go#L370-L400)에서 `blobKey` 검증의 모범 사례를 보여준다. `DisperseBlobReply`를 받은 후 클라이언트는 디스퍼서가 `BlobHeader`를 변경하지 않았는지 검증하기 위해 `blobKey`를 로컬에서 계산해 반환된 값과 비교해야 한다.

#### 사용

`blobKey`는 **분산 전송**과 **조회 (retrieval)** 과정 전반에서 사용되는 핵심 식별자다.

- **분산 전송 단계:**
  디스퍼서의 `DisperseBlob` 메서드는 `blobKey`를 반환한다. 클라이언트는 이후 이 `blobKey`와 `GetBlobStatus`를 사용해 분산 전송이 완료되는 시점을 확인한다
  ([Disperser polling](./5-lifecycle-phases.md#disperser-polling) 참고).

- **중앙화된 조회:**
  Relay API의 `GetBlob` 메서드는 `blobKey`를 주 조회 파라미터로 사용해 relay 서버에서 전체 블롭을 가져온다
  ([Retrieval Paths](./5-lifecycle-phases.md#retrieval-paths) 참고).

- **탈중앙화 조회:**
  밸리데이터의 `GetChunks` 메서드는 `blobKey`를 사용해 밸리데이터 노드에서 직접 소거 부호화 (erasure encoding)된 청크를 가져온다. 클라이언트는 이 청크들로부터 전체 블롭을 재구성할 수 있다
  ([Retrieval Paths](./5-lifecycle-phases.md#retrieval-paths) 참고).

- **부가 API:**
  Data API와 Blob Explorer 둘 다 블롭 메타데이터와 상태 조회의 **주 식별자**로 `blobKey`에 의존한다.

- **검증:**
  `blobKey`는 각 블롭과 그 인증서를 연결하여, 인증서가 올바른 블롭에 대응함을 보장한다.

### EigenDA 인증서 (`DACert`)

`EigenDA 인증서`(짧게는 `DACert`)는 EigenDA 네트워크에서 블롭을 조회하고 검증하는 데 필요한 모든 정보를 담는다.

![image.png](../../assets/integration/v2-cert.png)

`DACert`는 EigenDACertVerifier.sol 컨트랙트의 [checkDACert](https://github.com/Layr-Labs/eigenda/blob/3e670ff3dbd3a0a3f63b51e40544f528ac923b78/contracts/src/periphery/cert/EigenDACertVerifier.sol#L46-L56)를 호출하는 데 필요한 네 가지 데이터 구조체를 담는다. 자세한 내용은 eigenda 코어 스펙을 참고하라. 간단히 말하면, `BlobCertificate`는 `BatchHeader`의 `batch_root`로 식별되는 머클 트리의 잎으로 포함된다. `BlobInclusionInfo`는 이 머클 트리 포함을 증명하는 데 필요한 정보를 담는다. `NonSignerStakesAndSignature`는 EigenDA 밸리데이터들의 집계된 BLS 서명 `sigma`를 담는다. `sigma`는 `BatchHeader`에 대한 서명이다. `signedQuorumNumbers`는 DA 노드가 블롭에 대해 서명한 quorum ID들을 담는다.

![image.png](../../assets/integration/v2-batch-hashing-structure.png)

#### Cert 버전

Blazer EigenDA 네트워크 업그레이드 이후, V2, V3, V4 세 가지 DACert 버전이 존재한다. 통합은 최신 버전을 사용하는 것이 권장된다.
- EigenDACertV2: 다이어그램에 모든 멤버가 표시되어 있다.
- EigenDACertV3: [contract](https://github.com/Layr-Labs/eigenda/blob/cf8e5b5402427048c49f3a1c1ded29c7302acd63/contracts/src/integrations/cert/EigenDACertTypes.sol#L11)에 정의되어 있다. EigenDACertV2와 동일한 멤버를 담지만 순서가 다르다. `BatchHeaderV2`가 첫 번째 멤버로 등장한다.
- EigenDACertV4: 끝에 추가된 offchainDerivationVersion이라는 추가 uint16 필드를 제외하면 EigenDACertV3와 동일하다. [contract](https://github.com/Layr-Labs/eigenda/blob/d2101b3c12a92bcb3b0ba129dc9676434ab490bc/contracts/src/integrations/cert/EigenDACertTypes.sol#L18) 참고.

### AltDACommitment (대안 DA 커미트먼트)

각 롤업 스택의 도출 (derivation) 파이프라인이 이해할 수 있도록 인코딩된 `DACert`는 헤더 바이트가 prefix로 붙어 각 스택에 맞는 [`altda-commitment`](https://github.com/Layr-Labs/eigenda/tree/master/api/proxy?tab=readme-ov-file#rollup-commitment-schemas)로 변환되어야 한다.

- [op](https://specs.optimism.io/experimental/alt-da.html#input-commitment-submission)는 3바이트를 prefix로 붙인다: `version_byte`, `commitment_type`, `da_layer_byte`
- nitro는 1바이트를 prefix로 붙인다: `version_byte`

**참고**
향후 사용자가 `DACert`에 대해 다른 인코딩 형식(예: RLP, ABI)을 명시할 수 있도록 커스텀 인코딩 바이트를 지원할 계획이다.
