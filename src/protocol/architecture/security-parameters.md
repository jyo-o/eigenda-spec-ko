# 보안 파라미터

이 페이지는 블롭 파라미터와 보안 임계값 사이의 관계를 증명한다. 
또한 보안 임계값 제약이 구현된 코드 위치도 안내한다.

## 블롭 파라미터와 재구성 임계값

이 부분에서는 블롭 파라미터를 제시하고, 이를 사용해 재구성 임계값을 도출한다.

### 블롭 파라미터

우리는 **블롭 파라미터**를 **$(n, c, \gamma)$** 튜플로 정의한다.


- $n$ (`MaxNumOperators`): EigenDA에서 허용되는 최대 밸리데이터 수다.  
- $c$ (`NumChunks`): 소거 부호화 이후 인코딩된 전체 청크 수다(2의 거듭제곱이어야 한다).  
- $\gamma$ (`1/CodingRate`): 원본 데이터와 전체 인코딩 청크의 비율로, 중복성을 제공한다(2의 거듭제곱의 역수여야 한다). 표현상의 이유로, 코드에서의 `CodingRate`는 $\gamma$의 역수이며, $\gamma$는 부호 이론에서 사용하는 표준 부호화율임에 유의하라.

블롭 파라미터 중 `CodingRate`와 `NumChunks`는 [인코딩](./encoding.md) 과정에 사용되고, `NumChunks`와 `MaxNumOperators`는 청크 [할당](./assignment.md) 과정에 사용된다.

이 튜플은 아래 구조체에 저장된다([코드 참조](https://github.com/Layr-Labs/eigenda/blob/d8090af76ed69920983bb3781399a91d84d20d10/contracts/src/core/libraries/v1/EigenDATypesV1.sol#L7)).

```solidity
struct VersionedBlobParams {
    uint32 maxNumOperators;
    uint32 numChunks;
    uint8 codingRate;
}
```
각 버전의 블롭 파라미터는 `EigenDAThresholdRegistry` 컨트랙트에 저장된다.
설정은 [여기](https://github.com/Layr-Labs/eigenda/blob/556dc34fcd4774b683cbc78590bccee66a096b42/contracts/script/deploy/eigenda/mainnet.beta.config.toml#L69)에 있으며, 기본 파라미터는 아래와 같다.
```
versionedBlobParams = [
    { 0_maxNumOperators = 3537, 1_numChunks = 8192, 2_codingRate = 8 }
]
```
**MaxNumOperators에 대한 참고**

`MaxNumOperators` 파라미터(n = 3537)는 청크 할당 알고리즘과 보안 임계값 도출에서 사용하는 **상한값** 역할을 한다. 이 상한은 실제로 몇 명의 밸리데이터가 등록하든 관계없이, 재구성 임계값과 기타 보안 속성이 고정되고 예측 가능하게 유지되도록 보장한다.

각 쿼럼에 실제로 등록할 수 있는 밸리데이터 수는 `OperatorSetParam` 구조체의 온체인 `maxOperatorCount` 파라미터로 별도로 제어된다. 현재 쿼럼별 온체인 한도는 다음과 같다.

- Quorum 0 (ETH): 밸리데이터 200명
- Quorum 1 (EIGEN): 밸리데이터 200명
- Quorum 2 (커스텀, Custom): 밸리데이터 15명

쿼럼별 한도는 이 상한을 넘지 않는 한, 블롭 파라미터나 보안 임계값을 변경하지 않고도 거버넌스로 조정할 수 있다.

오퍼레이터 등록 시 `maxOperatorCount`가 어떻게 강제되는지 더 자세한 내용은 [EigenDARegistryCoordinator 
contract](https://github.com/Layr-Labs/eigenda/blob/master/contracts/src/core/EigenDARegistryCoordinator.sol)를 참고하라.


### 재구성 임계값

우리는 `ReconstructionThreshold`를, 즉 블롭을 재구성하는 데 필요한 총 스테이크의 최소 비율을 뜻하는 $r$로 정의한다. 
이 절에서는 [청크 할당 알고리즘](./assignment.md)을 사용할 때 재구성 임계값이 다음과 같음을 증명한다.
$$
r = \frac{c}{c-n} \gamma 
$$
, 여기서 $c > n$이다.
즉, 총 스테이크의 $\frac{c}{c-n} \gamma$를 가진 임의의 밸리데이터 부분집합이 원본 블롭을 재구성하기에 충분한 청크를 공동 소유함을 보이고자 한다. 
형식적으로는, 총 스테이크가 $\sum_{i \in H} \eta_i \geq \frac{c}{c-n} \gamma$인 임의의 밸리데이터 집합 $H$에 대해, $H$에 할당된 청크가 $\sum_{i \in H} c_i \geq \gamma c$를 만족함을 보여야 한다. 

**증명:**

청크 할당 방식에 따라 다음이 성립한다.
$$c_i = \lceil \eta_i(c - n) \rceil $$
$$\geq \eta_i(c - n)$$

따라서 $\sum_{i \in H} \eta_i \geq \frac{c}{c-n} \gamma$이므로 다음을 얻는다.
$$ \sum_{i \in H} c_i \geq \sum_{i \in H} \eta_i (c-n) \geq \frac{c}{c-n} \gamma \cdot (c - n) = \gamma c$$

이제 우리는 총 스테이크의 $r$을 가진 임의의 밸리데이터 부분집합이 최소 $\gamma c$개의 청크를 소유함을 보였으며, Reed-Solomon 인코딩의 성질 때문에 이는 원래 블롭 재구성을 보장한다.

앞 절에서 보인 것처럼 기본값은 $n = 3537$, $c = 8192$, $\gamma = 1/8$이며, 이때 재구성 임계값 $r = 22\%$를 얻는다.

### 직관: 청크 할당에서의 손실
재구성 임계값을 자세히 보면, 이는 부호화율에 다음 계수를 곱한 값으로 주어진다.  

$$
\frac{c}{c-n} > 1
$$

이는 실제로는, 어떤 밸리데이터 집단이 재구성을 보장하려면 이론적 임계값보다 **더 많은 스테이크**를 보유해야 함을 뜻한다.  

이상적인 세계라면, 총 스테이크의 $\gamma$ 비율을 가진 임의의 밸리데이터 부분집합은 청크도 $\gamma$ 비율만큼 보유하게 되고, 따라서 블롭을 복구할 수 있다.
하지만 현실에서는 청크 할당이 이산적이기 때문에 손실이 발생한다. 밸리데이터에 할당된 청크 비율은 그 밸리데이터의 스테이크 비율보다 **작을 수 있다**.  

예를 들어 청크가 10개이고 밸리데이터가 3명이며, 각자가 스테이크의 1/3씩을 가진다고 하자. 할당 알고리즘을 사용하면 다음과 같을 수 있다.  
- Validator 1 → 청크 4개
- Validator 2 → 청크 3개
- Validator 3 → 청크 3개

여기서 Validator 2는 스테이크의 33%를 가지지만 청크는 30%만 가진다. 이러한 손실이 재구성 임계값 충족 여부를 좌우할 수 있다.  

이 불일치는 밸리데이터 수가 많아질수록 더 두드러진다.
1천만 명의 밸리데이터가 모두 동일한 스테이크를 가지고 있지만, 전체 할당할 청크가 1만 개뿐이라고 상상해 보라. 이 경우 극히 일부 밸리데이터만 최소 1개 이상의 청크를 받을 수 있고, 대부분은 아예 받지 못한다. 손실이 매우 크다.
이 때문에 `MaxNumOperators`는 재구성 임계값을 결정하는 중요한 파라미터가 된다. 청크 수에 비해 밸리데이터 수가 많을수록, 할당 불균형에서 오는 손실이 더 커진다.  


## BFT 보안

블롭 파라미터와 재구성 임계값 사이의 관계를 정립했으므로, 이제 Byzantine Fault Tolerant (BFT) 보안 모델과 그것이 블롭 파라미터와 어떻게 연결되는지 살펴본다. 
### 보안 임계값 정의
이 절에서는 위에서 확립한 재구성 속성을 바탕으로 EigenDA의 세이프티 및 라이브니스 속성을 정의하고 증명한다.

블롭의 Byzantine 라이브니스 및 세이프티 속성은 `SecurityThresholds` 모음으로 지정된다.

- `ConfirmationThreshold` - DA 인증서를 유효하게 만들기 위해 서명해야 하는 최소 스테이크 비율을 정의한다.
- `SafetyThreshold` - 유효한 DA 인증서를 가진 블롭을 사용할 수 없게 만들기 위해 공격자가 제어해야 하는 총 스테이크의 최소 비율을 의미한다.
- `LivenessThreshold` - 라이브니스 실패를 일으키기 위해 공격자가 제어해야 하는 총 스테이크의 최소 비율을 의미한다.

### Confirmation Threshold를 설정하는 방법

BFT 보안 모델에서 `SafetyThreshold`와 `LivenessThreshold`는 클라이언트가 추정한다. `SafetyThreshold`는 인증서에 서명하지만 데이터를 제공하지 않는 적대자가 제어하는 최대 스테이크이고, `LivenessThreshold`는 인증서에 서명하지 않는 적대자가 제어하는 최대 스테이크다.

`ConfirmationThreshold`는 다음 두 기준에 따라 설정된다.

**1. Confirmation Threshold와 Safety Threshold**

유효한 DA 인증서를 가진 각 블롭이 실제로 사용 가능하도록 하려면, `ConfirmationThreshold`를 설정할 때 다음 부등식을 만족해야 한다. 

`ConfirmationThreshold` - `SafetyThreshold` >= `ReconstructionThreshold` (1)

직관적으로, 적대자가 `SafetyThreshold`보다 적은 스테이크만 제어한다면, 유효한 DA 인증서를 형성하기 위해서는 최소 `ConfirmationThreshold` - `SafetyThreshold`만큼의 정직한 밸리데이터가 서명해야 한다. 
따라서 `ConfirmationThreshold` - `SafetyThreshold` >= `ReconstructionThreshold`이면, 정직한 밸리데이터가 블롭을 재구성하기에 충분히 큰 청크 집합을 소유하게 된다.

⚠️
기본 설정을 바꾸려는 경우, `SafetyThreshold`를 33% 이상으로 설정할 것을 강력히 권장한다.

**2. Confirmation Threshold와 Liveness Threshold**

`ConfirmationThreshold`와 `LivenessThreshold`는 다음 부등식을 만족한다.

`ConfirmationThreshold` <= 1 - `LivenessThreshold` (2)

이는 유효한 인증서가 최소 `ConfirmationThreshold`의 스테이크 서명을 요구하기 때문이다. 만약 `ConfirmationThreshold`가 1 - `LivenessThreshold`보다 크다면, 적대자는 단순히 인증서에 서명하지 않음으로써 라이브니스 실패를 일으킬 수 있다.

요약하면, `SafetyThreshold`와 `LivenessThreshold`는 `ConfirmationThreshold`의 선택에 따라 달라진다. 아래 그림은 이 보안 임계값들 사이의 관계를 보여준다.

![image](../../assets/security_thresholds.png)

독자의 참고를 위해, 재구성 임계값이 22%라고 가정했을 때의 보안 임계값 표를 아래에 제시한다.

| 확정 임계값 (Confirmation Threshold) | 세이프티 임계값 (Safety Threshold) | 라이브니스 임계값 (Liveness Threshold) |
| :------: | :------: | :------: |
|  55%    |  33%  |   45%  |
|  60%    |  38%  |   40%  |
|  65%    |  43%  |   35%  |

### 구현 세부사항

코드에서는 이 문서의 표기와 약간 다른 이름을 사용한다.  
다음은 이 문서의 표기와 코드 변수명 사이의 매핑이다.  

- `ConfirmationThreshold` → `securityThresholds.confirmationThreshold` (percent 단위)
- `SafetyThreshold` → `securityThresholds.adversaryThreshold` (percent 단위)
- $c$ → `blobParams.numChunks`
- $n$ → `blobParams.maxNumOperators`
- $\gamma$ → 1 / `blobParams.codingRate`

코드에서는 `SafetyThreshold`를 `adversaryThreshold`라고 부른다는 점에 유의하라.

또한 `securityThresholds.confirmationThreshold`와 `securityThresholds.adversaryThreshold`는 percent 단위로 표현되며, 저장된 정수값이 곧 해당 퍼센트다. 
예를 들어 `securityThresholds.confirmationThreshold = 55`는 `ConfirmationThreshold = 55%`를 의미한다.

**1. 세이프티 임계값 (Safety Threshold)**

위의 부등식 (1)에 대한 검사는 다음과 같이 구현된다([코드 참조](https://github.com/Layr-Labs/eigenda/blob/b06b0bf50917bb6aa1967d1dc12d5b7de815562f/contracts/src/integrations/cert/libraries/EigenDACertVerificationLib.sol#L163)).

```solidity
// Check for potential underflow: maxNumOperators must not exceed numChunks
if (blobParams.maxNumOperators > blobParams.numChunks) {
    revert SecurityAssumptionsNotMet(
        ...
    );
}

uint256 lhs = blobParams.codingRate * (blobParams.numChunks - blobParams.maxNumOperators) * (securityThresholds.confirmationThreshold - securityThresholds.adversaryThreshold);
uint256 rhs = 100 * blobParams.numChunks;

if (!(lhs >= rhs)) {
    revert SecurityAssumptionsNotMet(
        ...
    );
}
```
먼저 코드는 총 청크 수가 총 밸리데이터 수보다 커야 함을 확인한다 $(c > n)$. 그래야 `ReconstructionThreshold`가 의미를 가진다. 그 다음 아래 부등식을 검증한다.  

`blobParams.codingRate * (blobParams.numChunks - blobParams.maxNumOperators) * (securityThresholds.confirmationThreshold - securityThresholds.adversaryThreshold) >= 100 * blobParams.numChunks`

위 부등식은 다음과 같이 다시 쓸 수 있다.
`(blobParams.numChunks - blobParams.maxNumOperators) / 100 >= blobParams.numChunks / (blobParams.codingRate * (blobParams.numChunks - blobParams.maxNumOperators))`

이 절의 시작 부분에 나온 표기 매핑으로 변수를 치환하고 정리하면 다음을 얻는다.  
`(ConfirmationThreshold - SafetyThreshold) >= (c / (c - n)) * γ`.

앞서 `ReconstructionThreshold = (c / (c - n)) * γ, (c > n)`임을 기억하라([재구성 임계값](#reconstruction-threshold) 참고).
따라서 위 부등식은 앞 절의 부등식 (1)과 정확히 동일하다.  

**2. 라이브니스 임계값 (Liveness Threshold)**

`LivenessThreshold`는 코드에 직접 등장하지 않지만, 사용자는 confirmation `ConfirmationThreshold`를 설정할 때 방정식 (2)를 염두에 두어야 한다. 

**시스템 기본값**

보안 임계값은 다음과 같이 설정된다([코드 참조](https://github.com/Layr-Labs/eigenda/blob/730ab91d41a8ba2cae141d782adcb4aec2aaaa0b/contracts/script/deploy/certverifier/config/v2/sepolia/testnet.config.json#L4)).

```
{
    "eigenDAServiceManager": "0x3a5acf46ba6890B8536420F4900AC9BC45Df4764",
    "eigenDAThresholdRegistry": "0x0DA66C1930Acc54809093Bb42f2e6a4bE21d5403",
    "defaultSecurityThresholds": {
        "0_confirmationThreshold": 55,
        "1_adversaryThreshold": 33
    },
    
    "quorumNumbersRequired": "0x0001"
}
```

기본적으로 `ConfirmationThreshold`는 55%다. 기본 `ReconstructionThreshold` = 22%일 때, 이 기본 `ConfirmationThreshold`는 `SafetyThreshold` 33%와 `LivenessThreshold` 45%를 준다. 
