# EigenDA 프로토콜 컨트랙트

이 페이지는 EigenDA 관련 행위자들이 관리하는 EigenDA 컨트랙트를 설명한다(정확한 [roles](#governance-roles) 참고).

> Warning: 이 페이지는 아직 미완성이며 작업 중이다. 현재 컨트랙트 리팩터링과 일부 프로토콜 업그레이드가 진행 중이기 때문이다. 세부 내용은 바뀔 수 있지만, 여기 포함된 정보는 적어도 중요한 개념을 이해하는 데 도움이 될 것이다.

## 개요
![image](../assets/contracts-overview.png)

### 미들웨어 컨트랙트

우리는 eigenlayer-middleware 컨트랙트를 사용하며, 이는 [여기](https://github.com/Layr-Labs/eigenlayer-middleware/tree/dev/docs)에 완전한 문서가 있고 [여기](https://docs.eigencloud.xyz/eigenlayer/developers/concepts/eigenlayer-contracts/middleware-contracts)에도 설명되어 있다. 이 컨트랙트들은 오퍼레이터 상태 관리와 AVS 표현을 위한 표준 인터페이스 로직을 제공한다. 

### 벤더링된 미들웨어 컨트랙트

일부 미들웨어 컨트랙트(예: `EjectionsManager`, `RegistryCoordinator`)는 소규모 수정과 함께 EigenDA 프로젝트로 직접 벤더링되었다.

### EigenDA 전용 컨트랙트

스마트 컨트랙트는 우리 [repo](https://github.com/Layr-Labs/eigenda/tree/master/contracts/src/core)에서 찾을 수 있으며, 서로 다른 체인에 배포된 주소는 문서의 [Networks](https://docs.eigenda.xyz/networks/mainnet#contract-addresses) 섹션에서 볼 수 있다.


### 통합 컨트랙트
롤업이 관리하는 EigenDA 관련 컨트랙트는 [rollup managed contracts](../integration/spec/4-contracts.md) 페이지를 참고하라.

EigenDA 팀은 사용자 대상 컨트랙트 `EigenDACertVerifier` 하나를 유지 관리한다. 그러나 이 컨트랙트를 직접 사용하는 것은 권장하지 않는다. `EigenDACertVerifier`에는 `certVersion` 파라미터가 포함되어 있는데, 롤업의 오프체인 코드가 이에 맞춰 함께 업데이트되지 않은 상태에서 이 값이 업그레이드되면 라이브니스 장애가 발생할 수 있다. 이 컨트랙트에 의존하면 롤업의 세이프티와 라이브니스가 EigenDA 거버넌스에 의존하게 되며, 일반적으로 이는 권장되지 않는다.


## 컨트랙트 개요

| 컨트랙트명 (Contract Name)                                            | 프로젝트 분류 (Project Category)                    | ERC1967 프록시 뒤 배포? (Deployed Behind ERC1967 Proxy?) | 오프체인 EigenDA 프로토콜에서 사용? (Used by Offchain EigenDA Protocol?) |
|-----------------------------------------------------------------------|-----------------------|---------------------------------|----------------------------|
| [EigenDA Directory](#eigendadirectory)                                | [eigenda](#eigenda-specific-contracts)              | 예                              | 예                         |
| [Service Manager](#eigendaservicemanager)                             | [eigenda](#eigenda-specific-contracts)              | 예                              | 예                         |
| [Threshold Registry](#eigendathresholdregistry)                       | [eigenda](#eigenda-specific-contracts)              | 예                              | 예                         |
| [Relay Registry](#eigendarelayregistry)                               | [eigenda](#eigenda-specific-contracts)              | 예                              | 예                         |
| [Disperser Registry](#eigendadisperserregistry)                       | [eigenda](#eigenda-specific-contracts)              | 예                              | 예                         |
| [Payment Vault](#paymentvault)                                        | [eigenda](#eigenda-specific-contracts)              | 예                              | 예                         |
| [Pauser Registry](#pauserregistry)                                    | [middleware](#middleware-contracts)                 | 아니오                          | 아니오                     |
| [BLS APK Registry](#blsapkregistry)                                   | [middleware](#middleware-contracts)                 | 예                              | 예                         |
| [Index Registry](#indexregistry)                                      | [middleware](#middleware-contracts)                 | 예                              | 예                         |
| [Stake Registry](#stakeregistry)                                      | [middleware](#middleware-contracts)                 | 예                              | 예                         |
| [Socket Registry](#socketregistry)                                    | [middleware](#middleware-contracts)                 | 예                              | 예                         |
| [Operator State Retriever](#operatorstateretriever)                   | [middleware](#middleware-contracts)                 | 아니오                          | 예                         |
| [Registry Coordinator](#eigendaregistrycoordinator)                   | [vendored middleware](#middleware-vendored-contracts)  | 예                           | 예                         |
| [Ejections Manager](#eigendaejectionsmanager)                         | [vendored middleware](#middleware-vendored-contracts)  | 예                           | 아니오                     |
| [Cert Verifier Router](#eigendaejectionsmanager)                      | [integrations](#integration-contracts)              | 예                              | 아니오                     |


<br />
<br />

------
### [`EigenDADirectory`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/core/EigenDADirectory.sol)
**설명**

이 컨트랙트는 EigenDA 시스템을 구성하는 모든 컨트랙트의 중앙 발견 및 참조 지점 역할을 한다. 사람이 읽을 수 있는 문자열 키를 EigenDA 컨트랙트 주소에 매핑하는 경량 네임스페이스 해석 프로토콜을 구현한다.

**액세스 관리**

- 단독으로 엔트리 키를 수정할 수 있는 `Ownable` 역할

**오프체인 사용**

이 동적 네이밍 패턴은 표준 컨트랙트 키에 대한 오프체인 관리를 요구하며, 이를 통해 클라이언트와 서비스는 모든 컨트랙트 주소를 하드코딩하거나 환경 설정으로 넘기지 않고도 하나의 디렉터리 컨트랙트 참조만으로 온체인 시스템 컨텍스트를 조회할 수 있다.

### [`EigenDAServiceManager`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/core/EigenDAServiceManager.sol)

**설명**
EigenLayer 프로토콜에서의 온체인 AVS 등록, EigenDA V1 배칭, 프로토콜 파라미터 저장, 보상 분배, 그리고 EigenDA 프로토콜 컨트랙트 참조에 사용된다.
- 오퍼레이터 등록과 보상 분배를 위해 [`ServiceManagerBase`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/7314aef30b6a98c0156750f300b06bea629d0720/docs/ServiceManagerBase.md)를 상속한다.
- 호출 가능한 함수(예: `confirmBatch`)를 통해 EigenDA V1 배치를 확인하고 저장 커미트먼트 시퀀스로 정산할 수 있는 배치 정산 역할을 관리한다.
- 오프체인 수집을 위해 DA 밸리데이터 노드가 사용하는 프로토콜 파라미터(예: `BLOCK_STALE_MEASURE`, `BLOCK_STORE_DURATION`)를 저장한다.
- 다른 EigenDA 프로토콜 컨트랙트에 대한 비호출형 참조를 저장소에 보관한다(예: [`DisperserRegistry`](#eigendadisperserregistry), [`ThresholdRegistry`](#eigendathresholdregistry), [`RelayRegistry`](#eigendarelayregistry), [`StakeRegistry`](#stakeregistry), [`PaymentVault`](#paymentvault)).

**액세스 관리**

- EigenDA V1 배치 정산을 중지할 수 있는 `Pauser` 역할
- batch confirmer EOA allow-list, AVS 메타데이터, `RewardsClaimee`, `RewardsInitiator`를 수정할 수 있는 `Ownable` 역할
- `AVSDirectory`로 라우팅된 호출을 통해 오퍼레이터를 등록/등록 해제할 수 있는 `RegistryCoordinator` 역할(즉 `RegistryCoordinator` -> `EigenDAServiceManager` -> `AVSDirectory`)
- `RewardsCoordinator` 컨트랙트로 라우팅된 호출을 통해 오퍼레이터 지향 및 일반 AVS 보상을 생성할 수 있는 `RewardsInitiator` 역할(즉 `RewardsInitiator` -> `EigenDAServiceManager` -> `RewardsCoordinator`)


**오프체인 사용**

TODO (작성 예정)

### [`EigenDAThresholdRegistry`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/core/EigenDAThresholdRegistry.sol)
**설명**
<!-- TODO: Cleanup this description and better coalesce wrt other contract doc entries -->
![image.png](../assets/integration/contracts-eigenda.png)

[EigenDAThresholdRegistry](https://github.com/Layr-Labs/eigenda/blob/c4567f90e835678fae4749f184857dea10ff330c/contracts/src/core/EigenDAThresholdRegistryStorage.sol#L22)에는 두 집합의 프로토콜 파라미터가 들어 있다.

```solidity

/// @notice mapping of blob version id to the params of the blob version
mapping(uint16 => VersionedBlobParams) public versionedBlobParams;
struct VersionedBlobParams {
    uint32 maxNumOperators;
    uint32 numChunks;
    uint8 codingRate;
}

/// @notice Immutable security thresholds for quorums
SecurityThresholds public defaultSecurityThresholdsV2;
struct SecurityThresholds {
    uint8 confirmationThreshold;
    uint8 adversaryThreshold;
}
```

securityThresholds는 현재 immutable이다. Confirmation 및 adversary threshold는 때때로 [다른 문맥](https://docs.eigenda.xyz/overview#optimal-da-sharding)에서 liveness 및 safety threshold라고도 불린다.

- **Confirmation Threshold (aka liveness threshold)**: 시스템에 대해 라이브니스 공격을 수행하기 위해 공격자가 제어해야 하는 최소 스테이크 비율
- **Adversary Threshold (aka safety threshold)**: 1차 세이프티 공격을 수행하기 위해 공격자가 제어해야 하는 총 스테이크 비율

기본값은 현재 다음과 같다.

```solidity
defaultSecurityThresholdsV2 = {
    confirmationThreshold = 55,
    adversaryThreshold = 33,
}
```
새로운 BlobParam 버전은 EigenDA Foundation 거버넌스에 의해 드물게 도입된다. 블롭을 분산 전송할 때 롤업은 사용할 버전을 명시적으로 지정한다. 현재는 `0` 버전만 정의되어 있으며 파라미터는 다음과 같다([reference](https://etherscan.io/address/0xdb4c89956eEa6F606135E7d366322F2bDE609F1)).

```solidity
versionedBlobParams[0] = {
    maxNumOperators =  3537,
    numChunks = 8192,
    codingRate = 8,
}
```

이 다섯 파라미터는 다음 공식으로 긴밀히 연결되어 있으며, 이 식은 온체인 [verifyBlobSecurityParams](https://github.com/Layr-Labs/eigenda/blob/77d4442aa1b37bdc275173a6b27d917cc161474c/contracts/src/libraries/EigenDABlobVerificationUtils.sol#L386) 함수로도 검증된다.

$$
numChunks \cdot (1 - \frac{100}{\gamma * codingRate}) \geq maxNumOperators
$$

여기서 $\gamma = confirmationThreshold - adversaryThreshold$다.

### [`EigenDARelayRegistry`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/core/EigenDARelayRegistry.sol)

**설명**

EigenDA 네트워크에 등록된 릴레이의 Ethereum 주소와 DNS 호스트명 또는 IP 주소를 담고 있다. `BlobCertificates`는 `relayKeys`를 포함하며, 이는 [relayKeyToUrl](https://github.com/Layr-Labs/eigenda/blob/77d4442aa1b37bdc275173a6b27d917cc161474c/contracts/src/core/EigenDARelayRegistry.sol#L35)을 호출해 해당 릴레이의 URL로 변환할 수 있다.

**액세스 관리**

- 새 릴레이 엔트리를 등록할 수 있는 `Ownable` 역할

**오프체인 사용**

TODO (작성 예정)

### [`EigenDADisperserRegistry`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/core/EigenDADisperserRegistry.sol)

**설명**

EigenDA 네트워크에 등록된 디스퍼서의 Ethereum 주소를 담고 있다. 현재 EigenDA 네트워크는 EigenLabs가 호스팅하는 단일 디스퍼서만 지원한다. 디스퍼서의 URL은 현재 정적이며 변경되지 않고, 문서 사이트의 [Networks](https://docs.eigenda.xyz/networks/mainnet) 섹션에서 찾을 수 있다.

**액세스 관리**

- 새 디스퍼서를 등록할 수 있는 `Ownable` 역할

**오프체인 사용**

TODO (작성 예정)

### [`PaymentVault`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/core/PaymentVault.sol)
**설명**

온디맨드 자금을 에스크로하고, 사용자 예약을 보관하며, 네트워크가 사용하는 전역 결제 파라미터(예: `globalSymbolsPerPeriod`, `reservationPeriodInterval`, `globalRatePeriodInterval`)를 정의하는 결제 컨트랙트다.

**액세스 관리**

- 결제 예약을 설정할 수 있는 `Ownable` 역할

**오프체인 사용**

TODO (작성 예정)

### [`PauserRegistry`](https://github.com/Layr-Labs/eigenlayer-contracts/blob/ac57bc1b28c83d9d7143c0da19167c148c3596a3/src/contracts/permissions/PauserRegistry.sol)

**설명**
임의로 추가하거나 철회할 수 있는 pauser의 상태적 매핑을 관리한다. 이 컨트랙트는 불변으로 배포된다고 가정한다. pauser 매핑은 호출자에 의해 검사된다.
- [`EigenDAServiceManager`](#eigendaservicemanager)에서 배치 확인 로직을 일시 중지하는 선행 조건으로 매핑을 검사한다.
- [`RegistryCoordinator`](#eigendaregistrycoordinator)에서 오퍼레이터 상태 업데이트 로직을 일시 중지하는 선행 조건으로 매핑을 검사한다.

**액세스 관리**
- 기존 pauser를 설정/제거할 수 있는 `Unpauser` (또는 admin) 역할

**오프체인 사용**

TODO (작성 예정)

### [`BLSApkRegistry`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/2f7c93e38f56f292f247981a52bd3619a16b9918/src/BLSApkRegistry.sol)

**설명**
이 컨트랙트는 각 오퍼레이터의 BLS 공개키와, `RegistryCoordinator`만 갱신할 수 있는 쿼럼별 집계 공개키를 저장한다.

**액세스 관리**
- 오퍼레이터 등록/등록 해제를 통한 집계 키 갱신을 호출할 수 있는 `RegistryCoordinator` 역할


**오프체인 사용**

TODO (작성 예정)

### [`IndexRegistry`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/2f7c93e38f56f292f247981a52bd3619a16b9918/src/IndexRegistry.sol)

**설명**
각 쿼럼에 대해 정렬되고 역사적으로 버전 관리되는 오퍼레이터 목록을 유지하며, RegistryCoordinator가 오퍼레이터를 등록하거나 등록 해제하더라도 블록별 전체 이력과 인덱스 할당을 보존한다. 임의 블록에서 오퍼레이터 집합을 재구성할 수 있는 효율적인 read 함수를 제공한다.

**액세스 관리**
- 쿼럼 오퍼레이터를 등록/등록 해제할 때 상태 업데이트를 수행하는 `RegistryCoordinator` 역할

**오프체인 사용**

TODO (작성 예정)

### [`StakeRegistry`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/2f7c93e38f56f292f247981a52bd3619a16b9918/src/StakeRegistry.sol)

**설명**
블록 번호와 쿼럼 전략에 의해 경계가 정해진 스테이크 업데이트를 저장한다.
```solidity
    struct StakeUpdate {
        // the block number at which the stake amounts were updated and stored
        uint32 updateBlockNumber;
        // the block number at which the *next update* occurred.
        /// @notice This entry has the value **0** until another update takes place.
        uint32 nextUpdateBlockNumber;
        // stake weight for the quorum
        uint96 stake;
    }
```

**액세스 관리**
- 스테이킹 전략을 배포하고 수정할 수 있는 `Ownable` 역할
- 쿼럼 오퍼레이터 등록/등록 해제 시 상태 업데이트를 수행하는 `RegistryCoordinator` 역할


**오프체인 사용**

TODO (작성 예정)

### [`SocketRegistry`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/2f7c93e38f56f292f247981a52bd3619a16b9918/src/SocketRegistry.sol)

**설명**
`operator ID => socket`의 상태적 매핑을 저장하며, socket은 오퍼레이터의 DNS 호스트명이다.

**액세스 관리**
- 쿼럼 오퍼레이터 등록/등록 해제 시 상태 업데이트를 수행하는 `RegistryCoordinator` 역할

**오프체인 사용**

TODO (작성 예정)

### [`OperatorStateRetriever`](https://github.com/Layr-Labs/eigenlayer-middleware/blob/2f7c93e38f56f292f247981a52bd3619a16b9918/src/OperatorStateRetriever.sol)
**설명**

오퍼레이터 메타데이터를 가져오기 위해 registry coordinator를 대상으로 포괄적 조회를 수행하는 무상태 읽기 전용 컨트랙트다. 오프체인 EigenDA 서비스가 view 함수에 대해 과도한 RPC 호출을 하지 않도록 저장 프로시저 로직을 묶어 둔다.

**액세스 관리**

N/A

**오프체인 사용**

TODO (작성 예정)

### [`EigenDARegistryCoordinator`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/core/EigenDARegistryCoordinator.sol)

**설명**

이 컨트랙트는 EigenDA의 스테이크, BLS 키, 인덱스, 소켓 레지스트리에 걸친 오퍼레이터 라이프사이클을 조율하며 다음을 처리한다.
- 등록·등록 해제 (registration, deregistration)
- 처닝 (churning)
- 스테이크 업데이트 (stake-updates)
- 쿼럼 생성·설정 (quorum creation/config)
- 과거 쿼럼 비트맵 추적 (historical quorum-bitmap tracking)

**액세스 관리**

- 오퍼레이터 상태 업데이트를 중지할 수 있는 `Pauser` 역할
- 새 쿼럼, 오퍼레이터 집합 파라미터, ejector 파라미터/역할 변경을 추가할 수 있는 `Ownable` 역할
- 오퍼레이터를 강제로 등록 해제하는 퇴출 함수를 호출할 수 있는 `Ejector` 역할


**오프체인 사용**

TODO (작성 예정)

### [`EigenDAEjectionsManager`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/periphery/ejection/EigenDAEjectionManager.sol)

**설명**
응답하지 않는 오퍼레이터를 EigenDA에서 퇴출하는 라이프사이클을 조율한다. `Ejector` 역할이 퇴출을 큐잉하고 완료할 수 있게 해준다. 큐잉된 각 퇴출에는 `Ejector`가 부착한 bond가 대응되며, 대상 오퍼레이터는 "confirmable" 상태가 되기 전 `DelayBlocks` 동안 서명을 제공함으로써 퇴출을 취소할 수 있다.

**액세스 관리**
- 공개 파라미터(예: `DelayBlocks`, `CooldownBlocks`)를 변경할 수 있는 `Ownable` 역할
- 오퍼레이터를 강제로 등록 해제하는 퇴출 함수를 호출할 수 있는 `Ejector` 역할

**오프체인 사용**

TODO (작성 예정)

### [`CertVerifierRouter`](https://github.com/Layr-Labs/eigenda/blob/98a17e884de40a18ed9744e709ccc109adf273d3/contracts/src/integrations/cert/router/EigenDACertVerifierRouter.sol)

**설명**

[여기](../integration/spec/4-contracts.md#eigendacertverifierrouter)를 참고하라.

**액세스 관리**

- 새 activation block number에 새 `EigenDACertVerifier` 엔트리를 추가할 수 있는 `Ownable` 역할

**오프체인 사용**

이 동적 네이밍 패턴은 표준 컨트랙트 키에 대한 오프체인 관리를 요구하며, 이를 통해 클라이언트와 서비스는 모든 컨트랙트 주소를 하드코딩하거나 환경 설정으로 넘기지 않고도 하나의 디렉터리 컨트랙트 참조만으로 온체인 시스템 컨텍스트를 조회할 수 있다.

## 거버넌스 역할

EigenDA 컨트랙트 전반에는 네트워크 환경(예: `mainnet`, `hoodi-testnet`, `hoodi-preprod`, `sepolia-testnet`)에 걸쳐 네 가지 핵심 거버넌스 역할이 존재한다.
- 구현 컨트랙트를 업그레이드할 수 있는 [ERC1967](https://eips.ethereum.org/EIPS/eip-1967) `ProxyAdmin`
- 프로토콜 컨트랙트 전반에서 민감한 상태 변경 작업을 수행할 수 있는 `Owner`
- `ServiceManager`와 `RegistryCoordinator` 컨트랙트의 상태 변경을 중지할 수 있는 `Pauser`. 이 역할은 불변 [`PauserRegistry`](#pauserregistry) 컨트랙트가 관리한다.
- [`EjectionsManager`](#eigendaejectionsmanager) 컨트랙트를 통해 퇴출 요청을 초기화하고 완료할 수 있는 `Ejector`
