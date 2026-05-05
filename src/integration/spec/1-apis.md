# API

EigenDA 상위 수준 다이어그램을 이해하는 데 관련된 API들을 아래에 요약한다.

![](../../assets/integration/high-level-diagram.png)

### 프록시(Proxy)

전체 내용은 우리의 gorilla/mux [routes](https://github.com/Layr-Labs/eigenda/blob/master/api/proxy/server/routing.go)를 참고하라. 핵심은 프록시가 [op da-server spec](https://specs.optimism.io/experimental/alt-da.html#da-server)에 기반한 REST 엔드포인트를 롤업 배처 (batcher)에 제공한다는 점이다.

```
# OP
POST /put body: <preimage_bytes> → <hex_encoded_commitment>
GET /get/{hex_encoded_commitment} → <preimage_bytes>
# NITRO
Same as OP but add a `?commitment_mode=standard` query param 
to both POST and GET methods.
```

### 디스퍼서(Disperser)

디스퍼서 (disperser)는 [grpc v2 service](https://github.com/Layr-Labs/eigenda/blob/ce89dab18d2f8f55004002e17dd3a18529277845/api/proto/disperser/v2/disperser_v2.proto#L10) 엔드포인트를 제공한다.

```bash
$ EIGENDA_DISPERSER_PREPROD=disperser-preprod-holesky.eigenda.xyz:443
$ grpcurl $EIGENDA_DISPERSER_PREPROD list disperser.v2.Disperser
disperser.v2.Disperser.DisperseBlob
disperser.v2.Disperser.GetBlobStatus
disperser.v2.Disperser.GetPaymentState
```

### Relay (릴레이)

Relay 역시 [grpc service](https://github.com/Layr-Labs/eigenda/blob/ce89dab18d2f8f55004002e17dd3a18529277845/api/proto/relay/relay.proto#L10) 엔드포인트를 제공한다.

```bash
$ EIGENDA_RELAY_PREPROD=relay-1-preprod-holesky.eigenda.xyz:443
$ grpcurl $EIGENDA_RELAY_PREPROD list relay.Relay
relay.Relay.GetBlob
relay.Relay.GetChunks
```

### 컨트랙트

#### 불변 Cert Verifier
롤업 통합에서 가장 중요한 컨트랙트는 `EigenDACertVerifier`로, DACert를 검증하는 [function](https://github.com/Layr-Labs/eigenda/blob/3e670ff3dbd3a0a3f63b51e40544f528ac923b78/contracts/src/periphery/cert/EigenDACertVerifier.sol#L46-L56)을 제공한다.

```solidity
    /// @notice Check a DA cert's validity
    /// @param abiEncodedCert The ABI encoded certificate. Any cert verifier should decode this ABI encoding based on the certificate version.
    /// @return status An enum value. Success is always mapped to 1, and other values are errors specific to each CertVerifier.
    function checkDACert(bytes calldata abiEncodedCert) external view returns (uint8 status);

    /// @notice Returns the EigenDA certificate version. Used off-chain to identify how to encode a certificate for this CertVerifier.
    /// @return The EigenDA certificate version.
    function certVersion() external view returns (uint8);
```

#### 업그레이드 가능한 Router
`EigenDACertVerifierRouter`는 `activation_block_number -> EigenDACertVerifier`라는 내부 매핑을 유지하는 중간 컨트랙트 역할을 한다. 이 컨트랙트는 새로운 `EigenDACertVerifier`로의 매끄러운 업그레이드를 가능하게 하며, 롤업이 안전하게 커스텀 쿼럼 (quorum)을 도입하거나 보안 임계값을 변경할 수 있는 방법을 제공한다.
```solidity
    /// @notice Returns the address for the active cert verifier at a given reference block number.
    ///         The reference block number must not be in the future.
    function getCertVerifierAt(uint32 referenceBlockNumber) external view returns (address);

    /// @notice Check a DA cert's validity
    /// @param abiEncodedCert The ABI encoded certificate. Any cert verifier should decode this ABI encoding based on the certificate version.
    /// @return status An enum value. Success is always mapped to 1, and other values are errors specific to each CertVerifier.
    function checkDACert(bytes calldata abiEncodedCert) external view returns (uint8 status);

```
