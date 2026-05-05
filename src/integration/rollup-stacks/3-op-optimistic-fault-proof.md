# Cannon을 사용한 OP 옵티미스틱 부정 증명

이 문서는 **EigenDA** 블롭 도출 (blob derivation, **Hokulea** 사용)을 OP 도출 파이프라인에 통합하고, 기본 OP Fault-Proof VM (FPVM)으로 이를 보호하는 방법을 설명한다.

Upgrade 16의 [Interop Contracts proposal](https://gov.optimism.io/t/upgrade-16-proposal-interop-contracts-stage-1-and-go-1-23-support-in-cannon/10037)는 **Cannon**에 **Kona** 부정 증명 프로그램을 추가하여, Kona로 컴파일된 MIPS-ELF 바이너리 실행을 가능하게 한다. 우리는 Kona를 Hokulea로 확장해, EigenDA 기반 롤업이 공식 OP 부정 증명 시스템에 의존할 수 있게 한다. *스펙은 아직 작업 중이다.*

---

## OP 부정 증명 요약

1. 누구나 **op-challenger**를 실행해 L2 출력에 분쟁을 제기할 수 있다.
2. 플레이어들은 정해진 시계 데드라인 안에서 번갈아 수를 둔다. 시계가 만료될 때까지 수가 두어지지 않으면, 마지막에 둔 사람이 이긴다.
3. 게임 깊이가 제한되어 있어 분쟁은 단일 VM 단계로 축소되며, **Cannon**이 이를 재실행한다. 따라서 모든 단계가 부정 증명 가능해야 한다.

---

## EigenDA를 사용한 L2 합의

| 컴포넌트 | 목적 | 실행 위치 |
|-----------|---------|-------------|
| **Kona**  | OP 도출 파이프라인 | Cannon |
| **Hokulea** | EigenDA 블롭 도출 | Cannon |

두 부분 모두 단일 MIPS-ELF로 컴파일된다. 챌린지가 제기될 때마다 Cannon이 이를 실행한다.

---

## L1에서 EigenDA 블롭 도출의 한 명령을 증명하기

| VM 명령 종류 | 검증 종류 | 처리 방법 |
|--------------------|--------------------|----------|
| 실행 단계     | 로직              | 인코딩된 페이로드를 롤업 페이로드로 변환할 때의 잘못된 실행 등 어떤 처리 로직이든 재실행할 수 있도록 MIPS 명령이 스마트 컨트랙트에 구현되어 있다 |
| 프리이미지 조회   | 데이터               | L1 Preimage Oracle 컨트랙트에서 올바른 키-값 쌍이 필요 |

분쟁 대상이 되는 명령이 프리이미지 조회인 경우, 플레이어는 먼저 올바른 키-값 쌍을 preimage oracle 컨트랙트에 제출한 뒤, 최종 명령을 해결해야 한다. Preimage Oracle은 요구되는 키-값 쌍 관계가 성립하지 않으면 제출된 어떤 값도 무시한다. 어느 한쪽이 타이머가 만료되기 전에 유효한 프리이미지를 제공하지 못하면, 그쪽이 게임을 잃는다.

---

## 온체인 프리이미지 인프라

Cannon은 [`PreimageOracle.sol`](https://github.com/ethereum-optimism/optimism/blob/develop/packages/contracts-bedrock/src/cannon/PreimageOracle.sol)에 의존한다.

```solidity
mapping(bytes32 => uint256) public preimageLengths;
mapping(bytes32 => mapping(uint256 => bytes32)) public preimageParts;
mapping(bytes32 => mapping(uint256 => bool)) public preimagePartOk;
```

EigenDA 블롭 도출은 세 가지 프리이미지가 필요하다.

1. **인증서 유효성**
2. **블롭 위의 점 오프닝(point opening)**

프리이미지의 키는 [reserved addresses](https://github.com/Layr-Labs/hokulea/tree/master/docs)의 `keccak256(address)` ([OP spec](https://specs.optimism.io/fault-proof/index.html#type-3-global-generic-key)에 따라 *type 3*로 접두사를 붙임)이다.

프리이미지와 (키-값) 쌍 사이의 관계는 다음과 같은 컨트랙트로 명시할 수 있다.

- DA 인증서의 유효성을 확립하기 위해 **certVerifier Router**를 사용하며, 프리이미지는 boolean이다.
- 블롭에 대한 KZG 점 오프닝을 검증하며(EigenDA의 `BN254` 라이브러리 사용), 프리이미지는 EigenDA 블롭에서 가져온 32바이트다.

---

## OP-Challenger의 의무

- **로직 단계:** MIPS 명령 재실행을 위한 증명 데이터를 자동으로 준비한다.
- **프리이미지 단계:** EigenDA에서 블롭을 다운로드하고, 점 오프닝 증명을 구성한 뒤, 프리이미지를 L1에 제출한다.

이 통합은 모든 로직 또는 데이터 단계가 부정 증명 가능하게 만들어, EigenDA 롤업이 공식 OP 보안 모델의 혜택을 누릴 수 있게 한다.
