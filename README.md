# 이응 (Ieung) — 메인 백엔드 서버 (`ieung-main-backend`)

> 외국인 학습자를 위한 AI 한국어 문화 표현 튜터 **이응(Ieung)** 의 메인 API 서버입니다. 문화 어휘(30개)·학습 기록·저장 표현 관리, 인증(scrypt + HS256 JWT), AI 피드백 서버(RAG-LLM) 중계 및 장애 시 Fallback 처리를 담당합니다.

## 한눈에 보기

- **해결하는 문제:** 프론트엔드와 AI RAG 서버 사이에서 사용자 인증, 학습 진행도 추적, 작문·피드백 영속화, AI 서버 장애 시 기본 응답 복구를 안정적으로 처리합니다.
- **핵심 기능:** 자체 구현 HS256 JWT·scrypt 인증 및 보안 질문 기반 비밀번호 재설정, 30개 문화 어휘 조회 및 진행도 기반 오늘의 단어 제공, RAG 서버 중계(`/feedback`) 및 DB 저장, 개인 학습 사전·학습 기록 관리
- **관련 저장소:**
  - 프론트엔드: [culture_frontend](https://github.com/hyunsung213/culture_frontend) · [라이브 서비스](https://culture-frontend-eosin.vercel.app/)
  - 메인 백엔드: [culture_backend](https://github.com/hyunsung213/culture_backend) (이 저장소)
  - AI RAG 피드백 서버: [RAG-LLM](https://github.com/hyunsung213/RAG-LLM)

## 기술 스택

- **Runtime & Framework:** Node.js, Express 4, TypeScript 5
- **Database & ORM:** PostgreSQL, Sequelize 6 (`pg`)
- **HTTP & Middleware:** Axios, CORS, dotenv
- **Auth & Security:** Node.js `crypto` 기반 `scrypt` 해싱 + HS256 JWT (`purpose` 검증 포함)

## 아키텍처 & 디렉터리 구조

```text
culture_backend/
├── src/
│   ├── app.ts                  # Express 앱 설정, CORS, /health, /llmHealth, 라우터 마운트
│   ├── server.ts               # 서버 기동, DB sync, 비운영 환경 데모 계정/초기 단어 시드
│   ├── config/
│   │   ├── database.ts         # Sequelize PostgreSQL 연결 설정
│   │   └── env.ts              # 환경변수 파싱 및 필수값 검증
│   ├── controllers/            # 요청 검증 및 응답 직렬화
│   ├── middlewares/
│   │   ├── auth.middleware.ts  # Bearer access JWT 필수/선택 검증
│   │   ├── error.middleware.ts # AppError 및 전역 에러 핸들러
│   │   └── mockAuth.middleware.ts # 개발용 데모 유저 ID 상수
│   ├── models/                 # User, Word, WordExample, WordUsagePattern, UserSentence, FeedbackResult, SavedExpression, LearningLog
│   ├── routes/                 # auth, word, feedback, savedExpression, learningLog 라우트
│   ├── scripts/
│   │   └── dbSync.ts           # 단독 DB 연결 확인 및 테이블 동기화 스크립트
│   ├── seed/
│   │   └── seedWords.ts        # 30개 문화 어휘 및 예문 시드 데이터
│   ├── services/               # 비즈니스 로직 및 feedbackServer.service.ts(RAG 중계/Fallback)
│   ├── types/                  # Express Request 확장 및 Feedback DTO 타입
│   └── utils/
│       ├── jwt.util.ts         # HS256 JWT 서명 및 검증
│       └── password.util.ts    # scrypt 비밀번호·퀴즈 답변 해싱/검증
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

## 주요 기능 (모듈별)

- **인증 (`auth`):** 아이디·비밀번호·비밀번호 복구 질문/답변으로 가입하며, 비밀번호와 답변은 `scrypt`로 해시해 저장합니다. 액세스 토큰(`purpose: "access"`)과 비밀번호 재설정 토큰(`purpose: "password_reset"`)을 용도별로 분리해 검증합니다.
- **문화 어휘 (`words`):** 30개 한국어 문화 표현의 전체 목록, 요약 목록, 상세 정보, 사용자별 완료 기록을 반영한 '오늘의 단어'를 제공합니다.
- **AI 피드백 중계 (`feedback`):** 학습자 작문을 `UserSentence`에 저장한 뒤 RAG 서버(`{LLM_SERVER_URL}/feedback`)에 30초 제한으로 분석을 요청하고 결과를 `FeedbackResult`에 기록합니다. RAG 서버 장애 시 Fallback 피드백을 반환해 학습 흐름이 끊기지 않도록 합니다.
- **학습 사전 & 학습 기록 (`saved-expressions`, `learning-logs`):** 본인 문장 소유권을 검증한 뒤 표현을 저장하고, 단어별 학습 시작·완료·진행 초기화를 지원합니다.

## 환경변수 및 실행 방법

### 1. 의존성 설치

```bash
npm install
```

### 2. `.env` 설정

`.env.example`을 복사해 `.env` 파일을 생성하고 환경에 맞게 값을 채웁니다.

```bash
cp .env.example .env
```

```env
NODE_ENV=development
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

- `NODE_ENV`: `development`일 때 에러 응답에 스택 트레이스가 포함되며, 로컬 개발용 데모 계정이 자동 생성됩니다. `production`에서는 `JWT_SECRET`이 필수이며 데모 계정은 생성되지 않습니다.
- `FRONTEND_ORIGINS`: CORS에서 허용할 프론트엔드 origin 목록입니다. 쉼표(`,`)로 여러 주소를 지정할 수 있습니다.

### 3. DB 동기화 및 초기 단어 시드

1. PostgreSQL을 실행하고 `DB_NAME`(예: `ieung_db`) 데이터베이스를 생성합니다.
2. 모델 동기화 및 30개 문화 어휘 시드를 실행합니다.

```bash
npm run db:sync
npm run seed
```

> 서버 실행 시에도 자동으로 테이블을 동기화하며, `words` 테이블이 비어 있으면 30개 문화 어휘(예: `1. 정` ~ `30. 눈치`)를 자동으로 시드합니다.

### 4. 서버 실행

```bash
# 개발 모드
npm run dev

# 프로덕션 빌드 및 실행
npm run build
npm start
```

실행 후 상태 확인:

```http
GET http://localhost:4000/health
GET http://localhost:4000/llmHealth
```

## 인증 정책

인증이 필요한 요청에는 아래 헤더를 포함해야 합니다.

```http
Authorization: Bearer {accessToken}
```

- 보호 라우트: `/api/auth/me`, `/api/saved-expressions/*`, `/api/learning-logs/*`
- 선택 인증 라우트: `/api/words/*`, `/feedback`, `/api/feedback` (토큰이 있으면 해당 사용자 기준으로 진행도 조회 및 문장 저장)

## API 요청/응답 명세

모든 응답의 시간 값은 ISO 8601 문자열입니다.

### 공통 에러 응답

```json
{
  "success": false,
  "message": "wordId is required",
  "error": "NODE_ENV=development 환경에서만 stack trace가 포함됩니다."
}
```

### `GET /health`

메인 백엔드 서버 상태를 확인합니다.

응답 `200`:

```json
{
  "status": "ok",
  "message": "Ieung main backend is running"
}
```

### `GET /llmHealth`

메인 백엔드가 RAG 서버(`{LLM_SERVER_URL}/health`)에 연결할 수 있는지 확인합니다.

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

### `POST /api/auth/register`

아이디, 비밀번호, 비밀번호 재설정용 퀴즈 질문·답변으로 회원가입합니다.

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

### `POST /api/auth/login`

아이디와 비밀번호로 로그인하고 `access` JWT를 발급합니다.

요청 body:

```json
{
  "loginId": "ieung_user",
  "password": "password123"
}
```

응답 `200`: `POST /api/auth/register`와 동일한 형식

### `GET /api/auth/me`

현재 JWT 사용자 정보를 반환합니다. (`Authorization: Bearer {accessToken}` 필수)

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

### `POST /api/auth/password/question`

비밀번호 재설정 전 사용자의 보안 질문을 조회합니다.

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

보안 질문 답변을 확인하고, 일치하면 비밀번호 재설정 전용 `resetToken`을 발급합니다.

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

### `POST /api/auth/password/reset`

`resetToken`으로 새 비밀번호를 설정합니다.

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

### `GET /api/words`

활성화된 문화 어휘 전체 목록을 `sortOrder` 오름차순으로 반환합니다.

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
    "usageTip": "오랜 시간 관계를 맺으며 감정이 쌓였을 때 '정이 들다', '정이 많다'와 같이 자주 사용합니다.",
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

전체 단어 목록 화면용 요약 정보를 반환합니다.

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

사용자의 학습 완료 기록을 기준으로 아직 완료하지 않은 다음 `sortOrder` 단어와 전체 진행률을 반환합니다. 토큰이 없으면 첫 번째 활성 단어를 반환합니다.

응답 `200`:

```json
{
  "word": {
    "id": "word-uuid",
    "korean": "서운하다",
    "type": "word",
    "partOfSpeech": "형용사",
    "romanization": "Seounhada",
    "englishTitle": "Disappointed / Hurt",
    "shortMeaningKo": "생각처럼 되지 않아 만족스럽지 못하다.",
    "shortMeaningEn": "Feeling dissatisfied because things did not go as expected or hoped.",
    "usageTip": "가까운 사이에서 기대했던 배려나 관심을 받지 못해 마음이 상했을 때 '서운해'라고 표현합니다.",
    "difficulty": "intermediate",
    "tags": ["감정", "관계", "기대"],
    "sortOrder": 2,
    "cultureNote": "관계 속 기대가 충족되지 않았을 때 느끼는 감정을 나타내는 표현",
    "examples": [
      {
        "id": "example-uuid",
        "exampleKo": "생일인데 친구에게 연락이 없어서 서운했다.",
        "exampleEn": "It was my birthday, but I was sad because I didn't hear from my friend.",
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

### `GET /api/words/:wordId`

특정 문화 어휘의 상세 정보와 예문·사용 패턴을 반환합니다.

응답 `200`:

```json
{
  "id": "word-uuid",
  "korean": "서운하다",
  "type": "word",
  "partOfSpeech": "형용사",
  "romanization": "Seounhada",
  "englishTitle": "Disappointed / Hurt",
  "shortMeaningKo": "생각처럼 되지 않아 만족스럽지 못하다.",
  "shortMeaningEn": "Feeling dissatisfied because things did not go as expected or hoped.",
  "fullMeaningKo": "1. 생각처럼 되지 않아 만족스럽지 못하다.",
  "fullMeaningEn": "1. Feeling dissatisfied because things did not go as expected or hoped.",
  "usageTip": "가까운 사이에서 기대했던 배려나 관심을 받지 못해 마음이 상했을 때 '서운해'라고 표현합니다.",
  "difficulty": "intermediate",
  "tags": ["감정", "관계", "기대"],
  "sortOrder": 2,
  "cultureNote": "관계 속 기대가 충족되지 않았을 때 느끼는 감정을 나타내는 표현",
  "isActive": true,
  "createdAt": "2026-06-02T00:00:00.000Z",
  "updatedAt": "2026-06-02T00:00:00.000Z",
  "examples": [
    {
      "id": "example-uuid",
      "exampleKo": "생일인데 친구에게 연락이 없어서 서운했다.",
      "exampleEn": "It was my birthday, but I was sad because I didn't hear from my friend.",
      "exampleType": "spoken",
      "source": "hwp-seed"
    }
  ],
  "patterns": []
}
```

### `POST /feedback` · `POST /api/feedback`

사용자 문장을 `UserSentence`에 저장하고 RAG 서버(`POST {LLM_SERVER_URL}/feedback`)로 분석을 요청한 뒤, 결과를 `FeedbackResult`에 저장해 반환합니다.

요청 body:

```json
{
  "wordId": "word-uuid",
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

### `POST /api/saved-expressions`

피드백 결과에서 보관할 표현을 저장합니다. (`Authorization: Bearer {accessToken}` 필수, `userSentenceId` 소유권 검증 포함)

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

### `GET /api/saved-expressions/me`

현재 사용자의 저장 표현 목록을 최신순으로 반환합니다. (`Authorization: Bearer {accessToken}` 필수)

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
      "romanization": "Seounhada",
      "englishTitle": "Disappointed / Hurt",
      "shortMeaningKo": "생각처럼 되지 않아 만족스럽지 못하다.",
      "shortMeaningEn": "Feeling dissatisfied because things did not go as expected or hoped."
    }
  }
]
```

### `POST /api/learning-logs/start` · `POST /api/learning-logs/complete`

특정 문화 어휘의 학습 시작(`started`) 또는 완료(`completed`) 기록을 저장합니다. (`Authorization: Bearer {accessToken}` 필수)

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

### `GET /api/learning-logs/me`

현재 사용자의 학습 기록을 최신순으로 반환합니다. (`Authorization: Bearer {accessToken}` 필수)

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
      "romanization": "Jeong",
      "englishTitle": "Affection / Attachment",
      "shortMeaningKo": "무엇을 느껴서 생기는 마음.",
      "shortMeaningEn": "A feeling that arises from experiencing something."
    }
  }
]
```

### `DELETE /api/learning-logs/me`

현재 사용자의 모든 학습 기록을 삭제해 오늘의 단어 진행도를 처음으로 되돌립니다. (`Authorization: Bearer {accessToken}` 필수)

응답 `200`:

```json
{
  "success": true,
  "deletedCount": 30,
  "message": "Learning progress has been reset"
}
```

## Feedback Server 연동 및 장애 Fallback

메인 백엔드는 `POST {LLM_SERVER_URL}/feedback`으로 `{ "sentence": "..." }`를 전달하며, 응답의 `grammar`, `meaning`, `tpo`는 각각 JSONB 컬럼에 저장되고 전체 응답은 `rawResponse`에 함께 기록됩니다.

RAG 서버가 꺼져 있거나 타임아웃(30초)이 발생해도 서비스가 중단되지 않도록 아래 흐름으로 복구합니다.

1. 기본 Fallback 피드백 생성 (`feedbackServerVersion: "fallback"`)
2. Fallback 결과도 `FeedbackResult` 테이블에 정상 기록
3. 프론트엔드에 일관된 JSON 스키마로 반환
