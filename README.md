# videosos-skills

videosos 프로젝트(Next.js + Supabase + AI 파이프라인) 전용 Claude Code 스킬 플러그인.

## 설치

```bash
claude plugin marketplace add eunjinemo-coder/videosos-skills
claude plugin install videosos-skills@eunjinemo-coder
```

## 포함된 스킬 (4개)

| 스킬 | 설명 |
|------|------|
| `deploy-check` | 프로덕션 배포 전 TypeScript → 보안 → 빌드 → 환경변수 순서로 체크 |
| `pipeline-debug` | Phase1/2/3 AI 파이프라인 장애 진단 및 DB 쿼리로 원인 특정 |
| `scene-schema` | scenes 테이블 컬럼 추가 시 types.ts, migration, API, UI 연쇄 업데이트 |
| `supabase-migrate` | 날짜 기반 마이그레이션 파일 생성 및 schema 동기화 |

## 사용법

Claude Code에서 자연어로 요청하면 자동 활성화됩니다.

직접 호출:
```
/deploy-check
/pipeline-debug
/scene-schema
/supabase-migrate
```
