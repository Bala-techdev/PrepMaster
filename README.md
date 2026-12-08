# PrepMaster

PrepMaster is a full-stack, gamified software-engineering preparation platform. It combines a structured DSA/OOP/system-design curriculum, daily plans and streaks, XP and achievements, timed mock interviews, a coding arena, a community space, leaderboards, an ATS resume scanner, skill-gap analysis, and a persistent notification inbox.

All statistics, rankings, achievements, and notifications are calculated and stored by the Spring Boot backend. The React client never supplies XP, ranks, scores, or notification state.

## Feature Overview

### Core learning

- Modern, responsive dashboard and workspace
- Personalized daily learning plans with task completion
- DSA practice, Java/OOP modules, database/SQL content, system design, and technical fundamentals
- Learning progress, XP, levels, streaks, and activity history
- Progress analytics and interview-preparation metrics

### Mock interviews (Phase 5)

- Five interview categories with Easy/Medium/Hard difficulty
- Server-timed sessions (default 45 minutes, configurable from 5 to 180 minutes)
- Five-question snapshot per session, so later question changes never alter an existing session
- Autosaved text/code answers with optional Monaco drafts (answers are stored as text and are never executed)
- Optional focus monitoring: only browser visibility/blur events, only after explicit consent
- Session lifecycle: `IN_PROGRESS`, `COMPLETED`, `EXPIRED`, `CANCELLED`
- Results computed by the backend: completion percentage, measured vs estimated time, focus-loss count, and feedback
- Interview history and performance overview

### Community and engagement (Phase 6)

- Community discussions with allowlisted topics, search, sorting, likes, comments, and ownership-checked edits/deletes
- Weekly, monthly, and all-time leaderboards for XP, activity, and streaks
- Backend-calculated achievements with idempotent awarding
- Persistent in-app notifications with unread counts, filters, mark-read, and mark-all-read
- Per-type notification preferences and an optional daily practice reminder (generated lazily in-app)

### Accounts, security, and extras

- JWT access tokens plus rotating refresh tokens
- Email verification and password reset flows
- Google OAuth callback support (disabled unless configured)
- Login history, security settings, and login-risk throttling
- ATS resume scanner with history and monthly scan limits
- Skill-gap analysis
- DSA Arena with saved submissions

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, Monaco Editor, CSS |
| Backend | Java 21, Spring Boot 4, Spring Security, Spring Data JPA |
| Database | MySQL 8 (development/production); H2 in MySQL mode (tests only) |
| Migrations | Flyway (versioned, additive migrations) |
| Authentication | JWT (HS256), refresh tokens, optional Google OAuth2 |
| Testing | JUnit, Spring Boot Test, MockMvc, H2 |
| Build | Maven Wrapper, npm |

## Repository Layout

```text
PrepMaster/
├── Backend/
│   ├── .idea/                                  # local IntelliJ files (ignored)
│   └── codingPlatfom/codingPlatfom/            # Spring Boot module
│       ├── src/main/java/com/prepMaster/codingPlatfom/
│       │   ├── config/                         # JWT, OAuth, app configuration
│       │   ├── controller/                     # REST controllers
│       │   ├── dto/                            # request/response records
│       │   ├── entity/                         # JPA entities and enums
│       │   ├── repository/                     # Spring Data repositories
│       │   ├── security/                       # SecurityConfig, JWT filter
│       │   └── service/                        # business rules
│       ├── src/main/resources/
│       │   ├── application.properties          # local runtime configuration
│       │   └── db/migration/                   # Flyway V1–V9
│       └── src/test/                           # H2-backed test suite
├── Frontend/PrepMasterApp/                     # React + Vite application
│   ├── src/api/                                # backend service clients
│   ├── src/pages/                              # route pages
│   └── .env.development                        # VITE_API_BASE_URL
└── README.md
```

## Prerequisites

- Java 21
- Node.js 20+ and npm
- MySQL 8
- Git

Redis is optional. The application defaults to in-memory security/leaderboard fallbacks unless `AUTH_REDIS_ENABLED=true` is set.

## Local Setup

### 1. Create the MySQL database

```sql
CREATE DATABASE IF NOT EXISTS prepmaster
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

Flyway creates and upgrades all tables automatically. Do not edit migrations that have already been applied.

### 2. Configure the backend

Runtime configuration lives in
`Backend/codingPlatfom/codingPlatfom/src/main/resources/application.properties`.

| Variable | Default | Purpose |
|---|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/prepmaster?...` | JDBC URL |
| `DB_USERNAME` | `root` | MySQL user |
| `DB_PASSWORD` | local development value | MySQL password |
| `JWT_SECRET` | local development value | HMAC key, **must be at least 32 bytes** |
| `JWT_EXPIRATION_SECONDS` | `900` | Access-token lifetime |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | placeholders | Google OAuth credentials |
| `GOOGLE_AUTH_ENABLED` | `false` | Enables Google login |
| `REDIS_URL` | `redis://localhost:6379` | Redis connection |
| `AUTH_REDIS_ENABLED` | `false` | Uses Redis for login-risk storage |
| `ATS_STORAGE_DIR` | `data/resumes` | Resume file storage |
| `ATS_FREE_SCANS_PER_MONTH` | `2` | Free scan quota |
| `ATS_PREMIUM_SCANS_PER_MONTH` | `100` | Premium scan quota |

The committed defaults target a local developer machine. Override `DB_*` and `JWT_SECRET` through environment variables for any shared or deployed environment.

PowerShell example:

```powershell
$env:DB_URL = 'jdbc:mysql://localhost:3306/prepmaster?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC&characterEncoding=UTF-8'
$env:DB_USERNAME = 'root'
$env:DB_PASSWORD = 'your-mysql-password'
$env:JWT_SECRET = 'replace-with-a-random-secret-at-least-32-bytes'
```

### 3. Run the backend

```powershell
cd Backend\codingPlatfom\codingPlatfom
.\mvnw.cmd spring-boot:run
```

The API starts at `http://localhost:8080`. Verify it with:

```powershell
Invoke-RestMethod http://localhost:8080/api/health
```

Expected response: `status = UP`.

On startup Flyway applies migrations `V1`–`V9`, then Hibernate validates the schema (`spring.jpa.hibernate.ddl-auto=validate`).

### 4. Run the frontend

```powershell
cd Frontend\PrepMasterApp
npm install
npm run dev -- --port 5180 --strictPort
```

Open `http://localhost:5180`.

The API base URL comes from `.env.development`:

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api
```

CORS allows `http://localhost:5173` and `http://localhost:5180`.

## Mock Interview Rules

| Rule | Behavior |
|---|---|
| Categories | `DATA_STRUCTURES_AND_ALGORITHMS`, `JAVA_AND_OOP`, `DATABASE_AND_SQL`, `SYSTEM_DESIGN`, `TECHNICAL_FUNDAMENTALS` |
| Difficulties | `EASY`, `MEDIUM`, `HARD` |
| Duration | Default 45 minutes; allowed 5–180 minutes |
| Questions | Exactly five questions snapshotted when the session starts |
| Timing | Remaining time and expiry are calculated from server timestamps |
| Answers | Text and optional code draft per question; drafts are never executed |
| Focus monitoring | Opt-in only; records tab visibility/blur events, no keystroke or content capture |
| Completion | Backend marks the session complete and stores one immutable result |
| Scoring | `score = completionPercentage = answered / assigned × 100` |
| Estimated time | Easy 8 min, Medium 12 min, Hard 18 min per question |
| Feedback | ≥80% strong coverage, ≥50% solid progress, otherwise a focused follow-up recommendation |

A user can have only one active interview session at a time. Expired sessions are closed lazily when their deadline has passed.

Frontend routes:

- `/mock-interview` — category/difficulty selection and session start
- `/mock-interview/sessions/:sessionId` — timed interview workspace
- `/mock-interview/results/:sessionId` — backend-calculated result
- `/mock-interview/history` — paginated history and performance summary

## Community Rules

- Topics are allowlisted: `DSA`, `Java OOP`, `System Design`, `Interview Preparation`, `General`
- Titles, bodies, and comments are validated for length and sanitized as plain text
- Only the author can edit or delete a post/comment
- Likes are unique per user and post
- In-memory sliding-window limits: **5 posts per 10 minutes** and **20 comments per 10 minutes** per user
- Public payloads include username/display name/avatar only; email and other private data are never returned

Frontend routes: `/community`, `/community/:discussionId`.

## Leaderboard Rules

- `WEEKLY`: rolling 7 days (today plus the previous 6 days, UTC)
- `MONTHLY`: rolling 30 days (today plus the previous 29 days, UTC)
- `ALL_TIME`: all recorded history
- Metrics:
  - `XP` — XP earned in the selected period (or total for all-time)
  - `ACTIVITY` — completed tasks in the selected period (or total for all-time)
  - `STREAK` — current streak from the user's streak record
- Only `ACTIVE` accounts are ranked.
- Ties break deterministically by: metric value desc → XP desc → completed tasks desc → username asc → user ID asc.
- The client sends only period, metric, page, and size; it cannot submit values or ranks.

Frontend route: `/leaderboard`.

## Achievements

Progress and earned state are always computed by the backend. Awarding is idempotent.

| Code | Name | Requirement |
|---|---|---|
| `FIRST_TASK` | First step | Complete 1 daily-plan task |
| `STREAK_7` | Seven-day streak | Reach a 7-day streak |
| `STREAK_30` | Thirty-day streak | Reach a 30-day streak |
| `XP_500` | Five hundred XP | Earn 500 total XP |
| `XP_1000` | Thousand XP club | Earn 1,000 total XP |
| `CATEGORY_EXPLORER` | Category explorer | Complete tasks in at least 2 categories |
| `CONSISTENT_LEARNER` | Consistent learner | Record activity on 10 different days |
| `DSA_100` | Century of questions | Solve 100 DSA practice questions |
| `MOCK_FIRST` | First mock interview | Complete 1 mock interview |
| `MOCK_10` | Ten mock interviews | Complete 10 mock interviews |
| `FIRST_CODE_SUBMISSION` | First Problem Solved | Pass 1 coding-arena problem |
| `CODE_100` | 100 Problems Solved | Pass 100 distinct coding-arena problems |

Frontend route: `/achievements` (earned and locked sections with live progress).

## Notifications

Notifications are persisted per user with read/unread state and pagination.

| Type | Trigger / preference |
|---|---|
| `TASK_COMPLETED` | Daily-plan task completed (`notificationTasks`) |
| `ACHIEVEMENT_UNLOCKED` | Achievement earned (`notificationAchievements`) |
| `STREAK` | Streak milestone (`notificationStreaks`) |
| `COMMUNITY_ACTIVITY` | Likes/comments on the user's content (`notificationCommunity`) |
| `MOCK_INTERVIEW_RESULT` | Interview completed (`notificationMockInterviews`) |
| `REMINDER` | Daily practice reminder after the configured time (`notificationReminders`) |
| `SYSTEM` | Internal system messages |

- `notificationInAppEnabled` is the master switch.
- `(user_id, dedupe_key)` is unique, so milestone/reminder notifications are created idempotently.
- Daily reminders are generated lazily when the inbox or unread count is read; no scheduler or external provider is required.
- The legacy `emailNotifications` preference is stored for compatibility, but this project sends no email or push notifications.

Frontend route: `/notifications`. Preferences are edited under `/settings`.

## API Reference

All endpoints are under `/api`. Except for the public auth endpoints and `/api/health`, requests require `Authorization: Bearer <accessToken>`.

### Authentication and account

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Register and receive tokens |
| `POST` | `/auth/login` | Sign in |
| `POST` | `/auth/refresh` | Rotate refresh token |
| `POST` | `/auth/logout` | Revoke refresh token |
| `POST` | `/auth/verify-email` | Verify email token |
| `POST` | `/auth/resend-verification` | Resend verification |
| `POST` | `/auth/forgot-password` | Request reset token |
| `POST` | `/auth/reset-password` | Reset password |
| `GET` | `/health` | Public liveness check |

### Mock interviews

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/mock-interviews/categories` | Category options |
| `GET` | `/mock-interviews/difficulties` | Difficulty options |
| `GET` | `/mock-interviews/templates` | User's templates |
| `POST` | `/mock-interviews/templates` | Create template |
| `GET` | `/mock-interviews/sessions/active` | Current active session (204 if none) |
| `POST` | `/mock-interviews/sessions` | Start a session |
| `GET` | `/mock-interviews/sessions/{id}` | Load session and saved answers |
| `PUT` | `/mock-interviews/sessions/{id}/questions/{questionId}/answer` | Autosave answer |
| `POST` | `/mock-interviews/sessions/{id}/focus-consent` | Record opt-in/opt-out |
| `POST` | `/mock-interviews/sessions/{id}/focus-events` | Record visibility/blur event |
| `POST` | `/mock-interviews/sessions/{id}/complete` | Complete and score |
| `POST` | `/mock-interviews/sessions/{id}/cancel` | Cancel |
| `GET` | `/mock-interviews/sessions/{id}/result` | Stored result |
| `GET` | `/mock-interviews/history` | Paginated history |
| `GET` | `/mock-interviews/performance` | Aggregate performance |

### Community

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/community/topics` | Allowed topics |
| `GET` | `/community/posts` | Paginated list (`page`, `size`, `search`, `topic`, `sort`) |
| `GET` | `/community/posts/{id}` | Post detail |
| `POST` | `/community/posts` | Create post |
| `PUT` | `/community/posts/{id}` | Update own post |
| `DELETE` | `/community/posts/{id}` | Delete own post |
| `POST` | `/community/posts/{id}/like` | Toggle like |
| `GET` | `/community/posts/{id}/comments` | List comments |
| `POST` | `/community/posts/{id}/comments` | Add comment |
| `PUT` | `/community/comments/{id}` | Update own comment |
| `DELETE` | `/community/comments/{id}` | Delete own comment |
| `GET` | `/community/activity` | Current user's community activity |

### Leaderboard, achievements, notifications

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/leaderboard?period=WEEKLY&metric=XP&page=0&size=10` | Ranked board |
| `GET` | `/achievements` | Overview with progress and earned state |
| `GET` | `/notifications?page=0&size=20&unreadOnly=false` | Paginated inbox |
| `GET` | `/notifications/unread-count` | Unread badge count |
| `POST` | `/notifications/{id}/read` | Mark one read |
| `POST` | `/notifications/read-all` | Mark all read |

## Security and Privacy

- JWT access tokens and rotating refresh tokens; passwords are hashed with BCrypt.
- All user-owned resources (sessions, answers, posts, comments, notifications, scans, plans) are scoped to the authenticated user ID.
- Request DTOs use Jakarta Bean Validation; invalid input returns structured errors.
- Login-risk throttling is applied; community writes use per-user rate limits.
- CORS is restricted to the local frontend origins.
- Community and leaderboard payloads omit email addresses and other private fields.
- Resume files and ATS results are isolated per user; interview code drafts are stored as text and never executed.
- Actuator endpoints are not exposed.

## Testing

Backend (H2 in MySQL compatibility mode, same Flyway migrations):

```powershell
cd Backend\codingPlatfom\codingPlatfom
.\mvnw.cmd test
```

Frontend production build:

```powershell
cd Frontend\PrepMasterApp
npm run build
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Access denied for user ... (using password: NO)` | `DB_PASSWORD` is missing. Set it in the environment or in `application.properties`. |
| `app.jwt.secret must be at least 32 bytes` | Set `JWT_SECRET` to at least 32 bytes. |
| Flyway validation/checksum error | Do not edit applied migrations. Add a new `V10__...sql` instead. |
| Frontend requests blocked by CORS | Run the frontend on port `5173` or `5180`, or add the origin to `SecurityConfig`. |
| Port 8080 already in use | Stop the other process or set `server.port` for the backend and update `VITE_API_BASE_URL`. |

## Roadmap

- [x] Authentication, JWT, refresh tokens, email verification, password reset
- [x] DSA, OOP, system-design, and technical learning content
- [x] Daily plans, task completion, streaks, XP, and progress analytics
- [x] Mock interviews with server-side timing and results
- [x] Community, leaderboards, achievements, and notifications
- [x] ATS resume scanner, skill-gap analysis, and coding arena
- [ ] Production deployment and observability
- [ ] Shared rate-limit/leaderboard cache for multi-instance deployments
- [ ] Explore a future mobile application

## Developer

**Bala S**

Computer Science and Engineering Student

GitHub: <https://github.com/Bala-techdev>

## Project Status

Active development. Phases 1–6 and the newer interview/security/ATS/arena features are implemented and verified by the backend test suite and frontend production build.
