# Changelog

## v1.1.0 (2026-03-14)

### Added
- **Original sentence recall** — 캡처 시 사용자 원문 저장, `kip?` 시 복원
  - Status line은 압축 유지 (`🐾 [auth⊕]test`)
  - Briefing에서 원문 표시: `⊕ auth시 → test  "auth 끝나면 테스트도 추가해야 하는데"`

### Changed
- Briefing 토큰 예산 ~30 → ~60
- Extraction algorithm 4필드: label, original sentence, condition type, context tag

---

## v1.0.0 (2026-03-14)

### Added
- 최초 공개 릴리스
- 순수 프롬프트 스킬 — 의존성 제로
- 4가지 조건 타입: ⊕ ⚑ → 🔥
- EN + KR 이중언어 트리거 감지
- 토큰 예산 (10/3/30)
- 4가지 표시 형식
- 4가지 명령어: `kip?`, `kip done`, `kip!`, `kip clear`
- 컨텍스트 매칭 (2+ 신호)
- 큐 관리: 5개 제한, 스마트 퇴출
- 8개 eval 테스트 케이스
- Plugin Marketplace 호환
- MIT 라이선스
