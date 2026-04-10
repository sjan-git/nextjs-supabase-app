# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # 개발 서버 시작 (localhost:3000)
npm run build    # 프로덕션 빌드
npm run start    # 프로덕션 서버 시작
npm run lint     # ESLint 실행

# shadcn/ui 컴포넌트 추가
npx shadcn@latest add [component-name]
```

## 환경변수 설정

`.env.local` 파일에 다음 변수가 필요합니다:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
```

## 아키텍처 개요

**Next.js 15 App Router + Supabase** 스타터 킷입니다.

### Supabase 클라이언트 패턴

세 가지 Supabase 클라이언트가 각 환경에 맞게 분리되어 있습니다:

- `lib/supabase/server.ts` — Server Components, Route Handlers, Server Actions에서 사용. 매번 새 인스턴스를 생성해야 함 (전역 변수 금지)
- `lib/supabase/client.ts` — Client Components에서 사용
- `lib/supabase/proxy.ts` — `proxy.ts`(미들웨어)에서 세션 갱신에 사용

### 인증 플로우

- `app/auth/` — 로그인, 회원가입, 비밀번호 찾기/변경, 이메일 확인(`confirm/route.ts`) 등 인증 관련 라우트
- `app/protected/` — 인증이 필요한 페이지들. `proxy.ts`에서 미들웨어가 세션을 검증함
- `proxy.ts` — Next.js 미들웨어 역할. 정적 파일을 제외한 모든 경로에서 세션을 갱신함

### 컴포넌트 구조

- `components/ui/` — shadcn/ui 기반 기본 UI 컴포넌트 (비즈니스 로직 없음)
- `components/` 루트 — 인증 폼, 버튼 등 비즈니스 컴포넌트
- `lib/utils.ts` — `cn()` 유틸리티 함수 및 `hasEnvVars` 등 공통 유틸리티

## 코딩 컨벤션

### Server vs Client Components

- **기본값은 Server Component**. `'use client'`는 상태/이벤트 핸들러가 필요한 경우에만 추가
- Server Component에서 데이터 패칭, Client Component는 상호작용 담당으로 경계를 명확히 분리

### 스타일링

- **TailwindCSS 유틸리티 클래스만 사용** — 인라인 스타일, CSS 모듈 금지
- 클래스 조합 시 반드시 `cn()` 함수 사용 (`import { cn } from '@/lib/utils'`)
- **시맨틱 색상 변수 사용** (`bg-background`, `text-foreground`, `text-muted-foreground` 등) — 하드코딩된 색상(`bg-white`, `text-gray-900`) 금지
- 반응형은 모바일 우선(mobile-first) 접근법

### 파일/폴더 네이밍

- 파일명: `kebab-case` (예: `user-profile.tsx`)
- 컴포넌트 함수명: `PascalCase`
- 폴더명: `kebab-case` 소문자
- Import는 항상 `@/` 경로 별칭 사용 (상대 경로 금지)

### 컴포넌트 작성

- Props에 TypeScript interface 명시적으로 정의
- 파일 크기 300줄 이하 유지
- Page 컴포넌트는 `export default`, 나머지는 named export 사용
- `ui/` 컴포넌트는 순수 UI만, 비즈니스 로직 금지

## 문서

`docs/` 폴더에 상세 가이드가 있습니다:
- `docs/component-patterns.md` — 컴포넌트 패턴 (컴포지션, 제네릭, 메모이제이션 등)
- `docs/styling-guide.md` — TailwindCSS + shadcn/ui 스타일링 규칙
- `docs/project-structure.md` — 폴더 구조 및 네이밍 컨벤션 상세
- `docs/forms-react-hook-form.md` — 폼 처리 가이드
- `docs/nextjs-15.md` — Next.js 15 관련 가이드
