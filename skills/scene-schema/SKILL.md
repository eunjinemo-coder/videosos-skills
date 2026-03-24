---
name: scene-schema
description: scenes 테이블에 새 컬럼 추가 시 영향받는 모든 파일을 연쇄 업데이트. src/types.ts, supabase_schema.sql, migration 파일, 관련 쿼리 파일 모두 동기화.
---

# Scene Schema Update

## 이 skill이 하는 일

`scenes` 테이블 스키마 변경이 전파되어야 하는 모든 파일을 빠짐없이 업데이트한다.
한 곳만 수정하고 나머지를 빠뜨리는 실수를 방지한다.

## 실행 절차

### Step 1: 변경 범위 파악

추가할 컬럼 정보를 확인:
- 컬럼명
- 타입 (text, boolean, integer, jsonb, etc.)
- 기본값
- nullable 여부

### Step 2: 영향 파일 목록 확인

```bash
# scenes 컬럼을 직접 참조하는 파일 검색
grep -rn "\.audio_url\|\.image_url\|\.video_url\|\.phase_completed\|\.i2v_selected" \
  src/ --include="*.ts" --include="*.tsx" -l

# SELECT * 또는 scenes 테이블 쿼리 파일
grep -rn "from.*scenes\|\.from('scenes')\|\.from(\"scenes\")" \
  src/ --include="*.ts" --include="*.tsx" -l
```

### Step 3: 파일별 업데이트 순서

#### 3-1. `src/types.ts` — Scene 인터페이스

```bash
grep -n "export interface Scene" src/types.ts
```

기존 패턴을 따라 필드 추가:
```typescript
// Phase workflow fields 섹션 끝에 추가
new_column?: TypeHere; // 설명 (마이그레이션 날짜)
```

규칙:
- 새 컬럼은 항상 `optional (?)`로 추가 (하위 호환)
- jsonb 컬럼은 별도 `interface`로 타입 정의
- 주석에 마이그레이션 날짜 기재

#### 3-2. `supabase_schema.sql` — 전체 스키마 문서

```bash
grep -n "CREATE TABLE scenes\|scenes 테이블" supabase_schema.sql
```

CREATE TABLE 블록 내 적절한 위치에 컬럼 추가.

#### 3-3. `migrations/YYYYMMDD_<설명>.sql` — 실제 마이그레이션

`/supabase-migrate` 스킬을 사용해 파일 생성:
```sql
ALTER TABLE scenes ADD COLUMN IF NOT EXISTS <col> <type> DEFAULT <value>;
```

#### 3-4. 파이프라인 파일 — 읽기/쓰기 로직

```bash
# 파이프라인에서 scenes를 업데이트하는 위치
grep -rn "update.*scenes\|scenes.*update\|\.update(" \
  src/lib/auto/ --include="*.ts" -n
```

새 컬럼이 파이프라인에서 설정되어야 한다면 해당 파일에 추가:
- `src/lib/auto/tts-generator.ts` — audio 관련 컬럼
- `src/lib/auto/image-generator.ts` — image 관련 컬럼
- `src/lib/auto/video-generator.ts` — video 관련 컬럼
- `src/lib/auto/media-syncer.ts` — 동기화 관련 컬럼
- `src/lib/auto/pipeline-manager.ts` — 전체 상태 컬럼

#### 3-5. API 라우트 — 클라이언트에 노출되는 필드

```bash
grep -rn "scenes\|Scene" src/app/api/ --include="*.ts" -l
```

응답에 새 필드를 포함해야 하는 API가 있으면 추가.

#### 3-6. UI 컴포넌트 — 표시 로직

```bash
grep -rn "scene\.\|Scene\b" src/app/ --include="*.tsx" -l | head -10
```

UI에서 새 필드를 표시하거나 조건 분기해야 하면 업데이트.

### Step 4: 변경 후 검증

```bash
# TypeScript 타입 오류 없는지 확인
npx tsc --noEmit 2>&1 | head -30
```

```bash
# 새 컬럼명이 모든 파일에서 일관되게 사용되는지 확인
grep -rn "<새컬럼명>" src/ --include="*.ts" --include="*.tsx"
```

## 업데이트 체크리스트

- [ ] `src/types.ts` — Scene 인터페이스에 optional 필드 추가
- [ ] `supabase_schema.sql` — CREATE TABLE scenes 블록 업데이트
- [ ] `migrations/YYYYMMDD_*.sql` — ALTER TABLE 마이그레이션 파일 생성
- [ ] `src/lib/auto/*.ts` — 해당 파이프라인 단계에서 컬럼 설정
- [ ] `src/app/api/**/*.ts` — 필요시 API 응답에 포함
- [ ] `src/app/**/*.tsx` — 필요시 UI에 반영
- [ ] `npx tsc --noEmit` — 타입 오류 0개

## 예시

사용자: "scenes에 `retry_count` 컬럼 추가해줘 (실패 재시도 횟수)"

업데이트 파일 목록:
1. `src/types.ts` → `retry_count?: number;` 추가
2. `supabase_schema.sql` → `retry_count integer DEFAULT 0,` 추가
3. `migrations/20260316_add_scene_retry_count.sql` 생성
4. `src/lib/auto/pipeline-manager.ts` → 재시도 시 increment 로직 추가
