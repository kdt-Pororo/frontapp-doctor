# 🩺 NESTEP 임신·출산 통합 케어 플랫폼 - 의료진 웹 Frontend

**임신·출산 통합 케어 서비스 NESTEP**의 의료진용 웹 프론트엔드입니다.
면허 인증을 거친 의료진이 담당 산모와 연결해 검진 기록 작성 · 정정, AI 위험도 확인, 방문 일정 관리, 공유 기록 열람을 할 수 있습니다.

<br>

## ✨ 주요 기능

### 🔑 가입 · 인증
| 기능 | 설명 |
|---|---|
| **의료진 소셜 로그인** | 일반 회원과 분리된 의료진 전용 로그인 |
| **의료진 정보 입력** | 직종 · 면허번호 등 기본 정보 입력 |
| **면허증 제출** | 면허증 이미지 업로드, 제출 전 미리보기 |
| **검토 상태 확인** | 관리자 검토 대기 · 승인 · 반려(사유) 확인, 재제출 |

### 👩 산모 관리
| 기능 | 설명 |
|---|---|
| **대시보드** | 담당 산모, 새 연결 요청, 오늘의 방문 일정, 최근 검진 기록 요약 |
| **산모 연결** | 산모에게 연결 요청 · 연결 및 관리 상태 확인 |
| **산모 상세** | 산모 기본 정보 · 연락처 · 증상 기록 조회 |
| **방문 일정** | 산모 방문 일정 등록 · 관리 (산모 알림 연동) |

### 📋 검진 기록
| 기능 | 설명 |
|---|---|
| **검진 기록 작성** | 혈압 · 체중 · 키 · 임신 이력 · 흡연 이력 등 입력, 의료진 메모 |
| **기록 정정 · 이력** | 기록 수정 시 버전별 변경 이력 비교 |
| **AI 위험도 확인** | 입력값 기반 위험 분석 결과, 위험도 변화 이력 |
| **공유 기록 열람** | 산모가 열람을 허락한 검진 기록 · 이력 조회 |

<br>

## 🧰 기술 스택

| 구분 | 기술 |
|---|---|
| **Language** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Framework** | ![Next.js](https://img.shields.io/badge/Next.js_16_(App_Router)-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black) |
| **Styling** | ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=flat-square&logo=shadcnui&logoColor=white) |
| **Server State** | ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) |
| **Client State** | ![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square) |
| **Form** | ![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white) |
| **Dev Tools** | ESLint, Prettier |

<br>

## 🏗️ 시스템 구조

```
┌──────────────────────────────┐
│        브라우저 (의료진)      │
└──────────────┬───────────────┘
               ▼
     ┌───────────────────┐
     │  Next.js Doctor   │
     │  (localhost:3001) │
     └─────────┬─────────┘
               │  REST API (/doctors/auth, /doctors/auth/workspace)
               ▼
     ┌───────────────────┐
     │  FastAPI Backend  │──── AI 위험도 예측
     │  (localhost:10000)│──── AWS S3 (면허증 이미지)
     └───────────────────┘
```

**레이어 구조**: `page.tsx` → `_components` → `lib` → `api`
위험도 · 방문 일정 등 화면 공통 계산은 `lib`에 모아 둡니다.

<br>

## 📁 프로젝트 구조

```
frontapp_doctor/
├── app/
│   ├── (auth)/                 # 로그인 · 온보딩(정보 입력 · 면허 제출 · 미리보기) · 검토 상태
│   └── (protected)/            # 대시보드 · 담당 산모 · 공유 기록 · 마이페이지
├── api/
│   ├── auth/                   # 의료진 인증 API
│   └── doctor/                 # 산모 · 검진 기록 · 위험도 · 일정 API
├── components/doctor/          # 의료진 화면 공통 컴포넌트 (레이아웃 · 산모 메뉴 · 예측 안내)
├── lib/                        # 위험도 · 방문 일정 · 공통 유틸
├── types/                      # 타입 정의
├── styles/                     # 폰트 · 테마
└── public/                     # 정적 파일
```

<br>

## 🔄 의료진 이용 흐름

```
소셜 로그인 → 의료진 정보 입력 → 면허증 업로드 → 관리자 검토(승인)
      → 산모 연결 요청 → 산모 수락 → 검진 기록 작성 · 위험도 확인 · 방문 일정 관리
```

- 면허 검토가 승인되기 전에는 `/verification`에서 진행 상태만 확인할 수 있고, 반려되면 사유를 확인해 다시 제출합니다.
- 산모의 검진 기록은 **산모가 동의한 범위 안에서만** 열람할 수 있습니다.
- 관리가 종료된 임신은 읽기 전용으로 표시됩니다.

<br>

## 🧠 AI 위험도 확인

검진 기록을 저장하면 백엔드의 AI 모델이 산모의 위험도를 예측하고, 의료진 화면에서 결과를 확인합니다.

| 화면 | 설명 |
|---|---|
| **입력값 · 위험 분석** | 예측에 사용된 검진 입력값과 위험도 결과 |
| **기록과 예측 연결** | 어떤 검진 기록 버전으로 예측했는지 표시 |
| **위험도 변화 이력** | 검진 회차별 위험도 추이 |
| **이 버전의 예측 · 검토 내용** | 기록 정정 시 버전별 예측 결과 비교 |

> ⚠️ AI 예측 결과는 참고용이며 의학적 진단을 대체하지 않습니다.

<br>

## 🗺️ 화면 구성

| 경로 | 설명 |
|---|---|
| `/login` | 로그인 |
| `/onboarding`, `/onboarding/license`, `/onboarding/preview` | 의료진 정보 입력 · 면허증 업로드 · 제출 전 확인 |
| `/verification` | 면허 검토 상태 |
| `/dashboard` | 대시보드 |
| `/patients`, `/patients/connect` | 담당 산모 목록 · 연결 요청 |
| `/patients/[pregnancyId]` | 산모 상세 |
| `/patients/[pregnancyId]/records` | 검진 기록 목록 · 작성(`/new`) · 수정(`/edit`) · 이력(`/history`) |
| `/patients/[pregnancyId]/risks` | 위험도 분석 · 변화 이력 |
| `/patients/[pregnancyId]/appointments` | 방문 일정 |
| `/directory`, `/directory/[pregnancyId]/records` | 공유받은 검진 기록 열람 · 이력 |
| `/my` | 마이페이지 |

<br>

## 🚀 시작하기

### 1. 사전 준비
- [Node.js](https://nodejs.org/) 20 이상
- 실행 중인 [backapp](https://github.com/kdt-Pororo/backapp) 서버 (기본 `http://localhost:10000`)

### 2. 저장소 클론
```bash
git clone https://github.com/kdt-Pororo/frontapp-doctor.git
cd frontapp-doctor
```

### 3. 패키지 설치
```bash
npm install
```

### 4. 환경 변수 설정
`.env.example`을 복사해 `.env.local`을 만들고 값을 채웁니다.
```bash
cp .env.example .env.local
```

| 구분 | 주요 변수 |
|---|---|
| Backend | `NEXT_PUBLIC_BACKEND_URL` (예: `http://localhost:10000`) |
| 산모 웹 | `NEXT_PUBLIC_USER_WEB_URL` (기본 `http://localhost:3000`) |

> 🔒 `.env.local`은 절대 커밋하지 마세요.

### 5. 개발 서버 실행
backapp의 `DOCTOR_FRONTEND_URL` 기본값에 맞춰 **3001 포트**로 실행합니다.
```bash
npm run dev -- -p 3001
```

접속: http://localhost:3001

### 6. (선택) 프로덕션 빌드
```bash
npm run build
npm run start -- -p 3001
```

<br>

## 🧪 테스트

```bash
npm run lint
```

ESLint로 코드 규칙을 검사합니다. 의료진 기능의 API 테스트는 backapp의 `tests/test_doctor_*.py`에 있습니다.

<br>

## 📚 관련 문서

| 문서 | 내용 |
|---|---|
| [backapp README](https://github.com/kdt-Pororo/backapp#readme) | 백엔드 API · AI 위험도 모델 |
| [DOCTOR_VERIFICATION.md](https://github.com/kdt-Pororo/backapp/blob/main/DOCTOR_VERIFICATION.md) | 의료진 가입 · 면허 검토 |
| [DOCTOR_PATIENT_REQUESTS.md](https://github.com/kdt-Pororo/backapp/blob/main/DOCTOR_PATIENT_REQUESTS.md) | 의료진 · 산모 연결 요청 |
| [DOCTOR_RECORD_ACCESS.md](https://github.com/kdt-Pororo/backapp/blob/main/DOCTOR_RECORD_ACCESS.md) | 의료진 산모 조회 · 검진 기록 열람 |
| [DOCTOR_RECORD_RISK_FOUNDATION.md](https://github.com/kdt-Pororo/backapp/blob/main/DOCTOR_RECORD_RISK_FOUNDATION.md) | 검진 입력과 위험도 모델 |
| [DOCTOR_RECORD_REVISIONS.md](https://github.com/kdt-Pororo/backapp/blob/main/DOCTOR_RECORD_REVISIONS.md) | 검진 기록 정정 · 수정 이력 |
| [DOCTOR_APPOINTMENTS.md](https://github.com/kdt-Pororo/backapp/blob/main/DOCTOR_APPOINTMENTS.md) | 의료진 방문 일정 |
| [DOCTOR_SHARED_CONTEXT.md](https://github.com/kdt-Pororo/backapp/blob/main/DOCTOR_SHARED_CONTEXT.md) | 산모 증상 · 보호자 연락처 조회 |

<br>

## 🔗 관련 저장소

| 저장소 | 설명 |
|---|---|
| [backapp](https://github.com/kdt-Pororo/backapp) | FastAPI 백엔드 · AI 모델 |
| [frontapp](https://github.com/kdt-Pororo/frontapp) | 산모 · 보호자 웹 |
| [frontapp-doctor](https://github.com/kdt-Pororo/frontapp-doctor) | 의료진 웹 (현재 저장소) |
| [frontapp-admin](https://github.com/kdt-Pororo/frontapp-admin) | 관리자 웹 |
| [mobileapp](https://github.com/kdt-Pororo/mobileapp) | 산모 · 보호자 모바일 앱 |

<br>

## 👥 Team

| 이름 | 역할 | GitHub |
|---|---|---|
| **오승현** | **백엔드** — 회원 · 소셜 로그인(OAuth/JWT), 임신 정보 · 홈 화면, 캘린더, 산전 검진 기록, 임신 종료 처리, 산모 건강 위험도 예측 모델<br>**산모 웹** — 임신 등록 · 상세 화면, 온보딩, 마이페이지, 커뮤니티 화면, 베이비샵 상세 · 주문 화면<br>**의료진 웹** — 산모 관리 종료 처리, 예측 결과 안내 · 산모 메뉴 개선<br>**모바일** — 로그인 · 회원, 마이페이지, 임신 정보, 캘린더, 커뮤니티 화면, 앱 공통 레이아웃  | [@shoh03](https://github.com/shoh03) |
| **오준승** | **백엔드** — 병원 지도, 의료진 가입 · 로그인, 산모 연결 요청, 검진 기록 작성 · 열람 · 수정 이력, 방문 일정 · 알림, 조산 예측 모델, 위험도 예측 연동<br>**산모 웹** — 임신 상세 화면, 병원 찾기(지도), 마이페이지, 의료진 연결 화면<br>**의료진 웹** — 의료진 웹 전반 (온보딩 · 면허 제출, 대시보드, 산모 연결 · 상세, 검진 기록 작성 · 정정, 위험도, 방문 일정, 공유 기록 열람)<br>**관리자 웹** — 관리자 앱 초기 구성, 의료진 신청 검토 화면, 진료기록 접근 감사 화면<br>**모바일** — 병원 찾기(지도), 알림, 마이페이지 | [@jin05103-prog](https://github.com/jin05103-prog) |
| **박지호** | **백엔드** — 커뮤니티(게시글 · 댓글 · 신고), 관리자 페이지 · 계정, 면허증 위조 판별 AI 및 해당 AI 연동<br>**산모 웹** — 커뮤니티 (피드 · 게시글 · 댓글)<br>**관리자 웹** — 관리자 화면 전반 (레이아웃 · 대시보드 · 회원 · 신고 · 병원 · 베이비샵), 의료진 검토 · AI 위조 분석 화면<br>**모바일** — 커뮤니티 (게시글 · 작성 · 수정) | [@Bucheo](https://github.com/Bucheo) |
| **이시우** | **백엔드** — 메인 페이지, 증상 기록<br>**산모 웹** — 메인 페이지, 증상 기록 화면<br>**모바일** — 증상 기록, 하단 내비게이션 | [@2-si-u](https://github.com/2-si-u) |  
| **이예나** | **백엔드** — 베이비샵, 정부 지원 정책 수집<br>**산모 웹** — 베이비샵, 임신 가이드 · 지원 정책 화면<br>**모바일** — 베이비샵, 임신 가이드 · 지원 정책 | [@LEE0202020](https://github.com/LEE0202020) |

---

<p align="center">© 2026 kdt-Pororo. All rights reserved.</p>
