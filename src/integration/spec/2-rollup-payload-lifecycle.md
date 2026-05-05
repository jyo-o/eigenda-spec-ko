# 롤업 페이로드 라이프사이클

롤업의 페이로드 (payload, 압축된 트랜잭션 배치 또는 상태 전이 diff)는 어떻게 인코딩되어 EigenDA 네트워크에서 사용 가능해지는가?

```mermaid
flowchart TD
    subgraph Rollups[Rollup Domain]
        RS["Rollup Sequencer<br/>[Software System]<br/>Sequences the rollup; submits rollup payloads to EigenDA for data availability"]
        RV["Rollup Validator<br/>[Software System]<br/>Runs a derivation pipeline to validate the rollup"]
        Payload[("Rollup Payload<br/>[Data]<br/>Batches of tx data or state transition diffs")]
    end

    %% Standalone proxy
    Proxy["Proxy<br/>[Software System]<br/>Bridges domains by encoding/decoding payloads/blobs"]

    subgraph EigenDA[Data Availability Domain]
        EN["EigenDA Network<br/>[Software System]<br/>Provides decentralized data availability by storing and serving blobs"]
        Blob[("Blob<br/>[Data]<br/>Rollup payload encoded into bn254 field element array")]
        Cert[("DA Certificate<br/>[Data]<br/>Proof of Data Availability. Used to retrieve and validate blobs.")]
        ETH["Ethereum<br/>[Software System]<br/>Stores EigenDA network properties like operator stakes, etc. Also validates DA Certs."]
    end

    %% Sequencer Flow
    RS -->|"(1) Creates"| Payload
    Payload -->|"(2) Sent to"| Proxy
    Proxy -->|"(3) Encodes into"| Blob
    Blob -->|"(4) Dispersed across"| EN
    EN -->|"(5) Verifies signatures according to stakes stored on"| ETH
    EN -->|"(6) Returns cert"| Proxy
    Proxy -->|"(7) Submits"| Cert
    Cert -->|"(8) Posted to"| ETH
    
    %% Validator Flow
    RV -->|"(9) Reads certificates"| ETH
    RV -->|"(10) Retrieve Compressed Batch from Certificate"| Proxy

    %% Styling
    classDef system fill:#1168bd,stroke:#0b4884,color:white
    classDef container fill:#23a,stroke:#178,color:white
    classDef data fill:#f9f,stroke:#c6c,color:black
    classDef red fill:#916,stroke:#714,color:white
    
    class RS,RV,EN,ETH,S1,Proxy system
    class Rollups,EigenDA container
    class Batch,Blob,Cert,D1 data
```

상위 수준에서 보면, 롤업 시퀀서 (sequencer)는 자신의 `payload`를 자기 네트워크 밸리데이터 (validator)들이 다운로드할 수 있도록 사용 가능하게 해야 한다. EigenDA 네트워크는 KZG 커미트먼트 같은 암호학 개념을 기본 빌딩 블록으로 사용한다. 이 때문에 EigenDA는 `eigenda blob`(이하 단순히 `blob`이라 부른다. 아래 기술적 정의 참고) 단위 데이터로만 동작한다. [EigenDA proxy](https://github.com/Layr-Labs/eigenda/tree/master/api/proxy)는 (페이로드를 다루는) 롤업 도메인과 (블롭을 다루는) EigenDA 도메인을 연결하는 데 사용된다.

예를 들어, op-stack 기반 Ethereum 롤업의 `payload`는 압축된 트랜잭션 배치([frame](https://specs.optimism.io/protocol/derivation.html#frame-format)이라 부름)다. 이 frame은 Ethereum으로 전송되어 단순 트랜잭션으로 사용 가능해지거나, [blob tx](https://eips.ethereum.org/EIPS/eip-4844#blob-transaction)를 통해 [`4844 blob`](https://eips.ethereum.org/EIPS/eip-4844#type-aliases)으로 사용 가능해진다. 데이터 가용성을 위해 Ethereum 대신 EigenDA를 사용하는 방식도 비슷하다. 페이로드는 `eigenda blob`으로 인코딩되어 EigenDA 디스퍼서 (disperser)를 통해 EigenDA 네트워크에 분산 전송 (dispersal)된다. 디스퍼서는 결국 데이터 가용성을 인증하는 EigenDA 오퍼레이터 (operator)들의 서명을 담은 `DACert`를 반환하며, 이는 일반 트랜잭션의 `input` 필드로 Ethereum에 게시된다. 롤업이 Ethereum에서 정산되기 때문에 Ethereum DA가 필요하지만, `blob` 자체보다 훨씬 작은 `DACert`만 사용 가능하게 만들면 된다는 점에 유의하라.

[**데이터 구조체(Data structs)**](./3-data-structs.md)

- `Payload`: EigenDA 클라이언트(롤업, AVS 등)가 사용 가능하게 만들고 싶은 데이터 조각이다. 보통 압축된 트랜잭션 배치이거나 상태 전이 diff다.
- `EncodedPayload`: 페이로드를 bn254 필드 원소 (field element, 각 32바이트) 리스트로 인코딩한 것. 일반적으로 페이로드를 디코딩할 수 있도록 페이로드 길이를 바이트 단위로 담은 prefix 필드 원소를 포함한다.
- `PayloadPolynomial`: encodedPayload를 (필요 시) 다음 2의 거듭제곱으로 0 패딩한 뒤 다항식의 evaluation(`PolyEval`) 또는 coefficient(`PolyCoeff`)로 해석한 것. EigenDA 네트워크는 블롭을 coefficient로 해석하므로, `PolyEval`은 분산 전송 전에 IFFT를 통해 `PolyCoeff`로 변환되어야 한다.
- `(EigenDA) Blob`: 길이가 2의 거듭제곱인 bn254 필드 원소 배열. 네트워크는 이를 다항식의 coefficient로 해석한다. `PolyCoeff`와 동치다.
- `Blob Header`: BlobDispersal 요청을 고유하게 식별하는 데 필요한 정보를 담는다.
- `Blob Certificate`: 서명된 BlobHeader와 relayKeys로 구성되며, DA 노드가 청크 (chunk)를 가져오고 클라이언트가 전체 블롭을 가져올 relay 서비스를 고유하게 식별한다.
- `Batch`: 블롭들의 배치이며, 그 blob cert들이 머클 트리로 집계되어 네트워크 효율성을 높이기 위해 함께 분산 전송된다.
- `DA Certificate` (또는 `DACert`): EigenDA 네트워크에서 블롭을 조회하고 검증하기 위해 필요한 정보와 가용성 증명을 담는다.
- `AltDACommitment`: RLP 직렬화된 `DACert` 앞에 롤업별 헤더 바이트가 붙은 형태. 이 커미트먼트가 롤업의 batcher inbox로 전송된다.

[**컨트랙트(Contracts)**](./4-contracts.md)

- `EigenDACertVerifier`: `DACert` 검증에 사용되는 주요 함수 checkDACert를 가진다.
- `EigenDACertVerifierRouter`: activation block number → `EigenDACertVerifier` 매핑을 가진 라우터로, 시간이 지남에 따라 CertVerification 상수(보안 임계값과 커스텀 쿼럼)를 안전하고 결정적으로 업그레이드할 수 있게 한다.
- `EigenDAThresholdRegistry`: 서명 관련 임계값과 블롭→청크 인코딩 관련 파라미터를 담는다.
- `EigenDARelayRegistry`: 등록된 각 Relay에 대한 Ethereum 주소와 DNS 호스트네임(또는 IP 주소)를 담는다.
- `EigenDADisperserRegistry`: 등록된 각 디스퍼서에 대한 Ethereum 주소 네트워크를 담는다.

[**라이프사이클 단계(Lifecycle phases)**](./5-lifecycle-phases.md)

- 시퀀서:
    - `Encoding` (인코딩): Payload → Blob
    - `BlobHeader Construction` (블롭 헤더 구성): Blob → BlobHeader
    - `Dispersal` (분산 전송): (Blob, BlobHeader) → Certificate
        - Certificate+Blob `Validation` (인증서·블롭 검증)
        - 비정상 경로: EthDA로 `Failover` (페일오버)
    - `Posting` (게시): Certificate → Ethereum tx
- 밸리데이터 (시퀀서의 정확한 역방향):
    - `Reading` (읽기): Ethereum tx → Certificate
    - `Retrieval` (조회): Certificate → Blob
        - Certificate+Blob `Validation` (인증서·블롭 검증)
    - `Decoding` (디코딩): Blob → Payload
