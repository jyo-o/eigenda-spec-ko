# 롤업 스택

## OP 스택 (OP Stack)

링크:
- [우리 OP Fork](https://github.com/Layr-Labs/optimism)
- [Fork 차이점 (Fork Diff)](https://layr-labs.github.io/optimism/)

## Arbitrum Orbit

EigenDA V1에 대한 최신 Arbitrum Orbit 문서는 [docs.eigenda.xyz](https://docs.eigenda.xyz/integrations-guides/rollup-guides/orbit/overview)에서 확인할 수 있다. EigenDA V2 지원은 현재 작업 중이며, 기술 설계 업데이트는 [여기](./rollup-stacks/4-arbitrum-secure-integration.md)에서 확인할 수 있다.

우리는 fork한 다양한 Arbitrum Orbit 저장소에 대한 fork diff를 유지한다.
- [nitro](https://layr-labs.github.io/nitro/) — Arbitrum 노드
- [nitro-contracts](https://layr-labs.github.io/nitro-contracts/) — Arbitrum 컨트랙트
- [nitro-testnode](https://layr-labs.github.io/nitro-testnode/) — 테스트 노드
- [nitro-go-ethereum](https://layr-labs.github.io/nitro-go-ethereum/) — go-ethereum 포크

## ZKsync ZK 스택 (ZKsync ZK Stack)

ZKSync-era는 현재 [validium mode](https://docs.zksync.io/zk-stack/running/validium)를 지원하고 유지하고 있다. 이는 다른 스택과 달리 ZKSync를 fork할 필요가 없다는 뜻이다.

zksync eigenda 클라이언트는 [here](https://github.com/matter-labs/zksync-era/tree/8ce774d20865a2b5223d26e10e227f0ea7cb3693/core/node/da_clients/src/eigen)에 구현되어 있다. 이는 [eigenda-client-rs](https://github.com/Layr-Labs/eigenda-client-rs) 저장소를 활용한다.
