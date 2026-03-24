---
name: supabase-migrate
description: Supabase 마이그레이션 파일을 올바른 파일명과 구조로 생성. 새 컬럼/테이블/RLS 정책 추가 시 호출.
---

# Supabase Migration Generator

## 이 skill이 하는 일

Supabase 마이그레이션 파일을 프로젝트 규칙에 맞는 파일명과 내용 구조로 생성한다.
잘못된 파일명, 빠진 `IF NOT EXISTS`, 되돌릴 수 없는 마이그레이션을 방지한다.

## 실행 절차

### Step 1: 기존 마이그레이션 확인

```bash
ls migrations/ | sort
```

파일명 패턴 확인: `YYYYMMDD_description.sql`

### Step 2: 오늘 날짜로 파일명 결정

형식: `migrations/YYYYMMDD_<설명>.sql`
- 설명은 소문자 snake_case
- 예: `20260316_add_scene_storage_provider.sql`
- 같은 날 두 번째 파일: `20260316b_add_projects_index.sql`

### Step 3: 마이그레이션 파일 생성

다음 구조로 작성:

```sql
-- migrations/YYYYMMDD_description.sql
-- 목적: 한 줄 설명
-- 영향 테이블: scenes, projects 등

-- ── 컬럼 추가 (non-breaking) ──────────────────────────────
ALTER TABLE <table> ADD COLUMN IF NOT EXISTS <col> <type> DEFAULT <value>;

-- ── 기존 데이터 백필 (필요시) ─────────────────────────────
-- 배치 처리로 락 타임아웃 방지
UPDATE <table> SET <col> = <default> WHERE <col> IS NULL;

-- ── NOT NULL 제약 (백필 완료 후) ─────────────────────────
-- ALTER TABLE <table> ALTER COLUMN <col> SET NOT NULL;  -- 백필 완료 확인 후 주석 해제

-- ── 인덱스 ──────────────────────────────────────────────
CREATE INDEX IF NOT EXISTS idx_<table>_<col> ON <table>(<col>);

-- ── Realtime 활성화 (필요시) ──────────────────────────────
-- ALTER PUBLICATION supabase_realtime ADD TABLE <table>;

-- ── 롤백 (DOWN) ───────────────────────────────────────────
-- ALTER TABLE <table> DROP COLUMN IF EXISTS <col>;
```

### Step 4: supabase_schema.sql 동기화

`supabase_schema.sql` 에도 동일 변경 반영:
```bash
# 파일에서 해당 테이블 CREATE TABLE 블록 찾아서 컬럼 추가
grep -n "CREATE TABLE <table>" supabase_schema.sql
```

### Step 5: src/types.ts 인터페이스 업데이트

```bash
grep -n "interface Scene\|interface Project\|interface AutoJob" src/types.ts
```

TypeScript 인터페이스에 새 필드 추가 (optional `?` 로 하위호환 유지):

```typescript
// src/types.ts
export interface Scene {
  // ... 기존 필드
  new_field?: string; // 새로 추가된 필드 (마이그레이션 YYYYMMDD)
}
```

### Step 6: 검증

```bash
# 파일명 확인
ls migrations/ | sort | tail -3

# SQL 문법 기본 검사
cat migrations/<새파일>.sql
```

## 체크리스트

- [ ] 파일명이 `YYYYMMDD_description.sql` 형식인가
- [ ] 모든 ALTER TABLE에 `IF NOT EXISTS` 또는 `IF EXISTS`가 있는가
- [ ] NOT NULL 추가 전 백필이 완료되었는가
- [ ] `supabase_schema.sql` 도 같이 수정했는가
- [ ] `src/types.ts` 인터페이스에 새 필드가 추가되었는가
- [ ] 롤백(DOWN) 주석이 포함되어 있는가
- [ ] 인덱스가 필요한 외래키/검색 컬럼에 추가되었는가

## 예시

사용자: "scenes 테이블에 `storage_provider` 컬럼 추가해줘"

생성 파일: `migrations/20260316_add_scene_storage_provider.sql`
```sql
-- 목적: scenes 테이블에 storage_provider 컬럼 추가 (local/supabase 구분)
-- 영향 테이블: scenes

ALTER TABLE scenes ADD COLUMN IF NOT EXISTS storage_provider text DEFAULT 'local';

UPDATE scenes SET storage_provider = 'local' WHERE storage_provider IS NULL;

CREATE INDEX IF NOT EXISTS idx_scenes_storage_provider ON scenes(storage_provider);

-- DOWN: ALTER TABLE scenes DROP COLUMN IF EXISTS storage_provider;
```
