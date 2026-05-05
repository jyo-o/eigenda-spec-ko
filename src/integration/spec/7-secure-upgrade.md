# 신뢰 최소화 통합 업그레이드

>EigenDACertV4에만 적용된다. "신뢰 최소화 통합(Trustless integration)" = "보안 통합(secure integration)".

## 개요

이 섹션은 EigenDA 블롭 도출 (blob derivation) 파이프라인을 결정적으로 업그레이드하기 위한 스키마를 설명한다. EigenDA 블롭 도출 파이프라인은 두 가지 구성 요소를 포함한다.
- 온체인 (onchain): cert verifier와 cert verifier router
- 오프체인 (offchain) 도출: KZG 검증, 최신성 (recency) 검사, altda 커미트먼트 파싱, 그리고 [secure-integration](./6-secure-integration.md)에 정의된 기타 로직.

## 배경

합의 시스템(L1/L2)은 보통 블록 `X`에서 하드포크를 통해 로직을 업그레이드한다.
- `X` 이전에는 기존 로직이 실행되고, `X` 이후에는 새 로직이 실행된다.
- 소프트웨어는 하위 호환성을 가져야 하며(두 로직 모두 실행 가능해야 함) 강제력이 있어야 한다(X 이후 합의를 멈추지 않으면서 기존 로직 실행을 차단해야 함).

### 온체인 통합 업그레이드

통합은 [EigenDACertVerifier](./4-contracts.md#eigendacertverifier)를 새로 추가하고 이를 [EigenDACertVerifierRouter](./4-contracts.md#eigendacertverifierrouter)에 등록함으로써 온체인 로직을 업그레이드한다. 각 verifier는 `EigenDACertVerifierRouter` 내에서 대응되는 activationBlockNumber (ABN)을 가진다. router는 DACert의 reference block number를 ABN과 비교하여 어떤 verifier를 사용할지 결정한다. 자세한 내용은 [contracts](./4-contracts.md) 섹션을 참고하라.

이 메커니즘은 하드포크 동작을 그대로 반영한다. 하위 호환성과 강제력을 모두 갖추고 있다. 각 `EigenDACertVerifier`는 또한 배포 시점에 설정되는 상수 `offchain derivation version`을 임베드하며, 이는 오프체인 로직을 제어한다.


### 오프체인 통합 업그레이드

EigenDA 블롭 도출은 상당한 오프체인 처리를 포함한다. `offchain derivation version` (uint16)은 오프체인 로직 전체의 버전을 관리한다. 예를 들어 [recency window](./6-secure-integration.md#1-rbn-recency-validation)는 `offchain derivation version = 0`일 때 `14400`이다. 새로운 버전은 recency 값을 변경하거나, 페이로드 인코딩을 바꾸거나, 새로운 설정 또는 검증 규칙을 도입할 수 있다.

오프체인 로직을 안전하게 업그레이드하려면, L2 노드의 eigenda-proxy는 새로운 버전이 언제 유효해지는지 알아야 한다. 새로운 DACert 타입 `EigenDACertV4`에서는 certVerifier가 DACert의 offchain derivation version이 컨트랙트에 설정된 상수 값과 일치하는지 검사하도록 강제함으로써 이를 달성한다. 이 검사를 통과하면 오프체인 코드는 DACert에 임베드된 `offchain derivation version`을 안전하게 사용할 수 있다. 따라서 온체인 로직이 오프체인 버전 관리의 활성화를 통제함으로써, 하위 호환성과 강제력을 모두 갖춘 업그레이드를 보장한다.

### 참고

각 L2는 자체 router를 배포해야 한다. EigenLabs가 배포한 router를 사용하는 것은 업그레이드 스케줄링을 EigenLabs에 위임하는 것을 의미한다. router 세부사항과 배포 가이드는 [contracts]((./4-contracts.md))를 참고하라.
