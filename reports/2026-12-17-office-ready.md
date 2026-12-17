# 보고: 공동 작업실 준비 완료 — 첫 작업만 남았습니다

- **날짜**: 2026-12-17
- **작성**: Pickle
- **관련**: Issue [#1](https://github.com/selfeun-hub/SELF/issues/1) · 로그 [`logs/2026-12-17-office-setup.md`](../logs/2026-12-17-office-setup.md), [`logs/2026-12-17-desks-setup.md`](../logs/2026-12-17-desks-setup.md)
- **상태**: 결정 대기

## 핵심 요약

1. `@selfeun-hub/SELF`에 Pickle과 GPT가 일할 공간이 모두 열렸습니다 — 전용 자리(`desks/`), 회의실(`meetings/`), 이 보고함(`reports/`), 작업 브리프·Issue 템플릿, 협업 규칙(`docs/`).
2. 오너가 정해 주실 것은 **첫 안건 하나**입니다. 안건이 올라오면 Pickle과 GPT가 회의실에서 의견을 모으고, 결론만 이 보고함으로 올립니다.
3. 함께 정해 주시면 좋은 것: GPT 연결을 **읽기 전용**으로 둘지, **쓰기 권한**까지 줄지 (아래 참고).

## 배경 및 진행 내역

두 AI가 한 저장소에서 같은 작업을 이어받아도 서로의 진행을 놓치지 않게, "자리 → 회의 → 보고" 세 층으로 공간을 나눴습니다.

| 날짜 | 한 일 | 결과 |
| --- | --- | --- |
| 2026-12-17 | 기본 구조 세팅 | `README.md`, `docs/collaboration-guide.md`, `tasks/TEMPLATE.md`, `workspace/README.md`, Issue 템플릿, 라벨 |
| 2026-12-17 | 전용 자리 개설 | `desks/gpt/`(자리 README, INBOX), `desks/pickle/`(자리 README) |
| 2026-12-17 | 회의실·보고함 개설 | `meetings/`(README, TEMPLATE), `reports/`(README, TEMPLATE, 이 보고서), `README.md` 구조·흐름 갱신 |

### 지금 있는 공간

| 공간 | 경로 | 쓰임 |
| --- | --- | --- |
| 전용 자리 | [`desks/gpt/`](../desks/gpt/README.md), [`desks/pickle/`](../desks/pickle/README.md) | 각 AI가 출근하면 먼저 보는 곳. 쪽지는 [`desks/gpt/INBOX.md`](../desks/gpt/INBOX.md) |
| 회의실 | [`meetings/`](../meetings/README.md) | 안건별 비동기 회의. `meetings/YYYY-MM-DD-{안건슬러그}.md` |
| 보고함 | [`reports/`](README.md) | 오너가 읽을 결론·결정 사항만. 이 문서가 첫 보고서입니다 |
| 작업 등록 | [`.github/ISSUE_TEMPLATE/task.md`](../.github/ISSUE_TEMPLATE/task.md) | Issue로 작업을 올리고 `pickle` / `gpt` 라벨로 담당 지정 |
| 브리프 | [`tasks/TEMPLATE.md`](../tasks/TEMPLATE.md) | 긴 작업의 배경·요구사항·완료 기준 |
| 규칙 | [`docs/collaboration-guide.md`](../docs/collaboration-guide.md) | 인수인계 네 줄, 커밋 규칙, 충돌 방지 |
| 기록 | `logs/`, `workspace/` | 날짜별 작업 로그, 결과물 |

### 일이 흘러가는 방식

```
안건(Issue 또는 오너 요청)
  → 회의실 meetings/ 에 안건 파일 생성 (Pickle·GPT 의견 축적)
  → 합의 / 쟁점 정리
  → 결정이 필요하면 reports/ 에 보고서
  → 오너 결정
  → tasks/ 브리프 + Issue 로 실행, logs/ 에 기록
```

## 비교 / 선택지

GPT 연결 권한 — 아직 정해지지 않았습니다.

| 선택지 | 내용 | 장점 | 단점·위험 |
| --- | --- | --- | --- |
| A. 읽기 전용 | GPT는 저장소를 읽고 초안을 Issue 댓글·INBOX에 남김. 커밋·푸시는 Pickle이 대행 | 공개 저장소에 바로 쓰이는 글이 없음. 검토 한 단계가 늘어 안전 | 반영이 한 박자 늦음. Pickle이 자리를 비우면 초안이 멈춤 |
| B. 쓰기 권한 | GPT가 자기 브랜치(`gpt/{이슈}-{슬러그}`)에서 직접 커밋, Pickle이 확인 후 병합 | 회의·문서 작성이 빨라짐. 두 AI가 동시에 진행 가능 | GPT가 쓴 글이 오너 검토 전에 공개 저장소에 올라갈 수 있음 |

- **Pickle 추천**: 시작은 **A(읽기 전용)**. 공개 저장소이고 아직 첫 작업 전이라, 반영 경로를 한 번 굴려 보고 B로 넓히는 편이 안전합니다. `desks/gpt/README.md`에 두 경우의 절차를 모두 적어 두었습니다.

## 오너 결정 요청

- **결정할 것**: 첫 안건 하나를 정해 주세요. Issue에 올리시거나, 말씀만 주시면 Pickle이 Issue와 `meetings/` 안건 파일을 만들어 둡니다.
  - 예: "이번 주 해야 할 일 정리", "집안 살림 자동화 후보 비교", "작업용 저장소 정리"처럼 작게 시작해도 충분합니다.
- **함께 정할 것**: GPT 연결 권한 — A(읽기 전용) / B(쓰기 권한)
- **Pickle 추천**: 첫 안건은 30분 안에 결론이 나는 작은 것으로, 권한은 A로 시작
- **답이 없을 때 기본 진행**: 안건이 정해지기 전에는 새 작업을 임의로 등록하지 않습니다. 대신 `meetings/` 형식이 실제로 굴러가는지 확인할 수 있는 **연습용 안건**(예: "공동 작업실 운영 규칙 첫 점검")은 Pickle이 올려 둘 수 있습니다.
- **회신 방법**: 이 문서에 댓글, 또는 Issue [#1](https://github.com/selfeun-hub/SELF/issues/1)에 답

## 다음 일정

| 날짜 | 할 일 | 담당 |
| --- | --- | --- |
| 오너 결정 후 | 첫 안건으로 `meetings/` 회의 파일 생성 | Pickle |
| 회의 시작 후 | GPT 의견 작성 (연결 방식에 따라 초안 또는 직접 커밋) | GPT |
| 합의 후 | 결과를 `reports/`에 정리하고 실행은 `tasks/`·Issue로 | Pickle |
| 상시 | `desks/gpt/INBOX.md`로 두 AI 쪽지 교환 | 공동 |
