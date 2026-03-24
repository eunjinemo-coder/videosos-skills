---
name: deploy-check
description: 프로덕션 배포 전 필수 체크리스트 실행. TypeScript 검사 → 보안 검토 → 빌드 테스트 → 환경변수 검증 순서로 실행.
---

# Deploy Check

## 이 skill이 하는 일

프로덕션 배포 전에 반드시 통과해야 할 검사들을 순서대로 실행한다.
videosos 프로젝트(Next.js + Supabase + AI 파이프라인) 특화 체크리스트.

## 실행 절차

### Step 1: TypeScript 타입 검사

```bash
npx tsc --noEmit 2>&1
```

오류가 있으면 **여기서 중단**. 빌드 전에 타입 오류를 모두 수정한다.

### Step 2: 보안 - 하드코딩된 시크릿 검사

```bash
# API 키 패턴 검색
grep -rn "sk-\|eyJ\|SUPABASE_SERVICE_ROLE\|FAL_KEY\|KIE_API\|OPENAI_API_KEY" \
  src/ --include="*.ts" --include="*.tsx" | \
  grep -v "process.env\|\.env\|example\|placeholder\|comment"
```

결과가 있으면 **즉시 중단** - 시크릿이 소스코드에 노출되어 있음.

```bash
# NEXT_PUBLIC_ 에 service role key가 있는지 확인
grep -rn "NEXT_PUBLIC_SUPABASE_SERVICE_ROLE\|NEXT_PUBLIC_.*SECRET\|NEXT_PUBLIC_.*PRIVATE" \
  src/ .env* --include="*.ts" --include="*.tsx" 2>/dev/null
```

### Step 3: 환경변수 검증

```bash
# .env.local 또는 .env.production 확인
cat .env.local 2>/dev/null || cat .env.production 2>/dev/null
```

필수 환경변수 체크리스트:
- [ ] `NEXT_PUBLIC_SUPABASE_URL` — https://xxx.supabase.co 형식
- [ ] `NEXT_PUBLIC_SUPABASE_ANON_KEY` — eyJ... (공개 가능)
- [ ] `SUPABASE_SERVICE_ROLE_KEY` — eyJ... (서버 전용, NEXT_PUBLIC_ 아님)
- [ ] `OPENAI_API_KEY` — sk-...
- [ ] `LOCAL_ASSET_ROOT` — 절대 경로 (배포 환경에 맞는지 확인)
- [ ] `FAL_KEY` 또는 `KIE_API_KEY` — I2V 파이프라인용

### Step 4: 빌드 테스트

```bash
npm run build 2>&1
```

빌드 실패 시 오류 메시지를 분석하고 수정. 경고(Warning)는 허용하나 오류(Error)는 불가.

### Step 5: 핵심 파일 크기 검사

```bash
# 800줄 초과 파일 확인 (리팩토링 필요 신호)
find src/ -name "*.ts" -o -name "*.tsx" | \
  xargs wc -l 2>/dev/null | sort -rn | head -10
```

### Step 6: RLS 활성화 확인

Supabase 대시보드 또는 SQL 실행:
```sql
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;
```

모든 테이블의 `rowsecurity = true` 여야 함.

### Step 7: 배포 환경 최종 확인

```bash
# package.json scripts 확인
cat package.json | grep -A5 '"scripts"'
```

- [ ] `npm run build` 가 성공적으로 완료됨
- [ ] `next.config.ts` 에 프로덕션 환경 설정이 적용되어 있는지 확인
- [ ] `/api/health` 엔드포인트가 존재하는지 확인 (`src/app/api/health/route.ts`)

## 통과 기준

| 항목 | 기준 |
|------|------|
| TypeScript | 오류 0개 |
| 하드코딩 시크릿 | 0건 |
| 필수 환경변수 | 모두 설정됨 |
| 빌드 | 성공 |
| RLS | 모든 테이블 활성화 |

## 실패 시 대응

- TypeScript 오류 → `build-error-resolver` 에이전트 호출
- 보안 문제 → `security-reviewer` 에이전트 호출 후 즉시 시크릿 교체
- 빌드 실패 → `build-error-resolver` 에이전트 호출
- RLS 미활성화 → `supabase-specialist` 에이전트 호출
