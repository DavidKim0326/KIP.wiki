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

---

## v1.2.0 (2026-03-14)

### Added
- **Session persistence** — `.kip.json`으로 큐 세션 간 유지
  - 세션 시작 시 자동 로드, 변경 시 자동 저장
  - 파손 파일 자동 복구
  - `.gitignore` 추가 권장

## v1.2.1 (2026-03-14)

### Added
- **kip-hook.js** — UserPromptSubmit 훅으로 안정적 영속성 구현
  - 매 프롬프트마다 `.kip.json` 읽어 큐 상태를 컨텍스트에 주입
  - EN/KR 지연 의도 신호 감지 → 캡처 리마인드
  - 프롬프트 기반 한계 해결 (자동 생성 미발동 문제)
- Core Rule #6: 큐 변경 시 반드시 `.kip.json` Write

### Fixed
- README 불일치: Queue Management scope, "What KIP is NOT" 표현 수정
- Project Structure에 kip-hook.js 추가
