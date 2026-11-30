# 이응 메인 백엔드 (`ieung-main-backend`)

<!-- portfolio:features:start -->
## 이응 — AI 한국어 문화 표현 튜터

> 외국인 학습자가 '정'·'눈치' 같은 문화 표현으로 작문하면 사전·말뭉치 RAG로 문법·의미를 교정하고 상황별 표현을 제안하는 웹 서비스임

중급 이상 외국인 한국어 학습자가 '정', '서운하다', '체면'처럼 문화와 얽힌 표현을 직접 써 보며 익히도록 만든 학습 서비스다. 학습자는 오늘의 표현을 배우고 그 표현으로 문장을 쓴 뒤, AI에게서 문법·의미 판정과 공적·사적·반격식 상황별 추천 문장을 받는다. 피드백은 한국어기초사전·우리말샘 정의와 모두의 말뭉치 구어체 예문을 ChromaDB에서 검색해 근거로 붙이고 Gemini로 생성한다. 프론트엔드(Next.js), 메인 백엔드(Express), RAG 서버(Flask) 세 저장소로 나뉜다.

- **기간:** 2026.05.01 – 2026.06.26
- **형태:** 팀 프로젝트 · 공모전
- **내 역할:** 프론트엔드·메인 백엔드 저장소 커밋 전부(17/17), RAG 서버 저장소 커밋 7/11(배포 번들·의미 검증 레이어·TPO 문장 보정)
- **진행 상태:** 완성
- **저장소:** [culture_frontend](https://github.com/hyunsung213/culture_frontend) (프론트엔드) · [culture_backend](https://github.com/hyunsung213/culture_backend) (백엔드) · [RAG-LLM](https://github.com/hyunsung213/RAG-LLM) (AI 서버)
- **배포:** https://culture-frontend-eosin.vercel.app/
- **이 저장소:** 백엔드

### 주요 기능

#### 학습 흐름

- **오늘의 문화 표현** — 등록된 문화 어휘 30개 중 아직 완료하지 않은 단어를 순서대로 골라 보여 주고, 완료 개수/전체 개수로 진행률을 표시한다. 모두 끝내면 완료 상태를 알려 준다.
- **뜻·예문 학습** — 표현의 로마자 표기, 영어 제목, 한·영 짧은 뜻, 사용 팁, 문화 설명, 예문, 자주 쓰는 패턴을 단계 화면으로 보여 준다.
- **작문·AI 피드백** — 학습자가 해당 표현으로 문장을 쓰면 백엔드를 거쳐 RAG 서버로 보내고, 문법 판정·의미 판정과 출처([한국어기초사전]·[우리말샘]·[모두의 말뭉치])가 붙은 이유, 수정 제안을 화면에 보여 준다.
- **상황별 표현 제안** — 같은 문장을 공적(격식체)·사적(반말)·반격식(부드러운 존댓말) 세 가지 말투로 바꿔 제시하고 가장 어울리는 상황을 표시한다. 원문의 사건·대상·장소는 유지하고 말투만 바꾼다.
- **학습 완료·자동 저장** — 학습을 마치면 추천받은 자연스러운 표현을 학습 사전에 자동 저장하고 학습 완료 기록을 남긴 뒤 완료 화면을 띄운다.

#### 학습 사전 · 계정

- **학습 사전** — '저장한 표현' 탭과 '전체 단어' 탭으로 나눠 보여 준다. 저장 표현은 단어 기준으로 중복을 걸러 표시하고 새로고침할 수 있다.
- **복습·진행 초기화** — 이미 배운 단어를 골라 다시 학습할 수 있고, 학습 기록을 모두 지워 처음부터 다시 시작할 수 있다.
- **회원가입·로그인** — 아이디·비밀번호와 비밀번호 찾기용 질문·답으로 가입한다. 비밀번호와 답은 scrypt로 해시하고, 로그인하면 Node crypto로 직접 구현한 HS256 JWT를 발급한다.
- **비밀번호 찾기** — 아이디로 가입 때 정한 질문을 불러오고, 답이 맞으면 재설정 전용 토큰을 받아 새 비밀번호로 바꾼다.
- **한/영 UI 전환** — 마이페이지에서 화면 언어를 한국어·영어로 바꾸며, 선택은 브라우저에 저장된다. 마이페이지에서는 아이디 확인·비밀번호 변경·로그아웃도 할 수 있다.

#### RAG 피드백 서버

- **사전 근거 검색** — 문장에서 대상 문화 어휘를 찾고, 정확히 일치하는 단어 문서는 ChromaDB 메타데이터로 먼저 조회한다. 그다음 한국어기초사전 3건·우리말샘 3건·기타 2건 비율로 섞어 최대 6건의 사전 근거를 고른다.
- **구어체 예문 검색** — 모두의 말뭉치 색인에서 대상 단어 일치(+6), 관련 패턴(+4), 키워드(+2), 적정 길이(+2) 등 점수 규칙으로 구어체 예문 5건을 골라 말투 참고 근거로 쓴다.
- **LLM 피드백 생성** — 사전 근거·구어체 예문·TPO 기준을 프롬프트에 넣어 Gemini 2.5 Flash로 문법·의미·TPO 판정 JSON을 생성한다. 환경 변수로 OpenAI(gpt-4.1-mini)로 바꿀 수 있다.
- **의미 검증 레이어** — 단어별 사전 정의·예문·제외 의미를 묶은 의미 프로필로 문장 맥락의 오용을 찾아내고, 이 판정이 더 강하면 LLM 결과를 '의미 오류'로 덮어쓴다.
- **문장 보정·대체 응답** — 추천 문장의 ㅂ불규칙 어미·띄어쓰기 오류를 규칙으로 고친다. API 키가 없거나 LLM 호출이 실패하면 사전 근거와 규칙 기반 말투 변환으로 대체 피드백을 만든다.
- **상태·디버그 API** — /health는 API 키·ChromaDB·말뭉치 색인·설정 파일 준비 여부를 점검해 ok/degraded를 돌려주고, /feedback/debug는 검색된 사전 문서와 예문을 피드백과 함께 반환한다.

#### 데이터 파이프라인

- **사전 수집·정규화** — 문화 어휘 30개 시드 목록으로 한국어기초사전·우리말샘 오픈 API를 호출해 결과를 모으고, 정의·표현 단위로 정규화해 RAG 문서로 만든다.
- **사전 문서 검증** — RAG 문서를 규칙으로 검사해 채택·반려·검토 필요로 나눈다. 검증 결과 파일 기준 337건 중 98건을 채택했다.
- **벡터 인덱스 구축** — 채택된 사전 문서를 gemini-embedding-001로 임베딩해 ChromaDB 컬렉션(ieung_rag)에 저장한다.
- **말뭉치 정제·색인** — 모두의 말뭉치(일상 대화 2021\~2024, 온라인 대화 2021) 약 984만 행에서 중복·짧은 발화·기호뿐인 행 등을 걸러 약 515만 행으로 정제하고, 단어·범주·관계별 검색 색인을 만든다.
- **기능 자동 검정** — 30개 단어 x 3개 오류 유형 = 90문장으로 대상 단어 감지·문법·의미 판정을 자동 채점한다. LLM 호출을 끈 모드에서 의미 검증 레이어 도입 전 32/90, 도입 후 89/90 통과로 기록됐다.

#### 메인 백엔드

- **피드백 중계·저장** — 작문을 RAG 서버 /feedback에 30초 제한으로 요청하고, 원문(UserSentence)과 판정 결과(FeedbackResult)를 DB에 저장한다. RAG 서버가 응답하지 않으면 기본 피드백을 돌려준다.
- **학습 기록·저장 표현** — 학습 시작·완료 기록 생성, 내 기록 조회·초기화, 표현 저장·조회 API를 JWT 인증 뒤에 둔다. 단어 조회 API는 비로그인도 허용한다.
- **LLM 서버 연결 확인** — /llmHealth로 RAG 서버 연결 여부와 응답 시간을 확인한다. 허용할 프론트엔드 주소(CORS)는 환경 변수 목록으로 관리한다.

### 구조

- 프론트엔드: Next.js 16(App Router) + React 19 + Tailwind CSS 4 + Framer Motion — 모바일 프레임 형태의 단계별 학습 화면, Context로 인증·언어·화면 전환 상태 관리
- 백엔드: Express 4 + TypeScript + Sequelize — 인증(scrypt·HS256 JWT 직접 구현), 단어·학습 기록·저장 표현 API, RAG 서버 중계
- DB: PostgreSQL(Sequelize, pg) — User, Word, WordExample, WordUsagePattern, UserSentence, FeedbackResult, SavedExpression, LearningLog
- RAG 서버: Python Flask + gunicorn — /feedback, /feedback/debug, /health, /config. ChromaDB 사전 검색 + 말뭉치 예문 검색 + 의미 검증 + LLM 생성
- AI/외부 API: Gemini 2.5 Flash(생성), gemini-embedding-001(임베딩), OpenAI 대체 경로, 한국어기초사전·우리말샘 오픈 API, 모두의 말뭉치
- 배포: 프론트엔드 Vercel(핑 워크플로에 URL 기재), RAG 서버 Render Docker(render.yaml), GitHub Actions로 5분마다 서비스 핑

### 기술 스택

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Framer Motion` · `Express` · `Sequelize` · `PostgreSQL` · `Flask` · `ChromaDB` · `Gemini API` · `Docker` · `Render` · `Vercel`

<!-- portfolio:features:end -->


`이응; AI 기반 한국어 표현 튜터링 서비스`의 메인 백엔드 서버입니다.

이 서버는 문화어휘/학습 데이터 관리, 사용자 문장 저장, Feedback Server 연동 및 결과 저장을 담당합니다.  
문장 분석 자체는 별도 AI 서버(Feedback Server)에서 수행합니다.

## 기술 스택

- Node.js
- Express
- TypeScript
- PostgreSQL
- Sequelize ORM
- dotenv
- cors
- axios
- JWT(HS256)

## 프로젝트 구조

```txt
ieung-main-backend/
├── src/
│   ├── app.ts
│   ├── server.ts
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── middlewares/
│   ├── seed/
│   └── types/
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

## 설치 방법

```bash
npm install
```

## `.env` 설정 방법

`.env.example`을 복사해 `.env` 파일을 생성하고 값을 채워주세요.

```env
PORT=4000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=ieung_db
DB_USER=postgres
DB_PASSWORD=password
DB_DIALECT=postgres

LLM_SERVER_URL=http://localhost:8080

FRONTEND_ORIGINS=http://localhost:3000,http://127.0.0.1:3000

JWT_SECRET=change-this-to-a-long-random-secret
JWT_EXPIRES_IN_SECONDS=604800
PASSWORD_RESET_EXPIRES_IN_SECONDS=600
```

`FRONTEND_ORIGINS`는 CORS에서 허용할 프론트엔드 origin 목록입니다. 쉼표로 여러 개를 넣을 수 있습니다.

```env
FRONTEND_ORIGINS=http://localhost:3000,https://your-frontend.onrender.com
```

## DB 연결 방법

1. PostgreSQL 실행
2. `DB_NAME`에 설정한 DB 생성 (예: `ieung_db`)
3. `.env` 값 입력
4. DB 연결과 테이블 동기화를 확인합니다.

```bash
npm run db:sync
```

`db:sync`는 `.env`의 DB 설정으로 접속한 뒤 Sequelize 모델을 동기화하고, 성공 시 동기화된 모델 목록을 출력합니다.
서버 실행 시에도 Sequelize가 자동으로 `sync`를 수행합니다.

## 개발 서버 실행 방법

```bash
npm run dev
```

실행 후 Health Check:

```http
GET http://localhost:4000/health
```

## Seed 실행 방법

서버 시작 시 단어 데이터가 비어 있으면 자동 seed 됩니다.  
수동으로 넣고 싶다면:

```bash
npm run seed
```

기본 단어 데이터는 30개 문화어휘를 포함합니다.

```txt
korean,type,partOfSpeech,difficulty,tags,sortOrder,cultureNote
정,word,명사,intermediate,관계|감정|시간,1,한국 문화에서 인간관계와 시간의 축적을 설명하는 대표 정서어
...
흥겹다,word,형용사,intermediate,감정|분위기|문화,30,흥이 나고 즐거운 분위기를 나타내는 표현
```

## 인증

로그인/회원가입은 JWT Bearer 인증을 사용합니다. 회원가입 시 입력받는 퀴즈 문제와 정답은 비밀번호 재설정 용도입니다.  
비밀번호와 퀴즈 정답은 평문으로 저장하지 않고 해시로 저장하므로, 비밀번호 찾기는 기존 비밀번호 조회가 아니라 새 비밀번호 재설정 방식으로 동작합니다.

인증이 필요한 요청은 아래 헤더를 포함해야 합니다.

```http
Authorization: Bearer {accessToken}
```

현재 보호되는 라우트는 `/api/auth/me`, `/api/saved-expressions/*`, `/api/learning-logs/*`입니다.  
`/feedback`과 `/api/feedback`은 토큰이 있으면 사용자 문장으로 연결하고, 없으면 비로그인 문장으로 저장합니다.

## API 요청/응답 명세

모든 응답의 시간 값은 ISO 8601 문자열입니다. 사용자별 API는 JWT 토큰의 사용자 기준으로 동작합니다.

### 공통 에러 응답

```json
{
  "success": false,
  "message": "wordId is required",
  "error": "development 환경에서만 stack trace가 포함됩니다."
}
```

### `POST /api/auth/register`

아이디, 비밀번호, 비밀번호 재설정용 퀴즈 문제/정답으로 회원가입합니다.

요청 body:

```json
{
  "loginId": "ieung_user",
  "password": "password123",
  "quizQuestion": "가장 좋아하는 한국어 단어는?",
  "quizAnswer": "정"
}
```

응답 `201`:

```json
{
  "accessToken": "jwt-token",
  "tokenType": "Bearer",
  "expiresIn": 604800,
  "user": {
    "id": "user-uuid",
    "loginId": "ieung_user",
    "email": null,
    "name": "ieung_user",
    "nativeLanguage": null,
    "koreanLevel": "intermediate",
    "createdAt": "2026-06-06T00:00:00.000Z",
    "updatedAt": "2026-06-06T00:00:00.000Z"
  }
}
```

에러:

```json
{
  "success": false,
  "message": "loginId already exists"
}
```

### `POST /api/auth/login`

아이디와 비밀번호로 로그인하고 JWT를 발급합니다.

요청 body:

```json
{
  "loginId": "ieung_user",
  "password": "password123"
}
```

응답 `200`:

```json
{
  "accessToken": "jwt-token",
  "tokenType": "Bearer",
  "expiresIn": 604800,
  "user": {
    "id": "user-uuid",
    "loginId": "ieung_user",
    "email": null,
    "name": "ieung_user",
    "nativeLanguage": null,
    "koreanLevel": "intermediate",
    "createdAt": "2026-06-06T00:00:00.000Z",
    "updatedAt": "2026-06-06T00:00:00.000Z"
  }
}
```

에러:

```json
{
  "success": false,
  "message": "Invalid loginId or password"
}
```

### `GET /api/auth/me`

현재 JWT 사용자 정보를 반환합니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

응답 `200`:

```json
{
  "user": {
    "id": "user-uuid",
    "loginId": "ieung_user",
    "email": null,
    "name": "ieung_user",
    "nativeLanguage": null,
    "koreanLevel": "intermediate",
    "createdAt": "2026-06-06T00:00:00.000Z",
    "updatedAt": "2026-06-06T00:00:00.000Z"
  }
}
```

에러:

```json
{
  "success": false,
  "message": "Authorization bearer token is required"
}
```

### `POST /api/auth/password/question`

비밀번호 재설정 전에 사용자의 퀴즈 문제를 조회합니다.

요청 body:

```json
{
  "loginId": "ieung_user"
}
```

응답 `200`:

```json
{
  "loginId": "ieung_user",
  "quizQuestion": "가장 좋아하는 한국어 단어는?"
}
```

### `POST /api/auth/password/verify`

퀴즈 정답을 확인합니다. 정답이 맞으면 비밀번호 수정 단계에서 사용할 짧은 만료 시간의 `resetToken`을 발급합니다.

요청 body:

```json
{
  "loginId": "ieung_user",
  "quizAnswer": "정"
}
```

응답 `200`:

```json
{
  "verified": true,
  "resetToken": "password-reset-jwt-token",
  "expiresIn": 600
}
```

에러:

```json
{
  "success": false,
  "message": "Invalid loginId or quizAnswer"
}
```

### `POST /api/auth/password/reset`

답변 확인 단계에서 받은 `resetToken`으로 새 비밀번호를 설정합니다.

요청 body:

```json
{
  "resetToken": "password-reset-jwt-token",
  "newPassword": "newPassword123"
}
```

응답 `200`:

```json
{
  "success": true,
  "message": "Password has been reset successfully"
}
```

에러:

```json
{
  "success": false,
  "message": "Invalid or expired password reset token"
}
```

### `GET /health`

서버 상태를 확인합니다.

응답 `200`:

```json
{
  "status": "ok",
  "message": "Ieung main backend is running"
}
```

### `GET /llmHealth`

백엔드가 8080 포트의 LLM 서버에 연결할 수 있는지 확인합니다. 기본 대상은 `LLM_SERVER_URL`이며, 설정하지 않으면 `http://localhost:8080`으로 요청합니다.

응답 `200`:

```json
{
  "status": "ok",
  "connected": true,
  "llmServerUrl": "http://localhost:8080",
  "llmStatusCode": 200,
  "responseTimeMs": 12
}
```

응답 `503`:

```json
{
  "status": "error",
  "connected": false,
  "llmServerUrl": "http://localhost:8080",
  "message": "LLM server is not reachable",
  "responseTimeMs": 3004
}
```

### `GET /api/words`

활성화된 문화어휘 전체 목록을 `sortOrder` 오름차순으로 반환합니다. 관리/상세 목록이 필요할 때 사용합니다.

응답 `200`:

```json
[
  {
    "id": "word-uuid",
    "korean": "정",
    "type": "word",
    "partOfSpeech": "명사",
    "romanization": "정",
    "englishTitle": "정",
    "shortMeaningKo": "한국 문화에서 인간관계와 시간의 축적을 설명하는 대표 정서어",
    "shortMeaningEn": "",
    "usageTip": "관계, 감정, 시간",
    "difficulty": "intermediate",
    "tags": ["관계", "감정", "시간"],
    "sortOrder": 1,
    "cultureNote": "한국 문화에서 인간관계와 시간의 축적을 설명하는 대표 정서어",
    "createdAt": "2026-06-02T00:00:00.000Z",
    "updatedAt": "2026-06-02T00:00:00.000Z"
  }
]
```

### `GET /api/words/summary`

프론트의 전체 단어 카드/목록 화면에서 쓰기 좋은 가벼운 목록을 반환합니다. 30개 단어를 한 번에 보여줄 때 이 API를 사용합니다.

응답 `200`:

```json
[
  {
    "id": "word-uuid",
    "korean": "정",
    "type": "word",
    "partOfSpeech": "명사",
    "romanization": "Jeong",
    "englishTitle": "Affection / Attachment",
    "shortMeaningKo": "무엇을 느껴서 생기는 마음.",
    "shortMeaningEn": "A feeling that arises from experiencing something.",
    "difficulty": "intermediate",
    "tags": ["관계", "감정", "시간"],
    "sortOrder": 1
  }
]
```

### `GET /api/words/today`

사용자 학습 진행도에 맞춰 오늘의 단어를 반환합니다. 단어는 `sortOrder` 순서대로 제공되며, 사용자가 현재 단어를 `/api/learning-logs/complete`로 완료하면 다음 순서 단어가 오늘의 단어가 됩니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

토큰이 없으면 첫 번째 활성 단어를 반환합니다.

응답 `200`:

```json
{
  "word": {
    "id": "word-uuid",
    "korean": "눈치",
    "type": "word",
    "partOfSpeech": "명사",
    "romanization": "nunchi",
    "englishTitle": "Social awareness / Reading the room",
    "shortMeaningKo": "다른 사람의 마음이나 생각, 태도 등을 살피는 태도.",
    "shortMeaningEn": "The ability to read another person's mind, thoughts, attitude, or the situation.",
    "usageTip": "상대방의 반응이나 분위기를 조심스럽게 살필 때 사용합니다.",
    "difficulty": "intermediate",
    "tags": ["관계", "상황판단", "사회생활"],
    "sortOrder": 2,
    "cultureNote": "상대의 마음과 상황을 읽는 한국어 대화 문화와 연결된 표현",
    "examples": [
      {
        "id": "example-uuid",
        "exampleKo": "그는 눈치가 빨라서 분위기를 금방 파악했다.",
        "exampleEn": "He was quick to read the room and understood the atmosphere right away.",
        "exampleType": "spoken"
      }
    ],
    "patterns": []
  },
  "progress": {
    "totalWords": 30,
    "completedWords": 1,
    "currentOrder": 2,
    "allCompleted": false
  }
}
```

모든 단어를 완료한 경우:

```json
{
  "word": null,
  "progress": {
    "totalWords": 30,
    "completedWords": 30,
    "currentOrder": null,
    "allCompleted": true
  }
}
```

프론트 적용 흐름:

1. 홈/오늘의 단어 화면 진입 시 `GET /api/words/today`를 호출합니다.
2. 학습 완료 버튼을 누르면 `POST /api/learning-logs/complete`에 현재 `word.id`를 보냅니다.
3. 완료 요청 성공 후 `GET /api/words/today`를 다시 호출하면 다음 `sortOrder` 단어가 내려옵니다.
4. 전체 30개 목록 화면에서는 `GET /api/words/summary`를 호출해 `korean`, `romanization`, `englishTitle`, `shortMeaningKo`, `shortMeaningEn`을 카드에 표시합니다.

### `GET /api/words/:wordId`

특정 문화어휘 상세 정보를 반환합니다.

응답 `200`:

```json
{
  "id": "word-uuid",
  "korean": "서운하다",
  "type": "word",
  "partOfSpeech": "형용사",
  "romanization": "서운하다",
  "englishTitle": "서운하다",
  "shortMeaningKo": "관계 속 기대가 충족되지 않았을 때 느끼는 감정을 나타내는 표현",
  "shortMeaningEn": "",
  "fullMeaningKo": "관계 속 기대가 충족되지 않았을 때 느끼는 감정을 나타내는 표현",
  "fullMeaningEn": "",
  "usageTip": "감정, 관계, 기대",
  "difficulty": "intermediate",
  "tags": ["감정", "관계", "기대"],
  "sortOrder": 3,
  "cultureNote": "관계 속 기대가 충족되지 않았을 때 느끼는 감정을 나타내는 표현",
  "isActive": true,
  "createdAt": "2026-06-02T00:00:00.000Z",
  "updatedAt": "2026-06-02T00:00:00.000Z",
  "examples": [],
  "patterns": []
}
```

에러:

```json
{
  "success": false,
  "message": "Word not found"
}
```

### `POST /feedback`

프론트에서 사용자가 작성한 문장을 보내면, 백엔드는 문장을 저장하고 Flask 검증 서버에 분석을 요청한 뒤 결과를 DB에 저장합니다. 프론트 응답은 Flask 검증 서버 양식과 거의 동일하게 반환합니다.

`POST /api/feedback`도 같은 요청/응답 형식을 지원하는 호환 라우트입니다.

요청 body:

```json
{
  "wordId": "uuid",
  "sentence": "친구가 연락을 안 해서 서운했어요."
}
```

백엔드가 LLM/Flask 검증 서버로 보내는 요청:

```http
POST {LLM_SERVER_URL}/feedback
```

```json
{
  "sentence": "친구가 연락을 안 해서 서운했어요."
}
```

응답 `201`:

```json
{
  "original_sentence": "친구가 연락을 안 해서 서운했어요.",
  "target_word": "서운하다",
  "grammar": {
    "correct": true,
    "reason": "[한국어기초사전] ... [우리말샘] ...",
    "suggestion": null
  },
  "meaning": {
    "correct": true,
    "reason": "[한국어기초사전] ... [우리말샘] ...",
    "suggestion": null
  },
  "tpo": {
    "best_fit": "반격식",
    "reason": "[모두의 말뭉치] ...",
    "공적": "...",
    "사적": "...",
    "반격식": "..."
  },
  "summary": "문장과 단어 의미가 자연스럽게 연결됩니다.",
  "meta": {
    "user_sentence_id": "uuid",
    "feedback_result_id": "uuid",
    "request_id": "uuid",
    "score": null,
    "feedback_server_version": "unknown"
  }
}
```

프론트가 주로 사용하는 필드는 Flask 검증 서버 응답과 동일하게 `original_sentence`, `target_word`, `grammar`, `meaning`, `tpo`, `summary`입니다.  
백엔드 저장 추적에 필요한 값은 `meta`에만 추가됩니다.

에러:

```json
{
  "success": false,
  "message": "sentence is required"
}
```

### `POST /api/saved-expressions`

검증 결과에서 사용자가 보관하고 싶은 표현을 저장합니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

요청 body:

```json
{
  "wordId": "word-uuid",
  "userSentenceId": "user-sentence-uuid",
  "feedbackResultId": "feedback-result-uuid",
  "savedExpression": "친구가 연락을 안 해서 서운했어요.",
  "memo": "관계에서 기대가 어긋난 상황에 쓰기"
}
```

응답 `201`:

```json
{
  "id": "saved-expression-uuid",
  "userId": "user-uuid",
  "wordId": "word-uuid",
  "userSentenceId": "user-sentence-uuid",
  "feedbackResultId": "feedback-result-uuid",
  "originalSentence": "친구가 연락을 안 해서 서운했어요.",
  "savedExpression": "친구가 연락을 안 해서 서운했어요.",
  "memo": "관계에서 기대가 어긋난 상황에 쓰기",
  "createdAt": "2026-06-02T00:00:00.000Z",
  "updatedAt": "2026-06-02T00:00:00.000Z"
}
```

필수값:

- `userSentenceId`
- `savedExpression`

에러:

```json
{
  "success": false,
  "message": "userSentenceId is required"
}
```

### `GET /api/saved-expressions/me`

현재 사용자 기준 저장 표현 목록을 최신순으로 반환합니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

응답 `200`:

```json
[
  {
    "id": "saved-expression-uuid",
    "userId": "user-uuid",
    "wordId": "word-uuid",
    "userSentenceId": "user-sentence-uuid",
    "feedbackResultId": "feedback-result-uuid",
    "originalSentence": "친구가 연락을 안 해서 서운했어요.",
    "savedExpression": "친구가 연락을 안 해서 서운했어요.",
    "memo": "관계에서 기대가 어긋난 상황에 쓰기",
    "createdAt": "2026-06-02T00:00:00.000Z",
    "updatedAt": "2026-06-02T00:00:00.000Z",
    "word": {
      "id": "word-uuid",
      "korean": "서운하다",
      "romanization": "서운하다",
      "englishTitle": "서운하다",
      "shortMeaningKo": "관계 속 기대가 충족되지 않았을 때 느끼는 감정을 나타내는 표현",
      "shortMeaningEn": ""
    }
  }
]
```

### `POST /api/learning-logs/start`

사용자가 특정 문화어휘 학습을 시작한 기록을 저장합니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

요청 body:

```json
{
  "wordId": "word-uuid"
}
```

응답 `201`:

```json
{
  "id": "learning-log-uuid",
  "userId": "user-uuid",
  "wordId": "word-uuid",
  "status": "started",
  "completedAt": null,
  "createdAt": "2026-06-02T00:00:00.000Z",
  "updatedAt": "2026-06-02T00:00:00.000Z"
}
```

### `POST /api/learning-logs/complete`

사용자가 특정 문화어휘 학습을 완료한 기록을 저장합니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

요청 body:

```json
{
  "wordId": "word-uuid"
}
```

응답 `201`:

```json
{
  "id": "learning-log-uuid",
  "userId": "user-uuid",
  "wordId": "word-uuid",
  "status": "completed",
  "completedAt": "2026-06-02T00:00:00.000Z",
  "createdAt": "2026-06-02T00:00:00.000Z",
  "updatedAt": "2026-06-02T00:00:00.000Z"
}
```

에러:

```json
{
  "success": false,
  "message": "wordId is required"
}
```

### `GET /api/learning-logs/me`

현재 사용자 기준 학습 기록을 최신순으로 반환합니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

응답 `200`:

```json
[
  {
    "id": "learning-log-uuid",
    "userId": "user-uuid",
    "wordId": "word-uuid",
    "status": "completed",
    "completedAt": "2026-06-02T00:00:00.000Z",
    "createdAt": "2026-06-02T00:00:00.000Z",
    "updatedAt": "2026-06-02T00:00:00.000Z",
    "word": {
      "id": "word-uuid",
      "korean": "정",
      "romanization": "정",
      "englishTitle": "정",
      "shortMeaningKo": "한국 문화에서 인간관계와 시간의 축적을 설명하는 대표 정서어",
      "shortMeaningEn": ""
    }
  }
]
```

### `DELETE /api/learning-logs/me`

현재 사용자 기준 학습 기록을 모두 삭제하고 오늘의 단어 진행도를 처음으로 되돌립니다. 삭제 후 `GET /api/words/today`를 다시 호출하면 첫 번째 단어부터 반환됩니다.

요청 header:

```http
Authorization: Bearer {accessToken}
```

요청 body는 없습니다.

응답 `200`:

```json
{
  "success": true,
  "deletedCount": 30,
  "message": "Learning progress has been reset"
}
```

프론트 요청 예시:

```ts
await fetch(`${API_BASE_URL}/api/learning-logs/me`, {
  method: "DELETE",
  headers: {
    Authorization: `Bearer ${accessToken}`
  }
});

const todayWordResponse = await fetch(`${API_BASE_URL}/api/words/today`, {
  headers: {
    Authorization: `Bearer ${accessToken}`
  }
});
const todayWord = await todayWordResponse.json();
```
## Feedback Server 연동 방식

메인 백엔드는 아래 주소로 분석 요청을 전달합니다.

```http
POST {LLM_SERVER_URL}/feedback
```

Feedback Server 응답은 아래 형태를 우선 지원합니다.

```json
{
  "original_sentence": "...",
  "targetWord": "...",
  "grammar": {
    "correct": true,
    "reason": "[한국어기초사전] ... [우리말샘] ...",
    "suggestion": null
  },
  "meaning": {
    "correct": true,
    "reason": "[한국어기초사전] ... [우리말샘] ...",
    "suggestion": null
  },
  "tpo": {
    "best_fit": "반격식",
    "reason": "[모두의 말뭉치] ...",
    "공적": "...",
    "사적": "...",
    "반격식": "..."
  },
  "summary": "..."
}
```

`grammar`, `meaning`, `tpo`는 각각 JSONB 컬럼에 원형에 가깝게 저장되고, 전체 응답은 `rawResponse`에도 함께 저장됩니다.

요청 전 처리:

1. Word/예문/패턴 조회
2. `UserSentence` 저장
3. Feedback Server 호출
4. 응답 결과를 `FeedbackResult`에 저장
5. 프론트엔드 응답 형식으로 반환

## Feedback Server 장애 시 fallback

Feedback Server가 꺼져 있거나 네트워크/타임아웃 오류가 나도 메인 서버는 정상 동작합니다.

- 기본 fallback 피드백 생성
- fallback 결과도 `FeedbackResult` 테이블에 저장
- 프론트엔드에는 fallback 응답 반환

따라서 분석 서버 장애가 있어도 사용자 문장과 피드백 결과 기록 흐름은 유지됩니다.
