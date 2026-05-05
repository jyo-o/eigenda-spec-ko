# EigenDA OP 보안 통합

이 문서는 EigenDA가 Optimism (OP) Stack에 어떻게 결합되는지에 대한 개요를 제시한다.
- L2 롤업에서의 `write` 및 `read` 경로
- (op-batcher가 잘못 동작하더라도) `read` 경로가 라이브 상태를 유지해야 하는 이유
- OP 도출 (derivation) 파이프라인에 EigenDA 단계 추가
- EigenDA 도출 규칙을 정의하고 구현하는 Rust 라이브러리, Hokulea
- 인터랙티브 부정 증명 VM과 zkVM 모두에서 Hokulea가 동작하는 방식

## L2 합의에서의 Write 및 Read 경로

롤업 시스템은 두 부분으로 나눌 수 있다. L1에 쓰는 write 경로와 L1에서 읽는 read 경로.

| 경로      | 방향 | 목적                                    | 주요 행위자                   |
| --------- | --------- | ------------------------------------------ | ---------------------------- |
| **Write**| L2 → L1   | 사용자 트랜잭션을 사용한 저비용 L2 블록 생산  | `op-batcher` + EigenDA 프록시 |
| **Write**| L1에서 직접   | 검열 저항 + 입금        | 롤업 사용자        + Optimism Portal     |
| **Read**  | L1 → L2   | 세이프티 – 모든 노드가 동일한 블록 목록을 본다 | OP 도출 파이프라인       |


- `write 경로`는 L2 합의의 라이브니스 (liveness)를 보장한다. 이는 op-batcher가 생산한 L2 배치와 L1 입금 트랜잭션으로 구성된다.
- `read 경로`는 L2 합의의 세이프티 (safety)를 통제한다. 모든 L2 합의 노드가 동일한 L2 배치 목록과 L1 시스템/입금 트랜잭션을 보게 함으로써, EVM이 동일한 L2 상태를 생산할 수 있도록 한다.

read 경로가 멈추면 정직한 노드는 잘못된 state root를 분쟁(dispute)하기 위해 필요한 블록 높이에 도달할 수 없다.

### L2 Write 경로(해피 플로우)
- op-batcher가 사용자 트랜잭션을 묶는다.
- 압축된 배치를 EigenDA 프록시로 보내고, 프록시는 이를 EigenDA 블롭으로 변환한다. 프록시는 블롭을 EigenDA로 보내고 반환된 인증서를 op-batcher로 전달한다.
- EigenDA 인증서는 L1 Rollup Inbox에 게시된다.
![](../../assets/integration/op-integration-high-level.png)

### L2 Read 경로

L1에서의 read 경로가 L2 합의를 결정한다. OP는 OP [spec](https://specs.optimism.io/protocol/derivation.html#l2-chain-derivation-pipeline)에서 도출 파이프라인을 정의했다.
Golang의 [op-program](https://github.com/ethereum-optimism/optimism/tree/develop/op-program)과 Rust의 [Kona](https://github.com/op-rs/kona/tree/main)
가 모두 도출 파이프라인을 구현한다. 위 다이어그램과 같이, 도출 파이프라인은 L1 트랜잭션을 L2 블록인 Payload Attributes로 변환하는 단계들로 구성된다.

보안 통합을 지원하기 위해, 우리는 OP 도출 파이프라인에 Eigenda 섹션을 정의하고 삽입했다. 위 다이어그램에서 EigenDA가 OP 도출 파이프라인의 어디에, 어떤 규칙을 삽입하는지 표시했다.
Eigenda 프록시와 Hokulea는 모두 EigenDA 블롭 도출을 구현한다.

## EigenDA를 사용한 L2 Read 경로

다이어그램에 나온 대로, op-node는 EigenDA 블롭을 가져오기 위해 eigenda-proxy의 `read 경로`를 사용한다. 프록시는 다음을 검사한다.
- 인증서가 충분한 스테이크를 가지고 유효한지
- 인증서가 오래되지 않았는지
- EigenDA에서 블롭을 조회하고 KZG 검증을 수행
- 데이터를 디코딩해 다음 단계로 전달

자세한 내용은 [secure integration](../spec/6-secure-integration.md) 페이지를 참고하라. EigenDA 도출이 유지하려는 핵심 속성은 다음과 같다.

- 결정성(Determinism) – DA 인증서당 고유한 블롭 하나.
- 라이브니스(Liveness) – 체인을 멈출 수 있는 어떤 것도 폐기.

eigenda-proxy와 Hokulea는 모두 이러한 속성을 유지한다.

## L1에서의 정확성 증명

롤업의 보안은 L1에 게시된 잘못된 L2 상태를 챌린지할 수 있는 증명 가능한 방법이 있는지에 의해 결정된다.
이 섹션에서는 우리의 OP 보안 통합 라이브러리인 **Hokulea**를 다룬다.

### OP FPVM 간단 소개

L2 상태의 정확성은 도출 규칙에 의해 결정되며, 이는 Go [op-program](https://github.com/ethereum-optimism/optimism/tree/develop/op-program)과 Rust [Kona](https://github.com/op-rs/kona/tree/main) 양쪽에 구현되어 있다.

인터랙티브 부정 증명 (fault proof)에서는 도출 로직이 바이너리 ELF 파일로 패키징되어 FPVM(Cannon, Asterisc 등) 내부에서 실행될 수 있다.

FPVM은 도출 파이프라인을 다시 실행하기 위해 ELF 바이너리와 데이터(L2 배치와 L1 입금)가 모두 필요하다.
op-node가 합의에 도달하기 위해 했던 일을 그대로 반복하는 것이 아이디어이며, 단 FPVM에서는 모든 실행이 추적 가능하고 챌린지 가능하다.

데이터는 프리이미지 오라클 (preimage oracle) 형태로 FPVM에 제공된다. OP 스펙은 프리이미지 오라클 내 모든 데이터가 L1에서 검증 가능하도록 규칙을 정의한다.

### Hokulea (호쿨레아)

Hokulea는 Kona 도출 파이프라인이 노출하는 trait들을 사용해 EigenDA를 데이터 가용성 (Data Availability, DA) 소스로 통합한다. Hokulea는 도출 파이프라인의 EigenDA 부분에 대한 trait과 구현을 제공하므로, 이러한 로직이 Kona와 함께 ELF로 컴파일될 수 있다.

또한 Hokulea는 EigenDA용으로 프리이미지 오라클을 확장하며, 다음에 답하는 검증 가능한 인터페이스를 제공할 수 있다.
- DA 인증서가 올바른지 여부
- 인증서가 오래되었는지 판단하기 위한 현재 최신성 윈도우 (recency window)는 무엇인지

통신 스펙에 대한 자세한 내용은 [Hokulea](https://github.com/Layr-Labs/hokulea/tree/master/docs)에서 확인할 수 있다. 프리이미지 오라클 확장과 도출 로직 양쪽 모두 다음을 가능하게 한다.

- EigenDA 인증서로부터 롤업 페이로드 (payload)를 결정적으로 도출
- 도출 파이프라인을 멈출 수 있는 DA Cert를 폐기

### Canoe (카누)

우리는 [**Canoe**](https://github.com/Layr-Labs/hokulea/tree/master/canoe#1protocol-overview)라는 Rust 라이브러리를 개발했다. 이는 zk validity proof를 사용해 L1이나 zkVM 내에서 cert 유효성을 효율적으로 검증한다.

### Hokulea와 zkVM 통합

부정 증명을 통한 인터랙티브 챌린지 게임과 달리, zk proof는 정직한 측만이 올바른 도출 규칙에 대한 유효한 zk proof를 생성할 수 있다는 속성을 가진다.
따라서 악의적 측은 챌린지를 제기할 수는 있지만 자신의 입장을 방어할 수 없다.

- Hokulea+Kona 도출은 필요한 환경(RiscV zkVM 또는 FPVM 중 하나)에 맞게 ELF로 컴파일된다.
- Hokulea+Kona 프리이미지 오라클이 준비되며, DA cert의 유효성은 Canoe가 제공한다.
- zkVM은 프리이미지를 받아 검증한 뒤, 도출 로직을 담은 ELF에 데이터를 공급한다.
- zkVM은 실행에 대한 증명을 생성한다.

Hokulea는 현재 [OP-succinct](https://github.com/succinctlabs/op-succinct) 및 [OP-Kailua](https://github.com/risc0/kailua)와 통합 작업을 진행 중이다.
통합 가이드는 zk 통합을 위한 [preloader](https://github.com/Layr-Labs/hokulea/tree/master/example/preloader) 예제를 참고하라.

### Rust Kzg Bn254 라이브러리

또한 모든 EigenDA 블롭이 DA cert의 KZG 커미트먼트에 부합해야 한다는 제약이 있다. 우리는 [4844 spec](https://github.com/ethereum/consensus-specs/blob/86fb82b221474cc89387fa6436806507b3849d88/specs/deneb/polynomial-commitments.md)과 유사한 기능을 제공하는 [rust-kzg-bn254](https://github.com/Layr-Labs/rust-kzg-bn254)라는 `c-kzg`와 비슷한 라이브러리를 개발했다.
