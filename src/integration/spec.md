# EigenDA V2 통합 스펙

# 개요

[EigenDA V2](https://docs.eigenda.xyz/releases/v2) 릴리스 문서는 중요한 네트워크 성능 향상을 가능하게 하는 아키텍처 변경 사항을 설명한다. 롤업 (rollup) 통합 관점에서 보면, 세 가지 중요한 새 기능이 있다.

1. 블롭 (blob) 배치 (batch)는 더 이상 Ethereum으로 브릿지되지 않는다. 분산 전송 (dispersal)은 이제 배치가 `CERTIFIED` 상태(즉, 오퍼레이터 (operator) 집합에 의해 서명됨)에 도달하면 확정된다. 이 작업은 10–20초가 소요되며, 롤업에 더 낮은 확정 지연시간과 더 높은 처리량 (throughput)을 제공한다. 블롭 검증은 이제 롤업 스택이 수행해야 한다.
2. 중앙화된(disperser가 정산을 수행하는) 결제 모델
3. 블롭을 조회할 새로운 relay API(블롭 분산 전송에만 사용되는 disperser API와 구별됨)

# 다이어그램

스펙 전반에 걸쳐 다음 다이어그램들을 참조한다.

### 상위 수준 다이어그램 (High Level Diagram)

![image.png](../assets/integration/high-level-diagram.png)

### 시퀀스 다이어그램 (Sequence Diagram)

```mermaid
sequenceDiagram
  box Rollup Sequencer
  participant B as Batcher
  participant SP as Proxy
  end
  box EigenDA Network
  participant D as Disperser
  participant R as Relay
  participant DA as DA Nodes
  end
  box Ethereum
  participant BI as Batcher Inbox
  participant BV as EigenDABlobVerifier
  end
  box Rollup Validator
  participant VP as Proxy
  participant V as Validator
  end

  %% Blob Creation and Dispersal Flow
  B->>SP: Send payload
  Note over SP: Encode payload into blob
  Note over SP: Compute commitment locally using SRS points
  Note over SP: Create blob_header including payment_header
  SP->>D: DisperseBlob(blob, blob_header)
  D-->>SP: QUEUED status + blob_header_hash
  
  %% Parallel dispersal to Relay and DA nodes
  par Dispersal to Storage
      R->>D: Pull blob
  and Dispersal to DA nodes
      D->>DA: Send Headers
      DA->>R: Pull Chunks
      DA->>D: Signature
  end

  loop Until CERTIFIED status
          SP->>D: GetBlobStatus
          D-->>SP: status + signed_batch + blob_verification_info
  end
  SP->>BV: getNonSignerStakesAndSignature(signed_batch)
  SP->>BV: verifyBlobV2(batch_header, blob_verification_info, nonSignerStakesAndSignature)
  SP->>BI: Submit cert = (batch_header, blob_verification_info, nonSignerStakesAndSignature)

  %% Validation Flow
  V->>BI: Read cert
  V->>VP: GET /get/{cert} → cert
  activate V
  Note over VP: Extract relay_key + blob_header_hash from cert
  VP->>R: GetBlob(blob_header_hash)
  R-->>VP: Return blob
  VP->>BV: verifyBlobV2
  VP-->>V: Return validated blob
  deactivate V
```

### 초고해상도 다이어그램 (Ultra High Resolution Diagram)

![image.png](../assets/integration/ultra-high-res-diagram.png)
