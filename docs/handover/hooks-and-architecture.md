# 아키텍처 · 훅 · 설계 의도 (Hooks & Architecture)

## 1. 동작 개요

- Sixtar Gate STARTRAIL 오토플레이 모드.
- 플레이 씬에서 `RG_PS_Judgement.AutoPlayJudge/Update`를 패치해 각 레인 노트를 자동 판정하고, 베스트 랭킹 저장을 차단(`SaveBestRankingBlockPatch`).

## 2. 설계 의도와 우회 사유 (Rationale)

코드 주석과 기존 문서에서 작성자가 남긴 의도·주의 문장을 그대로 옮겼다(파일:줄).

- `오토 조작 모드\AUTOPLAY_GUIDE.md:168` — `noteJudgeCursor` 리스트 길이 (가장 신뢰성 높음)
- `오토 조작 모드\README.md:40` — `OnScoreUpdated`: 점수 업데이트 메서드 후킹 (핵심 로직)
- `오토 조작 모드\README.md:52` — `TryJudgeShortNote`: 짧은 노트 판정 메서드 후킹
- `오토 조작 모드\README.md:158` — `TryJudgeShortNote()`
- `오토 조작 모드\README.md:227` — 이 프로젝트는 교육 및 연구 목적으로 제작되었습니다.
- `sxtg auto\AutoPlayPatch.cs:90` — noteJudgeCursor 리스트 길이가 가장 안전(인덱스 범위 그대로 사용 가능)
- `sxtg auto\AutoPlayPatch.cs:97` — fallback: numLanes

## 3. 핵심 훅 시그니처와 주입 파이프라인

- **Melon 특성:**
  - `"Lyrebird Studio", "Sixtar Gate STARTRAIL"`
  - `typeof(SxtgAuto.Main), "SXTG Auto", "1.0.0", "hwa"`
- **Harmony 대상(소스에서 수집):**
  - `Manual: t, "CheckGameFinished", new[] { typeof(float) })`
  - `Manual: type, methodName)`
  - `Manual: typeof(RG_PS_Judgement), "AutoPlayJudge", new[] { typeof(float), typeof(int) })`
  - `typeof(RG_PS_Judgement), "Update"`
- **주요 소스 파일(큰 순):**
  - `sxtg auto\AutoPlayPatch.cs`
  - `sxtg auto\Main.cs`
  - `sxtg auto\SaveBestRankingBlockPatch.cs`
  - `sxtg auto\Properties\AssemblyInfo.cs`
