# 상각형 KZG 프로버 백엔드

인코딩 및 커미트먼트 작업은 수초 내에 수행 가능해야 하며, 계산의 지배적 복잡도는 다항식 차수에 대해 거의 선형적이어야 한다. 이는 고속 푸리에 변환(FFT)에 기반한 알고리즘으로 달성된다.


이 문서는 KZG-FFT 인코더 백엔드가 `Encode(data [][]byte, params EncodingParams) (BlobCommitments, []*Chunk, error)` 인터페이스를 어떻게 구현하는지 설명한다. 이 인터페이스는 1) 블롭을 길이가 각각 `params.ChunkLength`인 `params.NumChunks`개의 `Chunks` 목록으로 변환하고 2) 연관된 다항식 커미트먼트와 증명을 생성한다.

또한 KZG-FFT 인코더 백엔드로 인해 생기는 Encoding 인터페이스의 추가 제약도 함께 설명한다.

## 다항식 계수와 커미트먼트 도출

[Encoding Module Specification](../spec/protocol-modules/storage/encoding.md)에서 설명한 것처럼, 블롭 데이터가 주어지면 데이터를 심볼 문자열로 단순히 나눈 뒤, 이 심볼 목록을 튜플 $(c_i)_{i=0}^{m-1}$로 해석해 다항식 $p(X) = \sum_{i=0}^{m-1} c_iX^i$로 변환한다.

KZG-FFT 인코더의 경우 이 다항식은 BN254 타원 곡선과 연관된 필드 위에 존재하며, 그 차수는 [TODO: fill in order]다.

이러한 다항식 표현이 주어지면, KZG 커미트먼트는 [KZG polynomial commitments](https://dankradfeist.de/ethereum/2020/06/16/kate-polynomial-commitments.html)에서와 같이 계산할 수 있다.


## FFT를 이용한 다항식 평가

이산 푸리에 변환(DFT)으로 다항식을 평가하려면, Chunks를 구성할 다항식 평가 인덱스가 어떤 순환군의 원소여야 한다. 이를 $S$라 하자. 순환군은 어떤 생성기 $v$의 모든 정수 거듭제곱으로 생성되는 군, 즉 $\{v^k | k \in \mathbb{Z} \}$이다. (이 때문에 차수 $|S|=m$인 순환군 $S$의 원소를 때로는 $|m|$번째 단위근이라 부르기도 한다.) 우리의 다항식은 BN254 필드 위에 있으므로, 군 $S$ 역시 그 필드의 부분군이어야 한다(즉 모든 원소가 해당 필드 안에 있어야 한다).

차수 $m$의 순환군 $S$가 주어졌을 때, 차수 $n$의 다항식 $p(X)$를 $S$의 인덱스에서 DFT를 통해 평가할 수 있다.

$$
p_k = \sum_{i=1}^{n}c_i (v^k)^i
$$

여기서 $p_k$는 $v^k \in S$에서의 다항식 평가값을 준다. 다항식 계수 벡터를 $c$, 다항식 평가값 벡터를 $p$라 하면, 약식으로 $p = DFT[c]$라고 쓸 수 있다. 역관계도 성립하므로 $c = DFT^{-1}[p]$이다.

DFT를 프로그래밍으로 평가하려면 $m = n$이 되기를 원한다. $m > n$인 경우에는 $c$를 0으로 채워 길이 $m$이 되게 함으로써 이를 달성할 수 있다.

FFT를 사용하면 군 $S$의 크기에 추가 요구사항이 생길 수 있다. 우리의 구현에서는 $S$의 크기가 2의 거듭제곱이어야 한다. 이를 위해 BN254와 연관된 소수 필드가 $2^{28}$ 차수의 부분군을 포함한다는 사실을 활용할 수 있으며, 이 부분군은 다시 $2^{28}$보다 작은 모든 2의 거듭제곱 차수 부분군을 포함한다.


인코딩 인터페이스는 길이 `ChunkLength`인 `NumChunks`개의 Chunks 구성을 요구하므로, 우리 응용에서는 $S$의 크기가 `NumChunks*ChunkLength`여야 하며, 이 값은 2의 거듭제곱이어야 한다.

## FFT를 이용한 상각형 다중 공개 증명 생성

다중 공개 증명의 구성 역시 DFT를 사용해 수행할 수 있다([“Fast Amortized Kate Proofs”](https://eprint.iacr.org/2023/033.pdf) 참조). 이 과정의 전체 세부사항은 해당 문서에 맡기고, 여기서는 1) 상각형 다중 증명 생성 방식이 사용하는 인덱스 할당과 2) 이것이 전체 인코더 인터페이스에 만드는 제약만 설명한다.

다항식 평가 인덱스에 대응하는 군 $S$와, $S$의 부분군인 순환군 $C$가 주어졌을 때, $S$에서 $C$의 코셋은 다음과 같다.

$$
s+C = \{g+c : c \in C\} \text{ for } s \in S.
$$

각 코셋 $s+C$의 크기는 $|C|$이고, 서로 유일하며 겹치지 않는 코셋은 총 $|S|/|C|$개 존재한다.

다항식 $p(X)$와 군 $S$, $C$가 주어지면, Amortized Kate Proofs 방식은 $|S|/|C|$개의 서로 다른 KZG multi-reveal proof를 생성하며, 각 증명은 $s \in S$에 대한 단일 코셋 $sC$ 안에 포함된 인덱스들에서의 $p(X)$ 평가와 연관된다. Amortized Kate Proofs 방식은 내부적으로 FFT를 사용하므로, $C$ 자체도 차수가 2의 거듭제곱이어야 한다.

KZG-FFT 인코더의 목적에서는, 이는 $S$의 크기를 `NumChunks*ChunkLength`, $C$의 크기를 `ChunkLength`로 선택해야 함을 의미하며, 두 값 모두 2의 거듭제곱이어야 한다.


## 예시

단순한 예시로, `AssignmentCoordinator`가 특정 블롭의 보안 요구사항을 만족하기 위해 다음 파라미터를 제공한다고 하자.
- `ChunkLength` = 3
- `NumChunks` = 4

이 파라미터를 받으면 `Encoder.ParamsFromMins`는 `ChunkLength`를 그보다 큰 가장 가까운 2의 거듭제곱으로 올려 `ChunkLength` = 4로 만들고, `NumChunks`는 그대로 둔다. 아래 그림은 이 시나리오에서 인덱스가 청크 전반에 어떻게 할당되는지를 보여준다.

![Worked example of chunk indices for ChunkLength=4, NumChunks=4](../../assets/encoding-groups.png)
