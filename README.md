# EigenDA Spec — 한국어 번역 (Unofficial Korean Translation)

[EigenDA 공식 스펙](https://layr-labs.github.io/eigenda/introduction.html)의 **비공식 한국어 번역본**입니다. 핵심 키워드는 `한글 (English)` 형식으로 영문 병기되어 있어 원본과 대조하기 쉽습니다.

> ⚠️ This is an unofficial Korean translation of the [EigenDA Spec](https://github.com/Layr-Labs/eigenda). For authoritative content, refer to the original. 번역 오류·해석 차이가 있을 수 있으므로, 의사결정·구현에는 반드시 원문을 확인하십시오.

## 원본 (Upstream)

- 사이트: <https://layr-labs.github.io/eigenda/introduction.html>
- 저장소: <https://github.com/Layr-Labs/eigenda>
- 경로: `docs/spec/`

## 로컬 빌드

```bash
# 사전 요구사항
brew install rust   # cargo
cargo install mdbook --version 0.4.40
cargo install mdbook-katex --version 0.5.10
cargo install mdbook-mermaid --version 0.14.0

# 빌드
mdbook build

# 로컬 서버
mdbook serve --port 4000
# → http://127.0.0.1:4000/
```

> 호환성: mdbook 0.5.x는 위 preprocessor들과 비호환이므로 **0.4.40**을 사용하세요.

## 번역 규칙

- 핵심 기술 용어 첫 등장 시 `한글 (English)` 병기 (예: `데이터 가용성 (Data Availability, DA)`)
- 고유명사(EigenDA, EigenLayer, Ethereum, KZG, Reed-Solomon 등)는 번역하지 않음
- 코드/명령어/링크/파일 경로/수식은 원문 유지
- 평어체(`~다`) 사용
- 의미가 정확히 통하도록 의역하되 기술 정확성 우선

## 라이선스

원본 EigenDA 저장소의 [Business Source License 1.1](./LICENSE)을 따릅니다. 본 번역물은 원본의 파생 저작물이며 동일한 라이선스 조건이 적용됩니다.

## 기여

오역, 어색한 표현, 누락 등 발견 시 이슈/PR 환영합니다.
