# 보안 통합

> **대상 독자:** 이 페이지는 보안 통합을 구현하는 EigenDA 및 롤업 (rollup) 개발자를 위한 것이다. 상위 수준 개요는 [secure integration overview](https://docs.eigenda.xyz/integrations-guides/rollup-guides/integrations-overview)를 참고하라.

## 개요

보안 통합은 신뢰 기반 통합과 달리 Ethereum L1에 게시된 악의적 데이터를 처리해야 한다. 잠재적 위협에는 다음이 있다.

- **악의적 batcher:** 유효하지 않거나 잘못된 형식의 DA 인증서 (DA Cert)를 게시
- **악의적 proposer:** 잘못된 L2 state root를 게시

## EigenDA 블롭 도출

이 섹션은 DA 인증서로부터 롤업 페이로드 (payload)를 도출 (derivation)하는 표준 절차를 설명한다. 이 도출은 롤업 합의에 필수적이며, 보안 통합에서는 롤업 노드와 증명 시스템 양쪽에 모두 통합되어야 한다.

### 현재 구현

- **EigenDA Proxy (EigenDA 프록시)**
- **OP EigenDA 보안 통합** ([Hokulea](https://github.com/Layr-Labs/hokulea/tree/master))

### 도출 과정

아래 다이어그램은 입력으로부터 최종 롤업 페이로드까지의 단계별 변환을 보여준다.

**핵심 컴포넌트:**
- **입력:** 직렬화된 DA Cert(calldata로) + DA Cert가 포함된 블록 번호
- **블롭 도출:** DA cert를 검증을 거쳐 여러 종결 상태 중 하나로 라우팅
- **프리이미지 오라클 (preimage oracle):** 도출 중 추가 데이터를 가져오기 위한 인터페이스
  - 구현은 요구사항에 따라 다름(예: 옵티미스틱 부정 증명 (fault proof)을 위한 키-값 매핑)
- **Host:** 프리이미지 오라클 응답을 제공하는 엔티티

> 인코딩된 페이로드는 롤업 페이로드와 EigenDA 블롭 사이의 중간 산출물이다. [definition](./3-data-structs.md/#encodedpayload)을 참고하라.


![](../../assets/integration/eigenda-blob-derivation-2-preimage.png)

### 종결 상태

EigenDA 도출 파이프라인의 모든 입력은 정확히 다음 상태 중 하나로 끝난다.

| 상태 | 설명 |
|-------|-------------|
| **Dropped** | 입력이 거부되어 롤업 실행에서 무시됨 |
| **Stalled** | 필요한 프리이미지 데이터를 현재 가져올 수 없으며, 재시도해야 함 |
| **Rollup Payload** | ✅ 성공 - 원하는 페이로드 바이트가 생성됨 |

### 실패 사례

검증이 실패하면 DA Cert는 폐기되고 다운스트림으로 아무것도 전달되지 않는다.

#### 파싱 실패 (Parse Failed)
- batcher가 잘못 직렬화되거나 인식할 수 없는 DA Cert를 제출

#### 최신성 검사 실패 (Recency Check Failed)
- DA Cert가 reference block number + 최신성 윈도우 (recency window)를 지나서 롤업 인박스 (inbox)에 도착
- Host가 실패를 유발하는 잘못된 recency window 크기를 제공

#### 인증서 유효성 검사 실패 (Cert Validity Check Failed)
- DA Cert가 [quorum-attestation constraint](../spec/6-secure-integration.md#2-cert-validation)를 만족하지 못하거나 DA Cert의 `offchain derivation version`이 `EigenDACertVerifier`의 바이트코드에 저장된 불변값과 다름. 자세한 내용은 [upgrade](./7-upgrade.md)를 참고하라.
- Host가 프리이미지 오라클을 통해 잘못된 유효성 정보를 제공

#### 블롭 디코딩 실패 (Decode Blob Failed)
- EigenDA 블롭이 [spec](../spec/3-data-structs.md#data-structs)에 따라 롤업 페이로드로 다시 디코딩될 수 없음
- 원인:
  - Host 또는 batcher가 의도적으로 인코딩을 손상시킴

**성공:** 실패가 발생하지 않으면 파이프라인은 예상된 페이로드를 출력한다.

## 보안 통합 프레임워크

롤업 합의는 EigenDA 블롭 도출의 모든 측면을 포괄해야 한다. 설계자는 두 가지 자유도를 가진다.

1. **도출 분할:** 어떤 부분을 온체인 (onchain)에서 (네이티브 실행을 통해 페시미스틱하게) 실행하고, 어떤 부분을 오프체인 (offchain)에서 (증명 시스템을 통해) 보호할지 선택
2. **증명 VM 선택:** 온체인 증명 가상 머신을 선택

각 통합은 특정 롤업 프로토콜 제약에 맞게 조정될 수 있다.

### EigenDA 블롭 도출 분할

롤업은 도출 파이프라인을 온체인 실행과 어떤 증명 시스템으로 보호되는 오프체인 검증으로 분할할 수 있다. 이 자유도는 개별 스택에 맞춘 통합 변형을 가능하게 한다. 예를 들어,
- **Arbitrum과 EigenDA V1:** cert 유효성을 포함한 모든 컴포넌트가 롤업 인박스에서 검사됨
- **OP 옵티미스틱 부정 증명 통합:** 전체 EigenDA 블롭 도출이 오프체인에서 실행되며, OP [FPVM](https://specs.optimism.io/fault-proof/index.html#fault-proof-vm) 증명 시스템에 의해 보호됨.

### 임의의 VM과 안전하게 통합

오프체인에서 일어나는 EigenDA 블롭 도출의 일부를 보호하려면:

1. **통합 필요:** 블롭 도출이 라이브러리로 L2 합의에 임포트되어야 함
2. **컴파일:** 라이브러리가 온체인 VM이 재실행할 수 있는 명령으로 컴파일됨
3. **보안:** 오프체인 도출이 증명 시스템에 의해 보호됨
4. **완전한 커버리지:** 결합된 온체인(페시미스틱 네이티브 실행)과 오프체인 로직이 전체 도출을 포괄

**프리이미지 오라클 요구사항:** 온체인과 오프체인 구현 모두 필요.

![](../../assets/integration/secure-integration-model.png)

### ZKVM과의 보안 통합

ZKVM 통합도 위에서 설명한 요구사항을 만족해야 한다. ZKVM을 사용하면 페시미스틱한 온체인 실행 필요성을 제거할 수도 있지만, 더 중요한 것은 시스템이 ZK 롤업으로 동작하거나 챌린지 메커니즘에 의존하는 표준 옵티미스틱 롤업으로 동작할 수 있게 한다는 점이다.
- ZK 롤업 통합: L2 상태가 L1에 업데이트될 때마다 이전 유효한 업데이트 이후의 모든 상태 변경을 다루는 ZK proof가 함께 제출되어야 한다.
- 옵티미스틱 ZK 부정 증명 통합: 표준 옵티미스틱 부정 증명 통합과 기능적으로 동일하지만, 증명 시스템이 ZKVM에서 실행된다는 점이 다르다.

## EigenDA Proxy에서의 EigenDA 블롭 도출

[secure integrations](../rollup-stacks/) 전용 페이지가 있지만, EigenDA 통합이 시작된 이래 롤업 합의 노드에서 사용되어 온 **EigenDA Proxy**의 GET 경로 구현을 살펴보자. Proxy는 롤업 라이브니스 (liveness)를 위해 롤업 batcher만 사용하는 WRITE 경로도 구현한다.

### 블롭 도출을 위한 Proxy 아키텍처

프록시는 다음을 결합한다.
- **블롭 도출 로직**
- 프리이미지 데이터를 위한 **조회 (retrieval) 클라이언트**
  - **Cert 유효성:** ETH RPC
  - **EigenDA 블롭:** EigenDA 네트워크로의 gRPC 연결

![](../../assets/integration/proxy-preimage-derivation-impl.png)


## 도출 검증 심화

### 1. RBN 최신성 검증

이 검사는 타이밍 보장을 강제한다. cert가 batcher inbox에 들어오면, 옵티미스틱 및 zk 롤업 밸리데이터 (validator)는 EigenDA 블롭을 다운로드할 시간이 충분해야 한다.


최신성 검사의 필요성을 동기 부여하기 위해 부정 증명을 사용한다. zk 롤업에서도 비슷한 이유가 존재한다. zk 롤업의 밸리데이터는 롤업 prover가 L1에 L2 상태 업데이트를 게시한 후 EigenDA 블롭을 다운로드할 수 있어야 한다.

![](../../assets/integration/recency-window-timeline.png)

위 타임라인에서 보듯, EigenDA의 가용성 윈도우는 ~7일의 챌린지 기간과 겹쳐야 정직한 측이 부정을 감지하고 필요한 데이터를 가져올 수 있다. 롤업 도출 파이프라인은 DA 윈도우가 너무 과거에 시작된 인증서를 거부해야 한다. DA cert는 서명 또는 가용성 시간을 기록하지 않지만, 디스퍼서 (disperser)가 오퍼레이터 (operator) 집합과 스테이크를 고정하기 위해 선택한 L1 Reference Block Number인 cert.RBN은 포함한다. RBN은 밸리데이터가 서명하기 전에 고정되므로, cert가 포함될 때 얼마나 오래된 것인지 한계를 정하는 프록시를 제공해 간단한 최신성 검사를 가능하게 한다.
```
certL1InclusionBlock - cert.RBN <= RecencyWindowSize
```
부등식이 실패하면 cert를 폐기한다. 이는 또한 디스퍼서가 (예: 출금 후) 실질적으로 다른 스테이크를 가진 매우 오래된 RBN을 선택하지 못하도록 막아 보안을 강화한다.

> 롤업 스택을 구체적인 예로 들면, optimism은 배치가 적시에 (12시간 내에) 온체인에 들어오게 강제하는 [sequencerWindow](https://docs.optimism.io/stack/rollup/derivation-pipeline#sequencer-window)를 가진다. 그러나 이 필터링은 도출 파이프라인(DP)의 [BatchQueue](https://specs.optimism.io/protocol/derivation.html#batch-queue) 단계에서 일어난다. 그러나 EigenDA 블롭 도출은 [L1Retrieval](https://specs.optimism.io/protocol/derivation.html#l1-retrieval) 직후, [BatchQueue] 이전에 일어나야 하므로, [sequencerWindow]를 사용하는 OP의 기존 [BatchQueue] 메커니즘으로는 오래된 DA 인증서를 폐기할 수 없다. 이를 막기 위해 recencyWindow 필터링이 DP의 L1Retrieval 단계에서 일어나야 한다.
>
> 의미는 약간 다르지만 sequencerWindow와 recencyWindow는 관련 개념이다. op altda 포크에 또 다른 설정 변경을 강요하지 않기 위해, 우리는 `RecencyWindowSize`로 `SequencerWindowSize`와 동일한 값, 즉 12시간을 사용할 것을 권장한다.

~7일의 챌린지 윈도우가 EigenDA 가용성과 겹치도록 하려면, 적어도 한 명의 정직한 챌린저가 L2 합의 노드를 운영하고 배치가 L1에 게시된 직후 EigenDA 블롭을 다운로드한다고 가정한다. L2StatePostingPeriod를 (a) batcher inbox에 인증서가 L1 포함된 시점과 (b) 대응하는 L2 상태 업데이트가 L1 포함된 시점 사이의 간격이라 정의한다. L2StatePostingPeriod + RecencyWindowSize < ~7일인 한, 정직한 챌린저는 어떤 잘못된 제안 공격이든 억제할 수 있다.

![](../../assets/integration/cert-rbn-recency-window.png)

다이어그램에서 위쪽 행은 12초마다의 L1 블록을, 작은 사각형은 2초마다의 L2 블록을 보여준다. 노란색 라벨은 배치 파이프라인 전체의 핵심 산출물(배치 → 채널 → EigenDA 블롭)을 표시한다. 분산 전송은 t=12초와 t=24초 사이에 완료된다. 결과 인증서는 t=0의 L1 블록과 동일한 RBN을 가진다(L1 블록 두 개 이전). cert는 t=24초에 L1에 제출된다. 녹색 주석은 일반화된 L2→L1 제출을 보여주며, 인접 L1 블록에 배치가 게시된다.

#### 예외

그러나 RecencyWindowSize가 0으로 설정되면 전체 최신성 검사를 건너뛴다. 0으로 설정하는 것은 강력히 권장되지 않으며, 이는 악의적이거나 잘못 동작하는 batcher가 DA 네트워크에 의해 가지치기된 블롭을 가진 AltDACommitment를 제출하도록 허용한다. altda 커미트먼트는 유효한 것으로 간주되어 EigenDA 블롭 도출의 다음 단계에서 처리될 수 있다.

#### 프로토콜이 통제하는 최신성 윈도우 크기

통합이 버전 >= 4의 DA Cert를 사용한다면, RecencyWindowSize는 `offchainDerivationVersion`에 의해 결정된다. `offchainDerivationVersion=0`인 경우, RecencyWindowSize는 14400 Ethereum 블록(12초 블록 생성 시간 가정)이며, 대략 48시간에 해당한다. V4 이전의 어떤 DA Cert도 (`offchainDerivationVersion` 필드가 레거시 DA Cert에 없으므로) 최신성 검사가 이루어지지 않는다(즉, `RecencyWindowSize=0`).

### 2. 인증서 검증 (Cert Validation)

Cert 검증은 `EigenDACertVerifier` 컨트랙트 안에서 수행된다. EigenDA가 그대로 배포하지만, 롤업이 수정해 직접 배포할 수도 있다. 구체적으로 [checkDACert](https://github.com/Layr-Labs/eigenda/blob/2414ed6f11bd28bc631eab4da3d6b576645801b0/contracts/src/periphery/cert/EigenDACertVerifier.sol#L46-L56)이 검증의 진입점이다. 이는 일반 ETH 트랜잭션 중에 호출될 수도 있고(EigenDA V1이 했던 페시미스틱 "브릿징" 또는 Blob Field Element를 one-step-proof의 [preimage contract](https://specs.optimism.io/fault-proof/index.html#pre-image-oracle)에 업로드할 때), [Steel](https://docs.beboundless.xyz/developers/steel/what-is-steel)이나 [Sp1CC](https://succinctlabs.github.io/sp1-contract-call/) 같은 라이브러리를 사용해 zk 증명될 수도 있다.

`checkDACert` 함수는 ABI 인코딩된 `[]byte` 인증서 입력을 받는다. 이 설계는 기본 DACert 구조가 버전에 따라 진화할 수 있게 하여, `EigenDACertVerifierRouter` 인터페이스의 변경 없이 매끄러운 업그레이드를 가능하게 한다.

`checkDACert` 함수는 **non-revertable 패턴**을 사용해 구현된다.
이는 롤업의 증명 생성/검증 흐름에 대한 라이브니스와 세이프티 (safety) 양쪽을 보장하기 위함이다. 즉:
- revert되는 `eth_call` 시뮬레이션의 Steel proof는 stark 실행 증명을 생성하지 못한다.
- Arbitrum BoLD의 증명 시스템 같은 옵티미스틱 부정 증명은 잘못된 DA Cert가 **증명 가능하게 무효**여야 한다고 기대한다. one step proof tx가 revert되면 챌린저가 본드를 잃을 수 있다.
Solidity revert나 EVM 예외가 전파되도록 두는 대신, 모든 오류 조건은 명시적인 **status code**로 포착되어 매핑된다.

### Status Code

`EigenDACertVerifier` 컨트랙트는 롤업 게시와 도출 동작을 정의하는 세 가지 status code를 유지한다.

- **`SUCCESS`**
  DA 인증서가 모든 정확성 보장을 만족함을 나타낸다.
  롤업 배치 게시와 도출이 안전하게 진행될 수 있다.

- **`INTERNAL_ERROR`**
  Solidity 컴파일러 수준 또는 EVM 예외 오류를 나타내며, 다음을 포함하지만 이에 국한되지 않는다.
  - 산술 오버플로우 또는 언더플로우.
  - Out-of-gas 또는 잘못된 opcode 실행.
  - Solidity 컴파일러가 주입한 런타임 오류.

- **`INVALID_CERT`**
  DA Cert가 핵심 불변식을 위반함을 나타낸다.
  이는 **유효하지 않거나 안전하지 않은** 인증서를 의미하며, 롤업 게시는 진행되지 않아야 하고 도출은 연관된 롤업 페이로드를 빈 배치로 처리해야 한다.



[cert verification](https://github.com/Layr-Labs/eigenda/blob/3e670ff3dbd3a0a3f63b51e40544f528ac923b78/contracts/src/periphery/cert/libraries/EigenDACertVerificationLib.sol#L92-L152) 로직은 다음으로 구성된다.

1. blob batch [merkleInclusion](https://github.com/Layr-Labs/eigenda/blob/3e670ff3dbd3a0a3f63b51e40544f528ac923b78/contracts/src/periphery/cert/libraries/EigenDACertVerificationLib.sol#L154-L179) 증명 검증
2. `NonSignerStakesAndSignature` 구조체를 사용해 `batchRoot`에 대한 `sigma`(오퍼레이터의 BLS 서명)를 [verify](https://github.com/Layr-Labs/eigenda/blob/3e670ff3dbd3a0a3f63b51e40544f528ac923b78/contracts/src/periphery/cert/libraries/EigenDACertVerificationLib.sol#L203-L240)
3. blob 보안 파라미터(blob_params + 보안 임계값) [verify](https://github.com/Layr-Labs/eigenda/blob/3e670ff3dbd3a0a3f63b51e40544f528ac923b78/contracts/src/periphery/cert/legacy/v2/EigenDACertVerificationV2Lib.sol#L198-L218)
4. blob_header의 각 quorum 부분이 임계값을 만족했는지 [verify](https://github.com/Layr-Labs/eigenda/blob/3e670ff3dbd3a0a3f63b51e40544f528ac923b78/contracts/src/periphery/cert/legacy/v2/EigenDACertVerificationV2Lib.sol#L259-L279)
5. DA Cert에 있는 `offchainDerivationVersion`과 `EigenDACertVerifier`에 하드코딩된 `offchainDerivationVersion`이 같은지 검증

cert 검증 업그레이드에 대한 자세한 내용은 [section](#upgradable-quorums-and-thresholds-for-optimistic-verification)에서 확인할 수 있다.

### 3. 인코딩된 페이로드 다운로드 및 디코딩

#### 인코딩된 페이로드 다운로드

프리이미지 오라클은 [encoded payload](./3-data-structs.md/#encodedpayload)를 제공한다. EigenDA 블롭 도출이 DA cert에 대응하는 인코딩된 페이로드를 프리이미지 오라클에 쿼리할 때, 프리이미지 오라클(즉, EigenDA 프록시의 preimage 요청 모듈)은 relay 또는 EigenDA 오퍼레이터에서 직접, 또는 EigenDA 블롭을 저장하는 사전 채워진 로컬 저장소나 s3 등 어떤 데이터 소스에서든 EigenDA 블롭을 다운로드한다.
프리이미지 오라클은 DA cert의 KZG 커미트먼트에 대해 블롭에 검사를 수행한다.
검증이 실패하면 블롭을 폐기하고 유효한 것을 찾을 때까지 다른 소스로 재시도한다. 검증되면 인코딩된 페이로드를 도출 단계에 반환한다.

> 롤업은 분산 전송 경로에서 인코딩된 페이로드에 inverse FFT가 적용되었는지 여부에 따라, 블롭에 FFT를 적용해 인코딩된 페이로드를 얻거나 블롭을 직접 인코딩된 페이로드로 사용할 수 있다.
> 분산 전송 경로에서 IFFT를 취하면 롤업이 페이로드의 일부를 사용해 바이트에 대한 점을 열 수 있게 된다. Arbitrum Nitro와 OP(옵티미스틱 또는 ZK) 모두 IFFT를 적용한다. 인코딩된 페이로드는 항상 페이로드와 동일한 도메인에 (즉, 어떤 데이터 변환도 없이) 존재한다. 인코딩된 페이로드 헤더를 더하고 매 32바이트가 유효한 필드 원소가 되도록 0을 끼워 넣은 뒤, 끝에서 2의 거듭제곱 개의 (각 32바이트인) 필드 원소가 되도록 0으로 패딩하여 형성된다.

#### 인코딩된 페이로드 디코딩

검증 후, EigenDA 블롭 도출은 [encoded payload](./3-data-structs.md/#encodedpayload)를 원래 롤업 페이로드로 디코딩한다. 어떤 검사라도 실패하면 프리이미지 오라클에서 반환된 블롭을 폐기한다. 절차는 다음과 같다.

- checkLenInvariant (길이 불변식 확인)
  - 인코딩된 페이로드 크기 ≥ 인코딩된 페이로드 헤더 크기.
  - 인코딩된 페이로드는 2의 거듭제곱 개수의 32바이트 필드 원소를 담는다(유효한 크기: 32, 64, 128, 256, …). 클라이언트 [implementation](https://github.com/Layr-Labs/eigenda/blob/57ed95ce77a57c53341cad10233ca2f29b29c0f5/api/clients/v2/coretypes/encoded_payload.go#L152) 참고.
- decodeHeader: (첫 32바이트 필드 원소)
  - 인코딩된 페이로드 크기 ≥ 인코딩된 페이로드 헤더 크기.
  - 첫 바이트가 0x00이어서 처음 32바이트가 유효한 필드 원소를 형성.
  - 인코딩 버전이 알려져 있어야 함(현재 0x00).
  - 주장된 원래 롤업 페이로드 크기를 반환.
- decodePayload (페이로드 디코딩)
  - 내부 패딩 제거(매 32바이트 워드의 첫 바이트를 버림).
  - 디코딩된 크기가 주장된 길이 이상이어야 함.

> EigenDA 프로토콜은 블롭 길이 > 0을 강제한다([implementation](https://github.com/Layr-Labs/eigenda/blob/57ed95ce77a57c53341cad10233ca2f29b29c0f5/node/grpc/server_v2.go#L127) 참고).

Proxy 동작. EigenDA 프록시는 GET 파라미터에 따라 인코딩된 페이로드 또는 디코딩된 롤업 페이로드를 반환할 수 있다.
  - `?return_encoded_payload=true` 또는 `?return_encoded_payload=1`을 사용하면, kzg 커미트먼트에 대해 블롭만 검사하고 인코딩된 페이로드를 반환한다. 데이터 변환을 통제하기 위해 증명 시스템과 통합할 때 유용하다.
  - 파라미터 없이 호출하면, 디코딩하여 롤업 페이로드를 반환한다. 디코딩 오류가 발생하면 HTTP 418을 반환한다.

## 옵티미스틱 검증을 위한 업그레이드 가능한 쿼럼 및 임계값
![image.png](../../assets/integration/router-in-fraud-proof.png)

[`EigenDACertVerifierRouter`](./4-contracts.md#eigendacertverifierrouter) 컨트랙트는 이전에 제출된 상태 커미트먼트의 무결성을 손상시키지 않으면서 롤업의 필요한 쿼럼과 임계값을 안전하게 업그레이드할 수 있게 한다. cert에 임베드된 `reference_block_number`에 따라 인증서 검증을 적절한 `EigenDACertVerifier` 인스턴스로 라우팅함으로써 이를 달성한다. 이 reference_block_number는 그 시점에 활성화 블록이 유효했던 verifier를 결정한다. 이는 하위 호환성을 보장하여, 이전 `DACert`가 생성 당시에 활성이었던 verifier 버전에 대해 검증될 수 있게 한다.

router는 보통 업그레이드 가능한 admin proxy 뒤에 배포되며, 일관되고 안전한 접근 통제를 위해 롤업과 동일한 `ProxyAdmin` multisig를 사용해야 한다.


### 새 Verifier 추가 — 동기화 위험

미래의 활성화 블록 번호(`abn'`)에 새 `verifier'`를 `EigenDACertVerifierRouter`에 추가할 때 분산 전송이 일시적으로 실패할 수 있는 동기화 위험이 있다. `latest_block < abn'` **이면서** `rbn >= abn'`인 경우, `verifier`와 `verifier'` 사이에 `required_quorums` 집합이 다르면 분산 전송이 실패할 수 있다. 이 경우 클라이언트의 `BlobHeader`에 포함된 (이전 verifier 기반의) 쿼럼들이 (새 verifier를 사용하는) `checkDACert`가 기대하는 쿼럼들과 일치하지 않게 된다. 이 불일치는 **최대 몇 건의** 분산 전송 실패를 초래하며, `latest_block >= abn'`이면서 `reference_block_number >= abn'`이 되면 verifier 일관성이 보장되어 해소된다. EigenDA 통합 팀은 향후 완화 방안을 탐색할 예정이다.


### 롤업 스택 보안 통합

| 검증 항목           | Nitro V1       | OP V1 (신뢰형)  | Nitro V2       | OP V2                                                                                |
| ------------------- | -------------- | ---------------- | -------------- | ------------------------------------------------------------------------------------ |
| Cert 검증   | SequencerInbox | x                | one-step proof | one-step proof: blob field element 업로드 시 preimage oracle 컨트랙트에서 수행 |
| Blob 검증   | one-step proof | x                | one-step proof | one-step proof                                                                       |
| 타이밍 검증 | SequencerInbox | x                | SequencerInbox | one-step proof (?)                                                                   |
