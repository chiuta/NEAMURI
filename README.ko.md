# NEAMURI — 친족 관계 엔진: 가계도의 경로에서 올바른 친족 호칭을 여러 언어로 알려 주며, GEDCOM 파서 위에서 동작해요.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · **한국어** · [中文](README.zh.md)

버전: 0.1.0-alpha.1 · 최종 업데이트: 2026-11-22

🌐 https://neamuri.chiuta.ro

## 상태

초기 골격(pre-alpha) 단계예요. 워크스페이스는 빌드되고 CI에서 테스트가 통과해요. 계획된 모든 기능은 `docs/issues/`에 있는 열린 작업이에요.

## 계획된 범위

- 정규형을 갖춘 경로 문법(배다른 형제자매, 의붓 친척, 입양, 재혼)과 모든 촌수·세대 차이의 사촌을 위한 친족 호칭.
- 루마니아어, 영어, 프랑스어, 이탈리아어, 스페인어, 포르투갈어, 독일어, 헝가리어용 용어 표로, 검증기와 함께 데이터 파일(`data/<lang>.toml`)로 저장해요.
- 나이나 어느 쪽 집안인지가 중요한 언어(헝가리어 báty/öcs, 중국어의 친가/외가)를 위한 설계 메모.
- `ged_io`와의 연동: GEDCOM 파일의 두 개인 ID 사이의 관계 계산.
- CLI(`neamuri relate FILE.ged ID1 ID2 --lang ro`)와 Arbore 앱용 WebAssembly 데모 페이지.

이 중 아직 구현된 것은 없어요. 각 항목은 `docs/issues/`에 있는 열린 작업이에요.

## 빌드 및 테스트

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## 기여하기

`CONTRIBUTING.md`를 읽고, `docs/issues/`에서 `good first issue` 라벨이 붙은 작업을 골라 pull request를 열어 주세요. 너무 작은 기여는 없어요. 표의 한 줄, 테스트 하나, 번역 하나도 소중한 기여예요.

## 독립 구현

공개된 사양서와 교재를 바탕으로 작성했어요. 제3자의 소스 코드는 전혀 복사하지 않았어요(`CLEANROOM.md` 참고).

<!-- fff:quality:start -->
## 품질과 보안

**Lighthouse** (2026-12-18; v12.8.2; 모바일 에뮬레이션, 압축 없는 로컬 서버): 성능 97 · 접근성 100 · 권장사항 100 · SEO 92.

점수는 압축 없는 로컬 서버에서 측정했어요. 다른 호스트에서는 결과가 다를 수 있어요.

**실시간 품질 페이지:** 페이지 주소에 `?calitate`를 추가하면 (또는 주소 뒤에 `#calitate`를 붙이면) 원형 점수 표시, 사용 중인 브라우저에서 측정한 성능 검사, 보안 검사 (HTTPS, Content-Security-Policy, 쿠키, 서드파티 호스트 등)를 볼 수 있어요.

- **Content-Security-Policy:** 페이지가 스크립트에 대해 엄격한 정책을 선언하고 있고, `unsafe-inline`도 `unsafe-eval`도 허용하지 않아요.
- **선언된 외부 연결 없음:** 페이지가 외부 호스트로의 연결을 선언하지 않아요 (egress: none).
- **취약점 신고:** `SECURITY.md`를 참고해 주세요.
- **의존성 업데이트:** Dependabot이 활성화되어 있어요 (`.github/dependabot.yml`).

최신 검사 (포맷팅, 린팅, 테스트, 의존성 감사)의 자세한 내용은 메인 README에 있어요.
<!-- fff:quality:end -->

## 라이선스

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## 후원

Trade-free: 추적도 광고도 없어요. 도움이 되었다면 작가를 후원해 주세요: https://buymeacoffee.com/echo.of.the.strings
