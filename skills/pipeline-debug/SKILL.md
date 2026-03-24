---
name: pipeline-debug
description: AI 파이프라인 장애 진단. 실패한 씬/단계/API를 DB 조회와 로그 분석으로 추적하고 원인을 특정한다.
---

# Pipeline Debug

## 이 skill이 하는 일

Phase1(TTS+이미지), Phase2(I2V), Phase3(FFmpeg 병합) 파이프라인에서 장애가 발생했을 때
어떤 씬이, 어떤 단계에서, 어떤 API 오류로 실패했는지 빠르게 특정한다.

## 실행 절차

### Step 1: 잡(Job) 상태 파악

```sql
-- 최근 실패한 잡 조회
SELECT id, status, error_message, created_at, updated_at,
       completed_steps, current_phase
FROM auto_jobs
WHERE status IN ('failed', 'running')
ORDER BY updated_at DESC
LIMIT 10;
```

`error_message` 로 1차 오류 유형 분류:
- `API 사용량 한도` → 429/Rate Limit
- `API 키가 올바르지 않거나` → 401/403 인증 오류
- `네트워크 연결` → ENOTFOUND/fetch failed
- `요청 시간이 초과` → Timeout
- `파일을 찾을 수 없습니다` → LOCAL_ASSET_ROOT 경로 문제
- `알 수 없는 오류` → 상세 로그 필요

### Step 2: 실패 씬 목록 조회

```sql
-- 특정 잡의 실패 씬 조회
SELECT id, scene_order, status, error_message,
       phase_completed, audio_url, image_url, video_url,
       audio_quality_status
FROM scenes
WHERE project_id = '<project_id>'
  AND status = 'failed'
ORDER BY scene_order;
```

```sql
-- 단계별 완료 현황 (어디까지 진행됐는지)
SELECT
  COUNT(*) FILTER (WHERE audio_url IS NOT NULL) AS tts_done,
  COUNT(*) FILTER (WHERE image_url IS NOT NULL) AS image_done,
  COUNT(*) FILTER (WHERE video_url IS NOT NULL) AS i2v_done,
  COUNT(*) FILTER (WHERE final_video_url IS NOT NULL) AS merged_done,
  COUNT(*) AS total
FROM scenes
WHERE project_id = '<project_id>';
```

### Step 3: 오류 유형별 진단

#### 3-A. TTS 실패 (Phase 1 — audio)

```sql
SELECT scene_order, error_message
FROM scenes
WHERE project_id = '<project_id>'
  AND audio_url IS NULL
  AND status = 'failed';
```

점검:
- `OPENAI_API_KEY` 유효한지 확인
- OpenAI TTS API quota 확인: https://platform.openai.com/usage
- `text` 컬럼이 비어있는 씬은 없는지: `WHERE text IS NULL OR text = ''`

#### 3-B. 이미지 생성 실패 (Phase 1 — image)

```sql
SELECT scene_order, image_prompt, error_message
FROM scenes
WHERE project_id = '<project_id>'
  AND image_url IS NULL AND audio_url IS NOT NULL;
```

점검:
- `FAL_KEY` 또는 `KIE_API_KEY` 유효한지 확인
- `image_prompt` 가 null인 씬은 `visual_hint` 생성 단계 실패
- `AUTO_IMAGE_FAIL_PLACEHOLDER` URL이 들어있으면 실패 후 폴백된 것

#### 3-C. I2V 실패 (Phase 2 — video)

```sql
SELECT scene_order, i2v_selected, i2v_prompt, video_url, error_message
FROM scenes
WHERE project_id = '<project_id>'
  AND i2v_selected = true
  AND video_url IS NULL;
```

점검:
- `KIE_API_KEY` 또는 Fal.ai key 유효한지 확인
- I2V는 비동기 polling — `video_generator.ts` 의 polling timeout 확인
- 이미지 URL이 만료되었는지 확인 (signed URL 사용 시)

#### 3-D. FFmpeg 병합 실패 (Phase 3 — render)

```sql
SELECT id, error_message, completed_steps
FROM auto_jobs
WHERE status = 'failed'
  AND error_message LIKE '%ffmpeg%' OR error_message LIKE '%merge%' OR error_message LIKE '%render%';
```

점검:
- FFmpeg 설치 여부: `which ffmpeg`
- 임시 파일 권한: `ls -la /tmp/ | grep concat`
- 디스크 공간: `df -h`
- `LOCAL_ASSET_ROOT` 경로 존재 여부

#### 3-E. 오디오 품질 경고

```sql
SELECT scene_order, audio_quality_status, audio_quality_details
FROM scenes
WHERE project_id = '<project_id>'
  AND audio_quality_status IN ('warning', 'error')
ORDER BY scene_order;
```

`audio_quality_details` 의 `isStretched`, `hasClicks`, `silenceRatio` 로 문제 특정.

### Step 4: 재시도 가능 여부 판단

```sql
-- completed_steps 확인 (체크포인트 상태)
SELECT completed_steps FROM auto_jobs WHERE id = '<job_id>';
```

- `completed_steps` 에 있는 단계는 재실행 시 건너뜀 (체크포인트 패턴)
- `status = 'failed'` 인 씬만 재처리 가능

### Step 5: 빠른 수동 복구

```sql
-- 특정 씬을 pending으로 리셋 (재처리 대상으로)
UPDATE scenes
SET status = 'pending', error_message = NULL
WHERE project_id = '<project_id>'
  AND scene_order IN (3, 7, 12);  -- 실패한 씬 번호

-- 잡 상태 리셋 (재시작 가능하도록)
UPDATE auto_jobs
SET status = 'pending', error_message = NULL
WHERE id = '<job_id>';
```

## 진단 요약 출력 형식

디버깅 완료 후 다음 형식으로 요약:

```
[파이프라인 장애 진단 결과]
잡 ID: <id>
실패 단계: Phase <N> — <단계명>
실패 씬: <N>개 (씬 번호: <list>)
오류 유형: <분류>
근본 원인: <구체적 원인>
재시도 가능: 예/아니오
권장 조치: <조치 내용>
```

## 파일 위치 참조

| 파일 | 역할 |
|------|------|
| `src/lib/auto/pipeline-manager.ts` | 전체 파이프라인 흐름, classifyError 함수 |
| `src/lib/auto/tts-generator.ts` | TTS 생성 로직 |
| `src/lib/auto/image-generator.ts` | 이미지 생성 로직 |
| `src/lib/auto/video-generator.ts` | I2V 생성 로직 |
| `src/lib/auto/media-syncer.ts` | 오디오-비디오 동기화 |
| `src/lib/auto/final-renderer.ts` | FFmpeg 병합 |
| `src/lib/auto/audio-quality-checker.ts` | 오디오 품질 검사 |
| `src/lib/logger.ts` | autoLog 로그 함수 |
