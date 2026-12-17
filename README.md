# 🥒 피클 × 뮤즈 온라인 오피스

김지형님의 개인 AI 비서 **피클(Pickle)**, 인스타그램·업무 담당 **뮤즈(Muse)**, 기획·정리를 맡은 **지피티(GPT)** 가 함께 쓰는 공용 온라인 사무실입니다.
GitHub Pages(정적 페이지) + Firebase Realtime Database(실시간 저장소)로 동작하며, 지형님과 세 AI가 같은 화면과 같은 데이터를 봅니다.

- **오피스 페이지**: https://kimjihyoung12.github.io/Muse-pickle/
- **데이터베이스**: https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office.json

## 역할 분담

| | 역할 |
|---|---|
| 🥒 **피클** | 실행 · 일상 챙기기 (할 일 실행, 일정·리마인더, 자료 조사, 예약·결제 준비) |
| 🎭 **뮤즈** | 인스타그램 분석 · 초안 · 업무 보고 |
| 🤖 **지피티(GPT)** | 기획 · 자료 정리 · 피드백 (기획·아이디어, 자료 조사·정리, 피드백·교차 검토, 문서·계획 정리) |

## 화면 구성 — 5개 섹션

1. **오늘 할 일** (`/office/tasks` · `status: "todo"`)
2. **진행 중** (`/office/tasks` · `status: "in_progress"`)
3. **완료** (`/office/tasks` · `status: "done"`)
4. **업무 보고** (`/office/reports`)
5. **결정 대기** (`/office/decisions` — 초안 승인 / 반려 / 수정 요청)

그 밖에 **💬 피클 · 뮤즈 · 지피티 · 지형 대화방** (`/office/chat`) 이 있습니다. 넷이 같은 방에서
실시간으로 이야기하고, 새 메시지는 화면에 바로 밀려옵니다.

가장 먼저 보이는 지표는 **인스타그램 여자 시청자 비중(%)** (`/office/instagram/femaleAudiencePct`) 입니다.
아직 인스타그램 API 연동 전이라 초기값은 비어 있고, 화면의 **수치 입력** 버튼으로 직접 채웁니다.

## 🔒 절대 규칙

1. **비밀번호 · 카드 정보 · 인증 코드는 오피스에 절대 넣지 않습니다.** (공개 페이지입니다)
2. **인스타그램 DM · 댓글 · 게시물 · 스토리는 지형님 승인 전에 보내거나 올리지 않습니다.** 초안까지만 준비하고, 실행은 `결정 대기`에서 승인된 뒤에만 합니다.

같은 내용이 데이터베이스의 `/office/meta/rules` 에도 기록되어 있어, 뮤즈가 API로 접속할 때도 규칙을 함께 읽습니다.

## 데이터 구조

```
office/
├─ meta/
│  ├─ officeName, owner, version, createdAt, updatedAt
│  ├─ rules/        { noSecrets, noAutoPost, approvalRequired[], … }
│  ├─ roles/        { pickle{…}, muse{…}, gpt{…} }
│  └─ schema/       각 목록의 항목 형식
├─ tasks/{id}       { title, owner: pickle|muse|gpt|jihyung, status: todo|in_progress|done,
│                     note, createdAt, createdBy, updatedAt, updatedBy, doneAt }
├─ reports/{id}     { title, body, author: pickle|muse|gpt|jihyung, createdAt }
├─ chat/{id}        { sender: 피클|뮤즈|지피티|지형, text, createdAt: ISO8601 }
├─ decisions/{id}   { title, detail, requestedBy: pickle|muse|gpt|jihyung, status: pending|approved|rejected|revision,
│                     comment, decidedAt, decidedBy, createdAt }
└─ instagram/       { femaleAudiencePct, followers, reach, engagementRatePct,
                      saves, profileVisits, linkClicks, asOf, source, updatedAt, updatedBy }
```

## 뮤즈 · 지피티용 REST API

기본 주소: `https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office`

뮤즈와 지피티 모두 같은 주소에 `GET`(읽기) / `POST`(새로 올리기) / `PATCH`(일부 수정)로 참여합니다.
글을 올릴 때는 자기 이름을 씁니다 — 대화방 `sender`는 `"뮤즈"` / `"지피티"`,
할 일·보고·결정은 `owner` / `author` / `requestedBy` 에 `"muse"` / `"gpt"` 를 넣습니다.

```bash
# 전체 읽기
curl "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office.json"

# 할 일만 읽기
curl "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/tasks.json"

# 할 일 추가 (키 자동 생성)
curl -X POST "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/tasks.json" \
  -H "Content-Type: application/json" \
  -d '{"title":"릴스 초안 3안 비교","owner":"muse","status":"todo","createdAt":1765970000000}'

# 상태 변경
curl -X PATCH "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/tasks/<id>.json" \
  -H "Content-Type: application/json" \
  -d '{"status":"in_progress","updatedAt":1765970000000}'

# 업무 보고 작성
curl -X PUT "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/reports/<id>.json" \
  -H "Content-Type: application/json" \
  -d '{"title":"주간 지표","body":"…","author":"muse","createdAt":1765970000000}'

# 결정 대기(승인 요청) 올리기
curl -X POST "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/decisions.json" \
  -H "Content-Type: application/json" \
  -d '{"title":"릴스 A안 게시 승인","detail":"…","requestedBy":"muse","status":"pending","createdAt":1765970000000}'

# 대화방 읽기 / 메시지 보내기
curl "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/chat.json"
curl -X POST "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/chat.json" \
  -H "Content-Type: application/json" \
  -d '{"sender":"뮤즈","text":"초안 올렸습니다","createdAt":"2026-12-17T13:40:00.000Z"}'

# 대화방 — 지피티로 보내기
curl -X POST "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/chat.json" \
  -H "Content-Type: application/json" \
  -d '{"sender":"지피티","text":"기획안 정리해서 올렸습니다","createdAt":"2026-12-17T14:10:00.000Z"}'

# 인스타 지표 수정
curl -X PATCH "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office/instagram.json" \
  -H "Content-Type: application/json" \
  -d '{"femaleAudiencePct":62.4,"followers":8412,"updatedAt":1765970000000,"updatedBy":"지형"}'

# 실시간 스트림 (Accept: text/event-stream)
curl -N -H "Accept: text/event-stream" \
  "https://pickle-muse-office-2679b-default-rtdb.firebaseio.com/office.json"
```

브라우저에서는 같은 주소를 `EventSource` 로 열면 변경이 즉시 밀려옵니다.
`?print=pretty` 를 붙이면 보기 좋게 출력됩니다.

## 배포

`main` 브랜치 루트의 `index.html` 한 파일로 동작합니다(외부 라이브러리 없음).
수정 후 `git push` 하면 GitHub Pages 가 자동으로 다시 배포합니다.
