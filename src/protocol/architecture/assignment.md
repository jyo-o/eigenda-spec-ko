## 할당 모듈

할당 모듈은 Ethereum 체인 상태, 특히 밸리데이터 스테이크와 쿼럼 멤버십에 따라 인코딩된 블롭 청크가 밸리데이터에 어떻게 할당되는지를 결정한다. 밸리데이터 상태와 블롭 파라미터가 주어지면, 밸리데이터에서 청크 인덱스로의 결정적 매핑을 생성한다. 이 매핑은 충분한 수의 서명과 정직한 밸리데이터가 있으면 데이터가 사용 가능함을 보장한다.

할당 모듈은 `core/v2/assignment.go`에 구현되어 있다. 블롭이 여러 쿼럼으로 분산 전송될 때, 알고리즘은 보안 보장을 유지하면서 저장소 요구량을 최소화하기 위해 중첩 최적화를 사용한다. 

![image](../../assets/assignment-module.png)

### 단일 쿼럼 내 청크 할당 알고리즘

청크 할당 방식은 인코딩된 청크를 밸리데이터의 스테이크 비율에 맞춰 배정함으로써, 결합 스테이크가 충분한 어떤 밸리데이터 연합도 블롭을 재구성할 수 있도록 한다.

주어진 값:
- 합이 $\sum_{i=1}^n \eta_i = 1$인 스테이크 $\eta_1, \eta_2, \ldots, \eta_n$를 가진 $n$명의 밸리데이터
- 밸리데이터에게 할당할 $c$개의 청크

단일 쿼럼 내에서 밸리데이터 $i$에 할당되는 청크 수는 다음과 같다.
```math
c_i = \lceil \eta_i(c - n) \rceil
```
이 할당은 전체 할당 청크 수가 총 청크 수 $c$ 이하임을 보장한다. 왜냐하면 $\sum_{i=1}^n c_i = \sum_{i=1}^n \lceil \eta_i(c - n) \rceil \le \sum_{i=1}^n [\eta_i(c - n) + 1]  = c$이기 때문이다. 

이는 쿼럼 내 밸리데이터에게 할당된 청크가 **겹치지 않음**을 보장한다. 즉, 쿼럼 안의 각 밸리데이터는 재구성을 위해 **서로 다른 청크**를 기여한다. 결합 스테이크가 충분한 임의의 밸리데이터 부분집합이 블롭을 재구성할 수 있다는 증명은 [보안 파라미터](./security-parameters.md)에 제공한다.

### 여러 쿼럼에 대한 청크 할당

EigenDA는 블롭을 여러 쿼럼에 동시에 분산 전송하는 것을 지원한다. 보안 임계값은 앞 절에서 보인 것처럼 각 쿼럼에 대해 독립적으로 보장된다. 다중 쿼럼 할당 알고리즘은 보안 보장을 유지하면서 중첩 최적화를 통해 저장소 요구량을 최소화한다.

#### 저장소 최적화 전략

할당 알고리즘은 저장소를 최소화하기 위해 두 가지 핵심 전략을 사용한다.

1. **청크 중첩 최대화:** 밸리데이터가 동일한 블롭에 대해 여러 쿼럼에 참여할 경우, 알고리즘은 가능하면 쿼럼 간 동일한 청크 인덱스를 재사용한다.

2. **재구성 상한 적용:** 각 밸리데이터에는 블롭을 독립적으로 재구성하는 데 필요한 수 이하의 청크만 할당된다.

**예시:** 어떤 밸리데이터가 quorum 0에서 5%, quorum 1에서 15%의 스테이크를 가진다고 하자. 최적화가 없다면 이 밸리데이터는 겹치지 않는 두 청크 집합(쿼럼별 하나씩)을 받아 전체 청크의 최대 20%까지 저장할 수 있다. 중첩 최적화를 적용하면 밸리데이터는 `max(chunks_quorum_0, chunks_quorum_1)`개의 고유 청크만 저장하며, 이는 총 청크의 15%다. 재구성 상한까지 적용하면 [부호화율](./security-parameters.md#blob-parameters)이 $\gamma = 1/8$일 때, 이 밸리데이터는 총 청크의 1/8만 저장하면 된다.

#### 알고리즘 구성 요소

다중 쿼럼 할당 알고리즘은 네 가지 핵심 함수로 구성된다.

**1. GetAssignmentsForQuorum:** 위에서 설명한 스테이크 비례 알고리즘을 사용해 하나의 쿼럼에 대한 할당을 독립적으로 계산한다.

**2. AddAssignmentsForQuorum:** 2단계 과정을 통해 기준 쿼럼 할당과의 중첩을 최대화하면서 새 쿼럼의 할당을 생성한다.

- **1단계 (중첩 최대화):** 각 밸리데이터에 대해, 새 쿼럼에서 필요한 수까지 기준 쿼럼 할당의 청크 인덱스를 최대한 재사용한다. 재사용된 인덱스는 "used"로 표시한다.

- **2단계 (공백 채우기):** 기준선에서 재사용된 것보다 더 많은 청크가 필요한 밸리데이터에게 남은 미사용 청크 인덱스를 분배하여, 각 밸리데이터가 새 쿼럼에서 자신의 스테이크 비례 할당량을 받도록 한다.

이 알고리즘은 두 쿼럼에 모두 참여하는 밸리데이터가 청크 합이 아니라 `max(chunks_in_quorum_1, chunks_in_quorum_2)`개의 고유 청크만 저장하게 됨을 보장한다.

**3. MergeAssignmentsAndCap:** 모든 쿼럼에 걸친 할당을 병합하고 재구성 임계값에서 상한을 적용한다.
```math
\text{max\_chunks} = c \cdot \gamma
```
 여기서 $c$는 총 청크 수이고 $\gamma$는 [부호화율](./security-parameters.md#blob-parameters)이다. 이 상한이 존재하는 이유는 밸리데이터가 블롭을 재구성하기에 충분한 고유 청크를 이미 보유하고 나면, 추가 청크가 보안 측면에서 더 이상 이득을 주지 않기 때문이다. 따라서 초과 청크를 잘라내면 보안에 영향을 주지 않으면서 성능을 개선하고 저장소 및 대역폭 요구량을 줄일 수 있다.

**4. GetAssignmentsForBlob:** 전체 다중 쿼럼 할당 과정을 조율한다.
1. `GetAssignmentsForQuorum`을 사용해 quorum 0의 할당을 생성한다.
2. quorum 0을 기준선으로 하여 `AddAssignmentsForQuorum`으로 다른 모든 쿼럼의 할당을 생성한다.
3. `MergeAssignmentsAndCap`으로 쿼럼별 할당을 모두 병합해 각 밸리데이터의 최종 할당을 만든다.

**최적성에 대한 참고:** 이 알고리즘은 두 개의 쿼럼에 대해서는 최적의 저장소 할당을 생성한다. 세 개 이상의 쿼럼에 대해서는 전역 최적이 보장되지는 않는다. quorum 0과 1은 "기본" 쿼럼이며 사용자 정의 쿼럼보다 더 클 것으로 예상되므로(즉 더 많은 밸리데이터를 포함하므로), 이 알고리즘은 대부분 밸리데이터에 대해 거의 최적 수준의 저장소 절감을 달성한다.

### 코드 워크스루
표기 참고: 코드에서는 때때로 `validator` 대신 `operator`라는 용어를 사용하지만, 현재는 `validator`가 더 선호되는 표현이다.

**위치:** `core/v2/assignment.go`

**데이터 구조체:**
```go
type Assignment struct {
    Indices []uint32  // Explicit list of chunk indices (non-contiguous)
}
```

**핵심 함수:**

**1. 쿼럼 단위 할당 계산 — GetAssignmentsForQuorum (`core/v2/assignment.go:40-90`)**

결정적 순서를 사용해 단일 쿼럼의 청크를 할당한다.

```go
func GetAssignmentsForQuorum(
    state *core.OperatorState,
    blobParams *core.BlobVersionParameters,
    quorum core.QuorumID,
) (map[core.OperatorID]*Assignment, []core.OperatorID, error)
```

알고리즘:
1. 결정성을 위해 오퍼레이터를 16진수 ID 기준으로 정렬한다.
2. 유효 청크 수를 계산한다: `effectiveNumChunks = NumChunks - MaxNumOperators`
3. 각 오퍼레이터 $i$에 대해 `chunksForOperator = ceil((effectiveNumChunks × stake_i) / totalStake)`를 계산한다.
4. 오프셋 0부터 시작하는 연속 인덱스를 할당한다.
5. 할당과 정렬된 오퍼레이터 목록을 반환한다.

**2. 쿼럼 할당 추가 — AddAssignmentsForQuorum (`core/v2/assignment.go:99-161`)**

기준선 할당과의 중첩을 최대화한다.

```go
func AddAssignmentsForQuorum(
    assignments map[core.OperatorID]*Assignment,  // Baseline from first quorum
    state *core.OperatorState,
    blobParams *core.BlobVersionParameters,
    quorum core.QuorumID,
) (map[core.OperatorID]*Assignment, error)
```

2단계 알고리즘:
- **1단계 (Lines 115-136):** 각 오퍼레이터에 대해, 이 쿼럼에 배정된 수까지 기준선 인덱스를 재사용한다.
- **2단계 (Lines 145-158):** 더 많은 청크가 필요한 오퍼레이터에게 미사용 인덱스를 분배한다.

**3. 할당 병합 및 상한 적용 — MergeAssignmentsAndCap (`core/v2/assignment.go:167-220`)**

```go
func MergeAssignmentsAndCap(
    assignments []map[core.OperatorID]*Assignment,
    blobParams *core.BlobVersionParameters,
) map[core.OperatorID]Assignment
```

모든 쿼럼 할당을 병합하고 `maxChunks = NumChunks / CodingRate`에서 상한을 적용한다.

**4. 블롭 단위 할당 조회 — GetAssignmentsForBlob (`core/v2/assignment.go:227-266`)**

전체 다중 쿼럼 할당을 조율하는 메인 진입점이다.

```go
func GetAssignmentsForBlob(
    state *core.OperatorState,
    blobParams *core.BlobVersionParameters,
    quorums []core.QuorumID,
) (map[core.OperatorID]Assignment, error) {
    // Sort quorums for determinism
    sort.Slice(quorums, ...)

    // Process first quorum
    assignmentsList[0], _, err = GetAssignmentsForQuorum(state, blobParams, quorums[0])

    // Process remaining quorums with overlap optimization
    for i := 1; i < len(quorums); i++ {
        assignmentsList[i], err = AddAssignmentsForQuorum(
            assignmentsList[0], state, blobParams, quorums[i])
    }

    // Merge and cap
    return MergeAssignmentsAndCap(assignmentsList, blobParams)
}
```

**노드 청크 다운로드에서의 사용 (`node/node_v2.go:40-105`):**

```go
func (n *Node) DetermineChunkLocations(
    batch *corev2.Batch,
    operatorState *core.OperatorState,
) {
    for _, cert := range batch.BlobCertificates {
        // Get assignment for this operator across ALL quorums in the blob
        assgn, err := corev2.GetAssignmentForBlob(
            operatorState,
            blobParams,
            cert.BlobHeader.QuorumNumbers,  // Multiple quorums
            n.Config.ID)

        // Request specific chunk indices from relay
        req.chunkRequests = append(req.chunkRequests, &relay.ChunkRequestByIndex{
            BlobKey: blobKey,
            Indices: assgn.Indices,  // Explicit indices with overlap optimization
        })
    }
}
```

**검증에서의 사용 (`core/v2/validator.go:49-79`):**

```go
func (v *shardValidator) validateBlobParams(
    blob *BlobShard,
    blobParams *core.BlobVersionParameters,
    operatorState *core.OperatorState,
) (*Assignment, error) {
    // Get assignment across all quorums for this blob
    assignment, err := GetAssignmentForBlob(
        operatorState,
        blobParams,
        blob.BlobHeader.QuorumNumbers,  // All quorums
        v.operatorID)

    // Validate chunk count
    if assignment.NumChunks() != uint32(len(blob.Bundle)) {
        return error
    }

    // Validate chunk lengths
    for _, chunk := range blob.Bundle {
        if chunk.Length() != expectedChunkLength {
            return error
        }
    }

    return &assignment, nil
}
```
