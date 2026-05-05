# 탈중앙화 밸리데이터 집합 거버넌스

## 개요

EigenDA의 밸리데이터 집합 거버넌스는 밸리데이터의 진입과 이탈을 탈중앙화된 방식으로 관리한다. 이 문서는 밸리데이터가 EigenDA 밸리데이터 집합을 떠나고 합류하는 방식을 지배하는 퇴출과 churn 프로토콜을 설명한다.

프로토콜에는 다음이 포함된다.
- 퇴출: 디스퍼서가 성능이 낮은 밸리데이터를 퇴출할 수 있으며, 밸리데이터는 퇴출을 취소할 수 있다.
- Churner: 밸리데이터 집합이 가득 찼을 때 새 밸리데이터가 참여할 수 있도록 가장 적은 스테이크를 가진 밸리데이터를 제거하는 온체인 함수다.

## 1. 퇴출 프로토콜

퇴출 프로토콜은 정직하지만 성능이 낮은 밸리데이터를 디스퍼서가 퇴출할 수 있게 함으로써 EigenDA의 라이브니스와 서비스 품질을 유지한다.

### 1.1 프로토콜 행위자

| 행위자 (Actor) | 역할 (Role) | 구현 (Implementation) |
|-------|------|----------------|
| **Ejector** (Disperser) | 밸리데이터 성능을 모니터링하고 퇴출을 시작함 | [`ejector/`](https://github.com/Layr-Labs/eigenda/tree/master/ejector) |
| **Ejectee** (Validator) | 퇴출 시도를 감시하고 부당한 퇴출에 대응함 | [`node/ejection/ejection_sentinel.go`](https://github.com/Layr-Labs/eigenda/blob/master/node/ejection/ejection_sentinel.go) |
| **Ejection Manager** | 퇴출 라이프사이클을 조율하는 스마트 컨트랙트 | [`EigenDAEjectionManager.sol`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/EigenDAEjectionManager.sol) |

### 1.2 퇴출 시작

퇴출 라이프사이클은 [`ejector/ejection_manager.go:127-193`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejection_manager.go#L127-L193)의 `BeginEjection()` 메서드가 관리하며, 이는 온체인 퇴출을 시작하기 전 모든 사전 검사를 수행한다.

#### 1.2.1 Ejector 권한 부여

권한이 있는 디스퍼서만 퇴출을 시작할 수 있다. 권한 있는 디스퍼서 주소는 `EigenDAEjectionManager` 컨트랙트의 allow-list에 저장된다. 초기에는 EigenLabs가 운영하는 EigenDA 디스퍼서만 이 목록에 들어 있다. 추가 디스퍼서가 사용 가능해지면 목록을 확장할 수 있다.

**구현:** 컨트랙트는 AccessControl을 사용해 `EJECTOR_ROLE`을 검사하는 `onlyEjector` modifier([`EigenDAEjectionManager.sol:66-69`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/EigenDAEjectionManager.sol#L66-L69))로 이를 강제한다.

#### 1.2.2 자동 퇴출 결정 로직

디스퍼서는 구성 가능한 시간 창(`performance_evaluation_window`, 기본값: 10분) 동안 밸리데이터 성능을 모니터링하고 각 밸리데이터의 `signing_rate`를 계산한다.

밸리데이터는 다음 조건을 **모두** 만족할 때만 퇴출 대상이 된다.

1. **서명률 0**: 평가 창 동안 해당 밸리데이터의 `signing_rate`가 0이다.
2. **쿨다운 경과**: 마지막 퇴출 시도 이후 `DISPERSER_COOL_DOWN`이 지났다.
3. **선택적 비참여**: 같은 기간 동안 다른 밸리데이터는 0이 아닌 signing rate를 보인다.

이 규칙은 네트워크 전체 장애 중에는 퇴출이 발생하지 않도록 하며, 성능이 낮으면서 반복적으로 퇴출을 취소하는 잠재적으로 악의적인 밸리데이터로 인해 트랜잭션 수수료가 낭비되는 것을 제한한다.

**구현:** 평가 로직은 [`ejector/ejector.go:102-184`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejector.go#L102-L184)에 있다. 퇴출 기준은 다음과 같이 구현된다.

```go
// ejector/ejector.go:146
isEjectable := signingRate.GetSignedBatches() == 0 && signingRate.GetUnsignedBatches() > 0
```

이는 밸리데이터가 서명할 배치는 있었지만 실제로는 0개에 서명한 경우에만 퇴출 가능하다는 뜻이다(선택적 비참여). 평가 창은 [`ejector/ejector_config.go:41-45`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejector_config.go#L41-L45)의 `EjectionCriteriaTimeWindow`로 구성된다.

#### 1.2.3 비퇴출 목록

디스퍼서는 실제로 의무를 수행하지 않으면서 퇴출을 반복적으로 취소하는 밸리데이터를 처리하기 위해 비퇴출 목록을 유지한다. 밸리데이터의 실패한 퇴출 시도가 `MAX_FAILURE_TIMES`에 도달하면 이 목록에 추가되고 **자동 퇴출이 중지된다**. 이후에는 이 밸리데이터를 처리하기 위해 사람의 개입이 필요하다. 이 목록은 수동으로도 구성할 수 있다.

**구현:** 비퇴출 목록(`ejectionBlacklist`)은 [`ejector/ejection_manager.go:54-60`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejection_manager.go#L54-L60)에서 유지된다. 실패한 시도는 `failedEjectionAttempts` 맵(lines 68-72)에서 추적되며, `handleAbortedEjection` (lines 384-412)에서 밸리데이터가 블랙리스트에 추가된다. 임계값은 [`ejector/ejector_config.go:53-54`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejector_config.go#L53-L54)의 `MaxConsecutiveFailedEjectionAttempts`로 구성되며, 기본값은 5다.

#### 1.2.4 수동 퇴출

성능 모니터링에 기반한 자동 퇴출 외에도, 디스퍼서는 특정 밸리데이터에 대해 수동으로 퇴출을 시작할 수 있다.

### 1.3 스마트 컨트랙트의 퇴출 로직

`EigenDAEjectionManager` 컨트랙트는 퇴출 요청을 수락하기 전에 다음 제약을 강제한다.

1. **속도 제한**: 같은 밸리데이터에 대한 이전 퇴출 시도 이후 최소 `EJECTION_COOL_DOWN` (30분)이 지나야 한다.
2. **동시성 제어**: 어떤 시점에도 밸리데이터당 활성 퇴출은 최대 하나만 허용된다.

유효한 퇴출 요청을 수락하면 컨트랙트는 다음을 수행한다.
1. 퇴출을 컨트랙트 저장소에 기록한다.
2. `RESPONSE_TIME` (30분) 길이의 취소 창을 시작한다.
3. 밸리데이터가 모니터링하는 퇴출 이벤트를 발생시킨다.

**구현:** 제약 검사는 [`EigenDAEjectionLib.sol`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/libraries/EigenDAEjectionLib.sol)에서 강제된다.

```solidity
// EigenDAEjectionLib.sol:36-42
require(ejectee.record.proceedingTime == 0, "Ejection already in progress");
require(ejectee.lastProceedingInitiated + s().cooldown <= block.timestamp, "Ejection cooldown not met");

ejectee.record.ejector = ejector;
ejectee.record.quorums = quorums;
ejectee.record.proceedingTime = uint64(block.timestamp) + s().delay;
ejectee.lastProceedingInitiated = uint64(block.timestamp);
```

첫 번째 `require`는 동시성 제어(밸리데이터당 하나의 퇴출)를 강제하고, 두 번째는 쿨다운 기간을 강제하며, `delay` 파라미터는 취소 창 지속 시간을 설정한다.

### 1.4 밸리데이터 방어(취소)

#### 1.4.1 퇴출 모니터링

각 밸리데이터 노드는 [`node/ejection/ejection_sentinel.go`](https://github.com/Layr-Labs/eigenda/blob/master/node/ejection/ejection_sentinel.go)에 있는 ejection sentinel을 실행해, 해당 밸리데이터를 대상으로 하는 퇴출 이벤트를 `EigenDAEjectionManager` 컨트랙트에서 지속적으로 감시한다.

#### 1.4.2 취소 모드

밸리데이터는 신뢰된 디스퍼서 목록을 통해 구성 가능한 두 가지 모드 중 하나로 동작한다.

| 모드 (Mode) | 조건 (Condition) | 동작 (Behavior) |
|------|-----------|----------|
| **Mode 1** | Ejector가 신뢰된 디스퍼서 목록에 있음 | 취소를 보내지 않음(validator가 ejector의 판단을 신뢰함) |
| **Mode 2** | Ejector가 신뢰된 디스퍼서 목록에 없음 | 밸리데이터가 온라인이고 규격에 맞는 소프트웨어 버전을 실행 중이면 취소 |

**기본 설정:** 신뢰된 디스퍼서 목록은 기본적으로 비어 있으므로, 밸리데이터는 모든 ejector에 대해 Mode 2로 동작한다.

**참고:** 밸리데이터는 취소 트랜잭션을 제출할 지갑을 구성해야 한다. 대부분의 밸리데이터가 취소 인프라를 갖추기 전까지는 EigenDA 디스퍼서만 유효한 ejector로 권한 부여된다.


#### 1.4.3 취소 프로세스

퇴출을 취소하려면 밸리데이터는 다음을 수행한다.

1. **취소 메시지 생성**
   - Chain ID (어느 L1 블록체인인지 식별)
   - 밸리데이터 주소
   - 퇴출이 시작된 블록 높이

2. **메시지 서명**
   - 밸리데이터의 BLS 개인키로 서명한다.

3. **트랜잭션 제출**
   - 서명된 취소 메시지를 포함해 `EigenDAEjectionManager`로 트랜잭션을 보낸다.

취소가 `RESPONSE_TIME` 창 안에 수신되고 서명이 유효하면 퇴출은 취소되고 밸리데이터는 밸리데이터 집합에 남는다.

### 1.5 퇴출 최종화

`RESPONSE_TIME` 창이 만료되기 전까지 유효한 취소가 수신되지 않으면, 어떤 디스퍼서든 컨트랙트에 최종화 트랜잭션을 제출해 퇴출을 마무리할 수 있다. 최종화되면 밸리데이터는 [`EigenDARegistryCoordinator`](../contracts.md#eigendaregistrycoordinator) 호출을 통해 EigenDA 밸리데이터 집합에서 등록 해제된다.


### 1.6 퇴출 후 재합류

퇴출된 밸리데이터는 밸리데이터 집합에 다시 합류하기 전 **1일**의 쿨다운 기간을 거쳐야 한다.

### 1.7 프로토콜 파라미터

| 파라미터 (Parameter) | 값 (Value) | 설명 (Description) | 구현 (Implementation) |
|-----------|-------|-------------|----------------|
| `RESPONSE_TIME` | 30 minutes | 취소 창 지속 시간 | [`EigenDAEjectionStorage.sol:40-42`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/libraries/EigenDAEjectionStorage.sol#L40-L42)의 `delay` |
| `EJECTION_COOL_DOWN` | 30 minutes | 같은 밸리데이터에 대한 퇴출 시도 간 최소 시간 | [`EigenDAEjectionStorage.sol:40-42`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/libraries/EigenDAEjectionStorage.sol#L40-L42)의 `cooldown` |
| `DISPERSER_COOL_DOWN` | 24 hours (default) | 실패한 시도 후 퇴출 재시도 전 쿨다운 | [`ejector/ejector_config.go:50-51`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejector_config.go#L50-L51)의 `EjectionRetryDelay` |
| `MAX_FAILURE_TIMES` | 5 (default) | 비퇴출 목록에 추가되기 전 실패 가능한 퇴출 시도 수 | [`ejector/ejector_config.go:53-54`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejector_config.go#L53-L54)의 `MaxConsecutiveFailedEjectionAttempts` |
| `performance_evaluation_window` | 10 minutes (default) | signing rate 계산 시간 창 | [`ejector/ejector_config.go:41-45`](https://github.com/Layr-Labs/eigenda/blob/master/ejector/ejector_config.go#L41-L45)의 `EjectionCriteriaTimeWindow` |
| Rejoin cool-down | 1 day | 퇴출된 밸리데이터가 재합류하기 전 대기 시간 | (Contract-level parameter) |

### 1.9 구현 참조

| 구성 요소 (Component) | 경로 (Path) |
|-----------|------|
| 퇴출 서비스 (Ejector service) | [`ejector/`](https://github.com/Layr-Labs/eigenda/tree/master/ejector) |
| 퇴출 센티넬 (Ejection sentinel) | [`node/ejection/ejection_sentinel.go`](https://github.com/Layr-Labs/eigenda/blob/master/node/ejection/ejection_sentinel.go) |
| 퇴출 매니저 컨트랙트 (Ejection manager contract) | [`contracts/src/periphery/ejection/EigenDAEjectionManager.sol`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/EigenDAEjectionManager.sol) |
| 퇴출 라이브러리 (Ejection library) | [`contracts/src/periphery/ejection/libraries/EigenDAEjectionLib.sol`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/libraries/EigenDAEjectionLib.sol) |
| 퇴출 타입 (Ejection types) | [`contracts/src/periphery/ejection/libraries/EigenDAEjectionTypes.sol`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/libraries/EigenDAEjectionTypes.sol) |
| 퇴출 스토리지 (Ejection storage) | [`contracts/src/periphery/ejection/libraries/EigenDAEjectionStorage.sol`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/periphery/ejection/libraries/EigenDAEjectionStorage.sol) |

---

## 2. Churning 프로토콜

churning 프로토콜은 최대 밸리데이터 수용량에 도달했을 때 새로운 밸리데이터가 EigenDA 밸리데이터 집합에 합류하는 방식을 지배한다. churning 로직은 전적으로 온체인에서 계산된다.

### 2.1 개요

밸리데이터 집합이 최대 수용량에 도달한 경우, 새 밸리데이터는 가장 적은 스테이크를 가진 기존 밸리데이터를 "churning out"함으로써만 들어올 수 있다. 스마트 컨트랙트는 가장 작은 스테이크를 가진 밸리데이터를 자동으로 식별해 퇴출하고, 더 높은 스테이크를 가진 신규 밸리데이터를 위한 공간을 만든다.

### 2.2 온체인 churn 선택

[`EigenDARegistryCoordinator`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/core/EigenDARegistryCoordinator.sol) 컨트랙트는 다음 churn 선택 로직을 구현한다.

1. 새 밸리데이터가 등록을 시도하고, 밸리데이터 집합이 최대 용량에 도달해 있다.
2. 컨트랙트가 집합 내 현재 모든 밸리데이터를 순회하며 가장 적은 스테이크를 가진 밸리데이터를 식별한다.
3. 가장 적은 스테이크를 가진 밸리데이터를 자동으로 등록 해제한다.
4. 새 밸리데이터를 등록한다. 

**구현:** 메인 등록 로직은 `registerOperator()`([`EigenDARegistryCoordinator.sol:108-142`](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/core/EigenDARegistryCoordinator.sol#L108-L142))에 있으며, 오퍼레이터 수가 `maxOperatorCount`를 초과하는지 확인하고 `_churnOperator()`를 호출한다. `_churnOperator()` 함수는 전수 탐색을 수행한다.

```solidity
// EigenDARegistryCoordinator.sol:157-178
function _churnOperator(uint8 quorumNumber) internal {
    bytes32[] memory operatorList = indexRegistry().getOperatorListAtBlockNumber(quorumNumber, uint32(block.number));
    require(operatorList.length > 0, "RegCoord._churnOperator: no operators to churn");

    // Find the operator with the lowest stake
    bytes32 operatorToChurn;
    uint96 lowestStake = type(uint96).max;
    for (uint256 i; i < operatorList.length; i++) {
        uint96 operatorStake = stakeRegistry().getCurrentStake(operatorList[i], quorumNumber);
        if (operatorStake < lowestStake) {
            lowestStake = operatorStake;
            operatorToChurn = operatorList[i];
        }
    }

    // Deregister the operator with the lowest stake
    bytes memory quorumNumbers = new bytes(1);
    quorumNumbers[0] = bytes1(uint8(quorumNumber));
    _deregisterOperator({operator: blsApkRegistry().pubkeyHashToOperator(operatorToChurn), quorumNumbers: quorumNumbers});
}
```

이는 모든 오퍼레이터를 순회해 최소 스테이크 보유자를 찾고, 그를 자동으로 등록 해제한다.
