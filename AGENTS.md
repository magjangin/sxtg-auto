# sxtg auto (AGENTS.md)

Sixtar Gate STARTRAIL 오토플레이 MelonLoader 모드(`RG_PS_Judgement.AutoPlayJudge/Update` 패치 및 `SaveBestRankingBlockPatch`).
대상 게임: `H:\Sixtar Gate STARTRAIL custom mode` (AppID/Build ID `-`, 스팀 라이브러리 밖 수동 사본·원본 버전 미확인, Unity `2020.3.9f1` Mono x64, MelonLoader `0.7.3.0 (net6)`).
타깃 프레임워크: `.NET Framework v4.7.2` 구형 csproj (`sxtg auto\sxtg auto.csproj`), 작성일(2026-11-15) 기준 인게임 재검증 미실시.

## 핵심 불변 규칙 (Always-On Invariants)

1. **자동 판정 및 랭킹 보호 유지:** `RG_PS_Judgement.AutoPlayJudge(float, int)` / `Update`로 노트를 자동 판정하고, `SaveBestRankingBlockPatch`로 베스트 랭킹 저장을 반드시 차단한다.
2. **레인 수 산출 기준:** `noteJudgeCursor` 리스트 길이를 우선 사용해 인덱스 범위를 안전하게 맞추고, 불가 시에만 `numLanes`로 폴백한다.
3. **플레이 중 크래시 및 과도한 리플렉션 금지:** 패치 내부 예외는 조용히 처리해 게임 플레이 중 크래시를 방지하며, 리플렉션 덤프 대신 필요한 최소 멤버만 1회 캐시한다.
4. **버전 변경 시 시그니처 선검증:** 작업 전 설치본 `.acf`의 `buildid` 및 대상 사본 변화를 확인하고, 다르면 `AutoPlayJudge(float, int)`·`CheckGameFinished(float)` 등 훅 시그니처를 `ilspycmd`로 재확인한다.
5. **구형 csproj 빌드 도구 사용:** `sxtg auto\sxtg auto.csproj`는 구형 프로젝트 형식이므로 Visual Studio `msbuild` 또는 `build.bat`으로 빌드한다.
6. **GitHub 릴리스 배포 규칙:** 릴리스 에셋은 zip으로 묶지 않고 빌드된 `.dll` 파일 자체를 개별 에셋으로 첨부한다.

## 빌드 · 테스트 · 실행

```powershell
# Release 빌드 (구형 csproj → Visual Studio MSBuild 필요)
msbuild "sxtg auto\sxtg auto.csproj" /p:Configuration=Release
```

- **빌드/배포 스크립트:** `build.bat`, `install.bat` (Mods 경로 복사 포함)
- **솔루션 / 프로젝트:** `sxtg auto.sln` / `sxtg auto\sxtg auto.csproj`
- **참조 어셈블리:** `H:\Sixtar Gate STARTRAIL custom mode\Sixtar Gate STARTRAIL_Data\Managed\`
- **배포 위치:** `H:\Sixtar Gate STARTRAIL custom mode\Mods\` (현재 `sxtg2.dll` 존재)

## 상세 문서 라우팅 (docs/handover/)

| 문서 | 다루는 내용 |
| --- | --- |
| [environment-and-build.md](docs/handover/environment-and-build.md) | 게임 버전/수동 사본 상태, Mono/MelonLoader 런타임, 빌드·배포, GitHub 릴리스 규칙, git 이력 |
| [hooks-and-architecture.md](docs/handover/hooks-and-architecture.md) | 설계 의도(Rationale), Melon 특성, Harmony 훅 대상·시그니처, 주요 소스 파일 목록 |
| [dead-ends.md](docs/handover/dead-ends.md) | 실패 이력(Dead Ends), 크래시/예외/호환성 주의사항, 다음 작업자 체크리스트 |
| [README.md](README.md) | 프로젝트 기본 안내 문서 |
| [AUTOPLAY_GUIDE.md](오토%20조작%20모드/AUTOPLAY_GUIDE.md) | 오토 조작 모드 구현 가이드 |
| [오토 조작 모드 README](오토%20조작%20모드/README.md) | 스코어·노트 판정 후킹 및 설정 참고 문서 |
