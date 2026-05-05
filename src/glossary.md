# 용어집

## 롤업 배처

사용자 트랜잭션 배치를 구성해 정산 체인 (settlement chain)에 제출하는 역할을 담당하는 시퀀서 (sequencer) 롤업 노드 컴포넌트다.

## 롤업 노드

온체인 시퀀서 인박스를 통해 현재 체인 상태를 동기화하는 모든 롤업 노드(예: 밸리데이터 (validator), 검증자)를 가리킨다.

## EigenDA 프록시

롤업의 일부로 동작하며 EigenDA와의 안전하고 신뢰 최소화된 통신에 사용되는 사이드카 서버다.

## EigenDA 클라이언트

EigenDA 블롭을 안전하게 분산 전송하고 읽기 위해 사용하는 [clients](https://github.com/Layr-Labs/eigenda/tree/bb91b829995c28e813fce46412a77f9fa428b0af/api/clients/v2) 모음이다.

## 롤업 페이로드

압축된 트랜잭션 배치 또는 상태 차이(state diff)다.

## DA 인증서 (DA Certificate, DACert)

EigenDA 인증서(줄여서 DACert)는 EigenDA 네트워크에서 블롭을 조회하고 검증하는 데 필요한 모든 정보를 담고 있다.

## EigenDA 블롭 도출

DA 인증서를 나타내는 바이트 배열을 최종 롤업 페이로드로 변환하는 일련의 절차다.

## 프리이미지 오라클 (preimage oracle)

데이터로부터 생성된 어떤 키를 사용해 EigenDA 블롭 도출 중 추가 데이터를 가져오는 인터페이스를 가진 객체다. EigenDA에는 프리이미지 오라클의 여러 구현이 등장한다. 프록시에서는 DACert 유효성 검사를 위해 ETH rpc가 프리이미지 오라클 역할을 하고, EigenDA 블롭에 대해서는 EigenDA network rpc가 프리이미지 오라클 역할을 한다.

## 블롭 필드 원소

EigenDA는 bn254 곡선을 사용하며, bn254 곡선 위의 필드 원소 (field element)는 0 <= x < 21888242871839275222246405745257275088548364400416034343698204186575808495617 범위의 정수다. 
