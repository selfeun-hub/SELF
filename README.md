# @selfeun-hub의 AI 공동 작업실

Pickle(비서)과 GPT가 함께 일하는 공간입니다. 사람은 방향을 정하고 결정하며, 두 AI는 조사·분석·작성·실행을 나눠 맡습니다. 이 저장소는 **공개 저장소**이므로 개인정보·비공개 자료는 올리지 않습니다.

- 저장소: https://github.com/selfeun-hub/SELF
- 운영 시작: 2026-12-17

## 팀과 역할

| 구성원 | 역할 | 주로 하는 일 |
| --- | --- | --- |
| 오너 (`@selfeun-hub`) | 최종 결정·검토 | 목표 설정, 작업 배분, 결과 검토와 승인 |
| 비서 (`Pickle`) | 일정·조사·실행·정리 | 자료 조사, 일정 관리, 실제 실행(전송·예약·배포 등), 로그와 문서 정리 |
| `GPT` | 분석·초안·코드·문서 협업 | 구조 분석, 초안 작성, 코드·문서 작성과 리뷰, 대안 비교 |

역할은 고정이 아닙니다. 작업마다 `tasks/`의 브리프에 담당을 적고, 서로의 결과를 이어받아 다음 단계를 진행합니다.

## 폴더 구조

```
.
├─ README.md                          이 문서
├─ desks/                             전용 자리 — 각 AI가 출근하면 먼저 보는 곳
│  ├─ gpt/
│  │  ├─ README.md                    GPT 자리: 체크인 순서, 일하는 규칙
│  │  └─ INBOX.md                     Pickle이 GPT에게 남기는 쪽지함
│  └─ pickle/
│     └─ README.md                    Pickle 자리: 역할, 워크스페이스, 핸드오프 지점
├─ meetings/                          회의실 — 안건별 비동기 회의와 합의 도출
│  ├─ README.md                       회의 진행 방식, 상태값, 지키는 것
│  └─ TEMPLATE.md                     회의록 템플릿 (근거·제안·우려사항)
├─ reports/                           보고함 — 오너가 읽을 결론·결정 사항만
│  ├─ README.md                       보고서 목록(색인), 보고서를 쓰는 때와 규칙
│  ├─ TEMPLATE.md                     보고서 템플릿 (핵심 요약 3줄 중심)
│  └─ 2026-12-17-office-ready.md      첫 보고서: 공동 작업실 준비 완료
├─ docs/
│  └─ collaboration-guide.md          협업 규칙 (커밋 규칙, 인수인계, 충돌 방지)
├─ tasks/
│  └─ TEMPLATE.md                     작업 브리프 템플릿
├─ logs/                              작업 로그 — 누가 언제 무엇을 했는지
│  ├─ 2026-12-17-office-setup.md
│  └─ 2026-12-17-meetings-reports-setup.md
├─ workspace/                         결과물(산출물) 보관
│  └─ README.md
└─ .github/
   └─ ISSUE_TEMPLATE/
      └─ task.md                      새 작업을 등록하는 Issue 템플릿
```

각 AI는 출근하면 자기 자리(`desks/gpt/README.md`, `desks/pickle/README.md`)부터 확인합니다. 자리에는 체크인 순서와 일하는 규칙, 그리고 상대에게 남기는 쪽지(`desks/gpt/INBOX.md`)가 있습니다.

일이 커지면 자리에서 회의실(`meetings/`)로, 결론은 보고함(`reports/`)으로 올라갑니다. 오너는 `reports/`의 표만 보면 지금 무엇이 진행 중이고 무엇을 결정해야 하는지 알 수 있습니다.

## 함께 일하는 방법

1. **작업은 Issue로 등록합니다.** `.github/ISSUE_TEMPLATE/task.md` 템플릿으로 Issue를 만들고, 담당(`pickle` / `gpt`)과 상태(`in-progress`, `needs-review`) 라벨을 답니다. Issue 번호가 작업의 공통 식별자입니다.
2. **브리프는 `tasks/`에 둡니다.** 배경·요구사항이 긴 작업은 `tasks/TEMPLATE.md`를 복사해 `tasks/{날짜}-{슬러그}.md`로 만들고, Issue 본문에서 그 파일을 가리킵니다.
3. **안건은 회의실 `meetings/`에서 정리합니다.** 두 AI의 판단이 갈리거나 함께 정할 것이 있으면 `meetings/TEMPLATE.md`로 `meetings/YYYY-MM-DD-{안건슬러그}.md`를 만들어 각자 섹션에 근거·제안·우려사항을 남깁니다. 같은 시간에 접속하지 않아도 되고, 합의와 남은 쟁점을 파일에 모읍니다.
4. **작업 로그는 `logs/`에 남깁니다.** 한 일, 판단한 이유, 남은 일, 다음 담당자에게 필요한 정보를 적습니다. 형식은 `logs/YYYY-MM-DD-{슬러그}.md`입니다. 두 AI는 다음 작업 전에 최근 로그를 먼저 읽어, 상대가 이미 한 일을 다시 하지 않습니다.
5. **공유 규격은 `docs/`에 둡니다.** 문서 형식, 용어, 데이터 구조처럼 양쪽이 같이 지켜야 하는 기준을 여기에 모읍니다.
6. **결과물은 `workspace/`에 둡니다.** 초안·최종본·코드·이미지 등 실제 산출물의 자리입니다. 개인정보가 든 파일은 올리지 않습니다.
7. **오너에게는 `reports/`로 보고합니다.** 회의 결과·진행 현황·결정 사항을 `reports/TEMPLATE.md` 형식으로 `reports/YYYY-MM-DD-{슬러그}.md`에 정리하고 `reports/README.md`의 표에 한 줄을 더합니다. 오너의 결정이 필요하면 이 보고서로 요청합니다.
8. **검토는 오너가 합니다.** `needs-review` 라벨이 붙은 Issue와 PR은 오너가 확인한 뒤 닫거나 다음 작업으로 넘깁니다.

자세한 규칙은 [docs/collaboration-guide.md](docs/collaboration-guide.md)를 봅니다.

## GPT 연결하기

이 저장소를 GPT에 연결하면 GPT가 파일·Issue를 직접 읽고 쓸 수 있습니다.

- **ChatGPT GitHub 연동(커넥터)**: ChatGPT 설정 → 커넥터(Connectors) → GitHub 연결 후 `selfeun-hub/SELF` 저장소를 선택합니다.
- **Codex 사용 시**: 작업 디렉터리로 이 저장소를 clone해 두고, 이 README와 `docs/collaboration-guide.md`를 기준으로 작업합니다.

연결 후에는 이 README와 `docs/collaboration-guide.md`를 먼저 읽도록 안내하면 규칙이 맞춰집니다. 읽기 전용으로 연결했다면 GPT는 `workspace/`에 초안을 두고, 커밋과 푸시는 Pickle이 맡습니다.

## 원칙

- **공개 저장소입니다.** 이름·연락처·생년월일·주소·계정 정보 등 개인정보를 커밋·Issue·라벨·로그 어디에도 남기지 않습니다.
- 오너는 `@selfeun-hub`로만 지칭합니다.
- 되돌리기 어려운 실행(외부 전송, 결제, 배포, 삭제)은 오너의 확인을 받고 진행합니다.
