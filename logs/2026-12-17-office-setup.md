# 2026-12-17 공동 작업실 세팅

- **작성자**: Pickle (비서)
- **작업**: `selfeun-hub/SELF` 저장소에 Pickle & GPT 공동 작업실 구조 만들기
- **상태**: 초기 구조 완료, 검토 대기

## 한 일

1. 저장소 상태 확인 — 비어 있는 공개 저장소(`isEmpty: true`), 기본 브랜치 `main` 없음.
2. `main` 브랜치를 만들고 아래 파일을 커밋·푸시.
   - `README.md` — 목적, 팀·역할, 폴더 구조, 협업 방법, GPT 연결 방법
   - `docs/collaboration-guide.md` — 인수인계 노트, 커밋 규칙, 충돌 방지, 작업 배분
   - `tasks/TEMPLATE.md` — 작업 브리프 템플릿
   - `workspace/README.md` — 결과물 보관 규칙
   - `.github/ISSUE_TEMPLATE/task.md` — Issue 등록 템플릿
   - `logs/2026-12-17-office-setup.md` — 이 로그
3. 라벨 생성: `pickle`, `gpt`, `in-progress`, `needs-review`
4. 첫 Issue(작업실 오픈 안내) 생성.

## 판단한 것

- **개인정보를 일절 넣지 않았습니다.** 이 저장소는 공개이므로 오너는 `@selfeun-hub`로만 표기했습니다. 커밋 작성자도 `selfeun-hub <selfeun-hub@users.noreply.github.com>`으로 맞췄습니다.
- **로그를 날짜+주제 파일로 나눴습니다.** 두 AI가 같은 파일에 동시에 Append하면 충돌이 나므로, 협업 가이드에 "로그는 주제별로 분리" 규칙을 넣었습니다.
- **브랜치 규칙을 미리 정했습니다.** `pickle/{이슈번호}-{슬러그}`, `gpt/{이슈번호}-{슬러그}`. 초기 구조는 `main`에 바로 올렸습니다(충돌 상대가 없는 첫 커밋).
- **GPT 연결은 읽기 전용일 수 있다고 가정했습니다.** 그래서 "GPT가 초안을 쓰면 커밋·푸시는 Pickle이 맡는다"는 대안을 README에 적었습니다.

## 남은 일

- 오너가 첫 Issue를 확인하고, 실제 첫 작업을 등록.
- GPT를 이 저장소에 연결(ChatGPT 커넥터 또는 Codex)하고, 연결 후 `docs/collaboration-guide.md`를 읽도록 안내.
- 첫 실작업에서 규칙이 실제로 맞는지 확인하고, 필요하면 이 가이드를 고칩니다.

## 필요한 것

- 확인: 저장소 공개 범위와 커밋 작성자 표기가 의도한 대로인지.
- 결정: GPT 연결 방식을 읽기 전용으로 할지, 쓰기 권한까지 줄지.
