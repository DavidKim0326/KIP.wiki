# Display Formats

KIP는 4가지 표시 형식을 사용합니다.

## 1. Normal Status Line

모든 응답의 **마지막 줄**에 표시 (큐가 비어있으면 표시 안 함).

```
🐾 [auth⊕]test  [docs⚑]update  [deploy→]notify
```

- 최대 5개 표시, 초과 시 `+N`
- 정렬: ⊕ → → → ⚑
- 토큰 예산: ~10

---

## 2. Capture Confirmation

캡처 시 응답 흐름 안에 자연스럽게 삽입. **3토큰 이하.**

```
🐾 +auth→
🐾 +docs⚑
🐾 +test⊕
```

별도 블록이 아니라 응답 텍스트 사이에 자연스럽게 들어갑니다.

---

## 3. Context Match (🔥)

현재 작업이 큐 항목과 겹칠 때 마지막 줄에 표시.

```
🔥 kip·auth [now!] test — handle together?
```

2개 이상의 신호가 겹쳐야 발동 (오탐 방지).

---

## 4. Full Briefing (`kip?`) — v1.1 업데이트

사용자가 `kip?`를 입력했을 때만 표시. **v1.1부터 원문이 함께 표시됩니다.**

### Before (v1.0)
```
🐾 ── 3 pending ──────────────────
⊕ auth시   → test
⚑ anytime  → docs
→ deploy후 → notify
─────────────────────────────────
```

### After (v1.1)
```
🐾 ── 3 pending ──────────────────
⊕ auth시   → test   "auth 끝나면 테스트도 추가해야 하는데"
⚑ anytime  → docs   "나중에 문서 업데이트 해야 함"
→ deploy후 → notify  "배포 끝나면 팀에 알려줘"
─────────────────────────────────
```

압축 라벨은 status line에서의 가볍고 빠른 확인용이고, 원문은 "내가 뭐라고 했더라?" 할 때 맥락을 되살려줍니다.

- 토큰 예산: ~60
- 조건 타입별 그룹핑
- 원문은 따옴표 안에 표시
