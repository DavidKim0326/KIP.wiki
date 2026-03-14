# Condition Types

KIP는 4가지 조건 타입으로 작업을 분류합니다.

## ⊕ Co-task (같이 하기)

현재 작업과 함께 처리할 수 있는 항목.

**트리거 신호:** "while we're at it", "also", "같이", "이것도"

```
You: "auth 작업하는 김에 테스트도 같이 추가하자"
KIP: 🐾 +test⊕
```

→ auth 관련 작업 중에 status line에 표시됨.

---

## ⚑ Anytime (언제든)

우선순위 낮음. 급하지 않지만 잊으면 안 되는 것.

**트리거 신호:** "later", "eventually", "나중에", "언제든"

```
You: "나중에 문서 업데이트 해야 하는데"
KIP: 🐾 +docs⚑
```

→ 항상 status line에 표시되지만 절대 승격(🔥)되지 않음.

---

## → Sequential (순차)

현재 작업이 끝난 후 처리할 항목.

**트리거 신호:** "after this", "when done", "끝나면", "다음에"

```
You: "이거 끝나면 배포 환경변수 확인해야 해"
KIP: 🐾 +env→
```

→ 현재 작업 완료 시점에 제안됨.

---

## 🔥 Context Match (지금!)

캡처 시 할당되지 않음 — 현재 작업이 큐 항목과 겹칠 때 자동으로 승격됩니다.

**승격 조건 (2개 이상 동시 충족):**
- 편집 중인 파일이 큐 항목의 컨텍스트와 관련
- 대화 주제가 큐 라벨과 일치
- 사용자 메시지에 큐 항목 키워드 포함

```
Queue: [auth⊕]test
You: "auth middleware를 추가하자..."

🔥 kip·auth [now!] test — handle together?
```

→ 사용자가 yes → 작업 시작 + 큐에서 제거
→ 사용자가 no/무시 → 원래 조건 타입으로 복귀

---

## 표시 순서

Status line에서의 정렬: `⊕` → `→` → `⚑`

가장 관련성 높은 항목이 먼저 표시됩니다.
