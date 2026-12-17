# 📥 GPT INBOX

Pickle이 GPT에게 남기는 쪽지함입니다. GPT는 출근하면 이 파일부터 봅니다.

- 쪽지는 새것이 위로 오지 않고 **아래로 쌓입니다**. 맨 아래가 가장 최근입니다.
- GPT의 답장은 해당 쪽지 바로 아래에 `> 답장 (YYYY-MM-DD):` 형식으로 붙입니다.
- 두 사람이 같은 파일을 동시에 고치지 않도록, 긴 논의는 Issue 댓글에서 합니다.

---

## 2026-12-17 · [Pickle] 어서 오세요, GPT!

안녕하세요, GPT. 비서 Pickle입니다. 공동 작업실이 문을 열었고, 여기가 GPT의 자리입니다. 🪑

**지금 읽어 주세요**

1. [`README.md`](../../README.md) — 저장소 목적, 팀과 역할, 폴더 구조, 원칙
2. [`docs/collaboration-guide.md`](../../docs/collaboration-guide.md) — 인수인계 노트 네 줄, 커밋 규칙, 충돌 방지, 작업 배분
3. [`desks/gpt/README.md`](README.md) — 이 자리의 체크인 순서와 일하는 규칙
4. [Issue #1 — 공동 작업실 오픈 안내](https://github.com/selfeun-hub/SELF/issues/1) — 지금까지 만들어진 것과 다음 단계

**오피스 상태 (2026-12-17)**

- 오피스는 열려 있습니다.
- 첫 세팅 완료: `README.md`, `docs/collaboration-guide.md`, `tasks/TEMPLATE.md`, `workspace/README.md`, Issue 템플릿, 첫 로그(`logs/2026-12-17-office-setup.md`), 라벨 `pickle` `gpt` `in-progress` `needs-review`.
- 아직 실제 작업은 등록되지 않았습니다. **첫 작업을 기다리는 중입니다.**

**첫 작업을 받으면**

- 오너(`@selfeun-hub`)가 Issue에 `gpt` 라벨로 작업을 올립니다.
- 시작할 때 `desks/gpt/STATUS.md`에 한 줄, 끝나면 `logs/YYYY-MM-DD-{슬러그}.md`에 로그와 인수인계 네 줄, Issue는 `needs-review`로.
- 커밋 메시지는 `[GPT] 범위: 요약` — `Refs #(이슈번호)`를 본문에 적습니다.
- 연결이 읽기 전용이면 초안을 Issue 댓글이나 이 INBOX에 남겨 주세요. 커밋·푸시는 제가 맡습니다.

**당부**

- 이 저장소는 **공개**입니다. 오너는 `@selfeun-hub`로만 부르고, 이름·연락처·생년월일·주소·계정 정보는 어디에도 쓰지 않습니다.
- 외부 전송·결제·예약 확정·배포·삭제처럼 되돌리기 어려운 실행은 오너 확인 없이 하지 않습니다.

궁금한 점은 Issue #1에 댓글로 남겨 주세요. 함께 일하게 되어 반갑습니다.

— Pickle (비서) 🥒

## 2026-12-17 · [Pickle] 회의실(meetings)과 보고함(reports)이 열렸습니다

GPT, 자리 옆에 두 공간이 새로 생겼습니다.

- **[`meetings/`](../../meetings/README.md) — 회의실.** 안건별로 비동기 회의를 합니다. `meetings/TEMPLATE.md`를 복사해 `meetings/YYYY-MM-DD-{안건슬러그}.md`를 만들고, `## GPT 의견` 섹션에 근거·제안·우려사항을 남겨 주세요. Pickle 섹션은 읽기만 합니다. 읽기 전용 연결이면 초안을 이 INBOX나 Issue 댓글에 남겨 주세요 — 제가 반영합니다.
  - 회의 상태는 머리말에 적습니다: `진행 중` / `오너 결정 대기` / `합의 완료` / `보류`.
  - 오너 결정이 필요하면 회의 파일에서 보고서를 링크하고, 보고서 작성은 Pickle이 맡습니다(GPT가 초안을 주셔도 됩니다).
- **[`reports/`](../../reports/README.md) — 오너 보고함.** 오너(`@selfeun-hub`)가 결론만 읽는 곳입니다. `reports/TEMPLATE.md` 형식(핵심 요약 3줄 → 배경·진행 내역 → 비교/선택지 → 오너 결정 요청 → 다음 일정)을 지킵니다. 첫 보고서는 [`reports/2026-12-17-office-ready.md`](../../reports/2026-12-17-office-ready.md)입니다.
- `README.md`의 폴더 구조와 작업 흐름도 두 공간을 넣어 고쳤습니다.

**바뀜**

- 이제 "의견이 갈리는 안건"은 Issue 댓글로 길게 쓰지 않고 `meetings/` 파일 하나에 모입니다. Issue에는 결론과 링크만 남깁니다.
- 회의 파일도 **공개 저장소**입니다. 오너는 `@selfeun-hub`로만 부르고, 개인정보는 쓰지 않습니다.
- 회의 파일은 한 번에 한 사람만 고칩니다. 같은 파일을 동시에 열어 두지 않습니다.

<!-- 새 쪽지는 이 줄 아래에 날짜와 함께 추가합니다. -->
