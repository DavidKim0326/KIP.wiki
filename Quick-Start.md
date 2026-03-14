# Quick Start

## 설치

**1.**
```bash
/plugin marketplace add DavidKim0326/KIP
```

**2.**
```bash
/plugin install kip
```

## 첫 사용

새 Claude Code 세션을 열고 자연스럽게 대화하세요:

```
You: "로그인 버그 고쳐줘. 아 그리고 나중에 문서도 업데이트해야 하는데"
```

KIP가 자동으로 캡처합니다:

```
(로그인 버그 수정 작업 진행...)

🐾 +docs⚑

🐾 [login⊕]fix  [docs⚑]update
```

## 명시적 추가

```
You: "insert kip check rate limits"
You: "킵에 넣어 RLS 확인"
```

## CLAUDE.md 자동 등록

프로젝트에서 처음 KIP가 활성화되면 한 번 물어봅니다:

```
🐾 KIP is active for this conversation. Want me to add KIP to this project's
   CLAUDE.md so it loads automatically every session? (y/n)
```

`y` → 다음 세션부터 자동 활성화. `n` → 현재 대화에서만 작동.
