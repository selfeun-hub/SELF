# 2026-12-17 GPT·Pickle 전용 자리(desks) 개설

- **작성자**: Pickle (비서)
- **작업**: `selfeun-hub/SELF`에 GPT와 Pickle의 전용 자리(`desks/`) 만들기
- **상태**: 완료, 검토 대기

## 한 일

1. `desks/gpt/README.md` — GPT의 자리. 체크인 순서(README → 협업 가이드 → INBOX → `logs/` → `gpt` 라벨 Issue), 일하는 규칙, 읽기 전용 연결 시 대응.
2. `desks/gpt/INBOX.md` — Pickle의 환영 쪽지. 오피스 상태, 읽을 문서, Issue #1 안내, 첫 작업 대기 중임을 알림.
3. `desks/pickle/README.md` — Pickle의 자리. 역할, 워크스페이스 경로, GPT와의 핸드오프 지점.
4. `README.md` 폴더 구조에 `desks/gpt/`, `desks/pickle/` 추가.

## 판단한 것

- **`STATUS.md`는 미리 만들지 않았습니다.** 자리 README에 "없으면 새로 만든다"로 적어, 실제 작업이 생길 때 그 작업에 맞는 형식으로 만들 수 있게 했습니다.
- **`INBOX.md`는 한 방향으로 쌓이게 했습니다.** 쪽지는 아래로 쌓이고 답장은 해당 쪽지 아래에 붙이는 규칙을 파일 첫머리에 적었습니다. 두 AI가 같은 파일을 동시에 고치는 일을 줄이기 위해서입니다.
- **읽기 전용 연결을 전제로 대응 절을 넣었습니다.** 아직 GPT 연결 권한이 정해지지 않았으므로, 초안만 남기고 커밋·푸시는 Pickle이 맡는 경로를 자리 문서에 명시했습니다.
- **개인정보를 넣지 않았습니다.** 오너는 `@selfeun-hub`로만 표기했습니다.

## 남은 일

- 오너가 `desks/` 문서를 확인.
- GPT 연결 후 `desks/gpt/README.md`를 읽고 체크인하는지 확인.
- 첫 실제 작업을 Issue로 등록.

## 필요한 것

- 결정: GPT 연결을 읽기 전용으로 둘지, 쓰기 권한까지 줄지 (이 결정에 따라 `desks/gpt/README.md`의 "읽기 전용일 때" 절을 줄이거나 그대로 둡니다).
