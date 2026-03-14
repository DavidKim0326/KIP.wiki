# Commands

## `kip?` — 전체 브리핑

큐에 있는 모든 항목을 원문과 함께 표시합니다.

```
🐾 ── 3 pending ──────────────────
⊕ auth시   → test   "auth 끝나면 테스트도 추가해야 하는데"
⚑ anytime  → docs   "나중에 문서 업데이트 해야 함"
→ deploy후 → notify  "배포 끝나면 팀에 알려줘"
─────────────────────────────────
```

v1.1부터 원문이 함께 표시됩니다. 압축 라벨만으로는 기억나지 않을 때 유용합니다.

---

## `kip done {x}` — 완료 처리

라벨 `x`에 매칭되는 항목을 큐에서 제거합니다.

```
You: kip done docs
KIP: ✓
```

매칭되는 항목이 없으면 무시합니다.

---

## `kip! {x}` — 즉시 처리

항목 `x`를 🔥 상태로 승격하고 바로 작업을 시작합니다.

```
You: kip! test
```

→ 대화 컨텍스트가 해당 작업으로 전환됩니다. 처리 후 큐에서 제거.

---

## `kip clear` — 전체 삭제

큐를 완전히 비웁니다.

```
You: kip clear
KIP: 🐾 cleared
```

---

## 명시적 추가

| 명령어 | 예시 |
|--------|------|
| `insert kip {task}` | "insert kip check rate limits" |
| `kip insert {task}` | "kip insert update env vars" |
| `add to kip {task}` | "add to kip review PR" |
| `킵에 넣어 {task}` | "킵에 넣어 RLS 확인" |
| `킵 추가 {task}` | "킵 추가 테스트 작성" |

기본 조건 타입: `⚑` (anytime)
