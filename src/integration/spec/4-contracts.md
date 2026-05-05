## 롤업 관리 컨트랙트

이 페이지는 롤업이 관리하지만 EigenDA 통합 보안에 필요한 컨트랙트들을 설명한다. EigenDA가 관리하는 코어 컨트랙트는 [core contracts](../../protocol/contracts.md) 페이지를 참고하라.

![rollup-contracts](../../assets/integration/contracts-rollup.png)

### EigenDACertVerifier (EigenDA 인증서 검증자)

이 컨트랙트의 주요 용도는 `DACerts`를 검증하는 데 사용되는 checkDACert 함수를 노출하는 것이다. 이 함수의 로직은 [Cert Validation](./6-secure-integration.md#cert-validation) 섹션에 설명되어 있다.

또한 이 컨트랙트는 `certVersion` 메서드를 노출하는데, payload disperser 클라이언트가 해당 컨트랙트로 검증 가능한 인증서 버전을 빌드하기 위해 호출한다.

CertVerifier 배포 절차는 [github](https://github.com/Layr-Labs/eigenda/blob/26709ca468f176eb23c09f52a3122e5e18681c7d/contracts/script/deploy/certverifier/README.md)에서 확인할 수 있다.

### EigenDACertVerifierRouter (EigenDA 인증서 검증자 라우터)

이 컨트랙트는 주로 EigenDACertVerifier 컨트랙트의 안전한 업그레이드를 지원하는 동시에, 버전 간 호환성을 유지하는 형식으로 커스텀 쿼럼 (quorum) 및 임계값 구성을 가능하게 한다. 이는 다음과 같은 상태 매핑을 유지함으로써 이루어진다.
```solidity
    /// @notice A mapping from an activation block number (ABN) to a cert verifier address.
    mapping(uint32 => address) public certVerifiers;

    /// @notice The list of Activation Block Numbers (ABNs) for the cert verifiers.
    /// @dev The list is guaranteed to be in ascending order
    ///      and corresponds to the keys of the certVerifiers mapping.
    uint32[] public certVerifierABNs;
```

여기서 각 키는 `activation_block_number` (ABN)을 가리킨다. `checkDACert`를 호출할 때 reference block number가 `DACert` 바이트에서 디코딩되어, 해당 RBN에서 활성화된 고유한 CertVerifier를 찾는 데 사용된다(`certVerifierABNs`에 대한 역방향 선형 탐색 수행). 찾은 후에는 해당 ABN의 `EigenDACertVerifier`를 사용해 `checkDACert`를 호출하고 DA 인증서를 검증한다.

`EigenDACertVerifierRouter`는 인증서의 Reference Block Number (RBN)를 검증에 사용해야 할 특정 `EigenDACertVerifier`에 대한 커미트먼트로 활용할 수 있게 한다. 이 메커니즘은 과거 DA Cert와의 하위 호환성을 보장하여, 옵티미스틱 롤업이 검증자 업그레이드 전후로도 과거 DA 증명을 정확하게 계속 검증할 수 있게 한다.

`EigenDACertVerifierRouter` 배포 절차는 [github](https://github.com/Layr-Labs/eigenda/blob/26709ca468f176eb23c09f52a3122e5e18681c7d/contracts/script/deploy/router/README.md)에서 확인할 수 있다.
