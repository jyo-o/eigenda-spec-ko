### Hokulea (호쿨레아)

Hokulea는 OP Stack용 EigenDA 블롭 도출 (blob derivation)의 Rust 구현을 제공한다. Hokulea 클라이언트(및 관련 crate들)는 [EigenDA blob derivation section](#eigenda-blob-derivation)에서 설명한 EigenDA 블롭 도출 로직을 구현한다. 이 클라이언트는 OP 합의 Rust 구현인 [Kona](https://github.com/op-rs/kona)에 라이브러리로 임포트되도록 설계되었다.

OP 롤업 인박스 (inbox)는 스마트 컨트랙트가 아니므로, 보안 통합을 위해서는 EigenDA 블롭 도출이 전적으로 오프체인 (offchain)에서 이루어져야 한다([secure integration](../spec/6-secure-integration.md#secure-integration-framework)의 설계 근거 참고). VM 종류와 게임 타입 선택에 따라 Hokulea는 옵티미스틱 (optimistic) 인터랙티브 부정 증명 (fault proof) 및 ZK fault proof, 그리고 validity ZK proof까지 지원할 수 있다.


![](../../assets/integration/hokulea-preimage-derivation-impl.png)

#### 프리이미지 오라클 아키텍처

Hokulea에서는 인터페이스가 키-값 맵으로 추상화되어, 프리이미지 오라클 (preimage oracle)을 L1 Ethereum 상에서 검증 가능하도록 만든다.

키-값 오라클 인터페이스용 Hokulea preimage host는 EigenDA 프록시와 통신한다(위 다이어그램 참고). 프록시가 실제 프리이미지 데이터를 가져오는 무거운 작업을 모두 처리하며, Hokulea host는 HTTP 상태 코드를 프리이미지 데이터 또는 오류로 변환하는 얇은 레이어 역할을 한다.

#### Hokulea Host와 EigenDA 프록시 간의 통신

프록시는 추상화의 기반 레이어로 HTTP 인터페이스를 사용한다. 프록시는 프리이미지에 대한 정보를 전달하기 위해 HTTP 상태 코드 외에 다음과 같은 앱 레이어 상태 코드를 노출한다.

| 메시지             | HTTP 상태 코드 | 앱 레이어 상태 코드 | 의미           |
| ------------------- | ---------------- | ---------------- | -------------------- |
| **디코딩된 블롭(롤업 페이로드)** | 200 | N/A | 요청 성공 |
| **인증서 유효성** | 418 | 1 | 인증서가 유효하지 않음 |
| **인증서 최신성** | 418 | 2 | 인증서가 너무 오래됨 |
| **인코딩된 페이로드** | 418 | 3 | 블롭 디코딩 오류 |

#### 인코딩된 페이로드 vs. 디코딩된 블롭
<!--TODO to clean this up once we add the new endpoint/query_params-->
EigenDA 프록시에 익숙한 개발자를 위해 설명하면, 기본 GET HTTP 쿼리에서 프록시는 디코딩된 블롭(롤업 페이로드)을 바이트 문자열로 HTTP 200 응답에 담아 반환한다. 그러나 프록시를 다른 Hokulea의 프리이미지 오라클의 일부로 통합하려면, 프리이미지 데이터는 매 32바이트가 BN254 위의 유효한 필드 원소 (field element)인 유효한 블롭 다항식이어야 한다([encoded payload](../spec/3-data-structs.md) 참고).

프록시는 인코딩된 페이로드를 독립적으로 반환할 수 있어야 한다.

상위 레이어(Hokulea host)가 수행해야 할 중복 작업(FFT 단계)을 제거하기 위해, 프록시는 EigenDA 블롭을 인코딩된 페이로드로 변환할 필요가 있다.
