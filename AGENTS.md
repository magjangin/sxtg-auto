# sxtg auto — 인수인계 문서 (AGENTS.md)

> 작성일 2026-11-15. 폴더의 코드·프로젝트 파일·기존 문서와 실제 게임 설치 폴더(Steam `.acf`, `UnityPlayer.dll`, `MelonLoader.dll`)를 읽어 정리했다.
> 이 문서 작성 시점에 인게임 재검증은 하지 않았다. **"실측"** 표시는 디스크에서 직접 읽은 값, **"미확인"**은 다음 세션에서 확인할 항목이다.

## 0. 프로젝트 개요

- **무엇인가:** Sixtar Gate STARTRAIL 오토플레이 모드. 플레이 씬에서 `RG_PS_Judgement.AutoPlayJudge/Update`를 패치해 각 레인 노트를 자동 판정하고, 베스트 랭킹 저장을 차단(`SaveBestRankingBlockPatch`).
- **종류:** 게임 모드
- **최근 수정일(파일 기준):** 2026-11-05
- **git 원격:** `H:\local-repos\sxtg`
- **최근 커밋:**
  - `fd8fb45 Add GitHub Sponsors funding configuration`
  - `415031d Add Korean README`
  - `63f8fb3 Initial SXTG Auto source`
- **먼저 읽을 기존 문서:**
  - [README.md](README.md)
  - [오토 조작 모드\AUTOPLAY_GUIDE.md](오토%20조작%20모드/AUTOPLAY_GUIDE.md)
  - [오토 조작 모드\README.md](오토%20조작%20모드/README.md)

## 1. 게임 버전 및 고정 여부

| 게임 | 설치 경로 | AppID | Steam Build ID (실측) | AutoUpdateBehavior | .acf 읽기 전용 |
| --- | --- | --- | --- | --- | --- |
| Sixtar Gate STARTRAIL custom mode | `H:\Sixtar Gate STARTRAIL custom mode` | - | 스팀 라이브러리 밖(수동 사본) | - | - |

- 스팀 라이브러리 밖의 수동 사본이라 스팀 자동 업데이트 영향은 받지 않는다. 사본의 원본 버전은 **미확인**.

## 2. 런타임 백엔드 및 디컴파일 경로

- **Sixtar Gate STARTRAIL custom mode:** Unity / **Mono** / Unity `2020.3.9f1` / x64 (실측)
  - 설치된 MelonLoader: `0.7.3.0 (net6)` (실측)
  - 참조 어셈블리: `H:\Sixtar Gate STARTRAIL custom mode\Sixtar Gate STARTRAIL_Data\Managed\`
  - 현재 `Mods/` 내용: `sxtg2.dll`
- 모드/앱 프로젝트 `sxtg auto\sxtg auto.csproj` 타깃 프레임워크: `v4.7.2` (구형 csproj)
- 디컴파일본은 이 폴더에 없다. Mono는 `ilspycmd`로 `<Game>_Data/Managed/Assembly-CSharp.dll`을, Il2Cpp는 `MelonLoader/Il2CppAssemblies/`를 SignatureDumper로 덤프해서 본다.

## 3. 설계 의도와 우회 사유 (Rationale)

코드 주석과 기존 문서에서 작성자가 남긴 의도·주의 문장을 그대로 옮겼다(파일:줄).

- `오토 조작 모드\AUTOPLAY_GUIDE.md:168` — `noteJudgeCursor` 리스트 길이 (가장 신뢰성 높음)
- `오토 조작 모드\README.md:40` — `OnScoreUpdated`: 점수 업데이트 메서드 후킹 (핵심 로직)
- `오토 조작 모드\README.md:52` — `TryJudgeShortNote`: 짧은 노트 판정 메서드 후킹
- `오토 조작 모드\README.md:158` — `TryJudgeShortNote()`
- `오토 조작 모드\README.md:227` — 이 프로젝트는 교육 및 연구 목적으로 제작되었습니다.
- `sxtg auto\AutoPlayPatch.cs:90` — noteJudgeCursor 리스트 길이가 가장 안전(인덱스 범위 그대로 사용 가능)
- `sxtg auto\AutoPlayPatch.cs:97` — fallback: numLanes

## 4. 핵심 훅 시그니처와 주입 파이프라인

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

## 5. 시도했다가 실패한 것들 (Dead Ends)

코드 주석과 기존 문서에서 실패·크래시·금지 관련 문장을 그대로 옮겼다(파일:줄). 같은 방법을 다시 시도하기 전에 해당 위치를 읽을 것.

- `README.md:46` — 게임 업데이트로 내부 타입이나 메서드 이름이 바뀌면 패치가 동작하지 않을 수 있습니다.
- `오토 조작 모드\AUTOPLAY_GUIDE.md:159` — 예외 처리: 게임 플레이 중 도중 패치 오류로 인한 크래시 방지
- `오토 조작 모드\AUTOPLAY_GUIDE.md:208` — 안정성**: 예외 처리로 게임 크래시 방지
- `오토 조작 모드\AUTOPLAY_GUIDE.md:218` — 메서드 시그니처**: `AutoPlayJudge(float, int)` 메서드가 없으면 작동하지 않음
- `오토 조작 모드\AUTOPLAY_GUIDE.md:219` — 게임 버전 호환성 문제 발생 가능
- `오토 조작 모드\AUTOPLAY_GUIDE.md:229` — 오토플레이가 작동하지 않을 때
- `오토 조작 모드\README.md:35` — 스코어 조작 설정 관리 (`ScoreMultiplier`, `AdditionalScore`, `DebugMode`)
- `오토 조작 모드\README.md:128` — `DebugMode` (bool): 디버그 모드 활성화 여부 (기본값: false)
- `sxtg auto\AutoPlayPatch.cs:11` — (디버그용 리플렉션 덤프는 제거, 필요한 최소한만 1회 캐시)
- `sxtg auto\AutoPlayPatch.cs:67` — 게임 플레이 중 예외로 죽는 것 방지(조용히 무시)

## 6. 빌드 명령 및 배포 경로

- 솔루션: `sxtg auto.sln`
- `sxtg auto\sxtg auto.csproj` (구형 csproj → Visual Studio MSBuild 필요):
  ```powershell
  msbuild "sxtg auto\sxtg auto.csproj" /p:Configuration=Release
  ```
  - 게임 경로 속성: `H:\Sixtar Gate STARTRAIL custom mode` (`-p:` 로 덮어쓸 수 있으면 다른 설치 경로로 빌드 가능)
- 빌드/배포 스크립트: `build.bat`, `install.bat`
- 배포는 스크립트가 처리한다: `build.bat`, `install.bat` (내용에 Mods 경로 복사 포함)
- 배포 위치: `H:\Sixtar Gate STARTRAIL custom mode\Mods\`

## 7. 다음 작업자에게

- 작업 전 1절의 Build ID와 현재 설치본 `.acf`의 `buildid`를 비교한다. 다르면 훅 대상 시그니처부터 다시 확인한다.
- 인게임 동작을 확인하면 3·5절의 **미확인** 항목을 실제 내용으로 바꾼다.

## GitHub 릴리스 배포 규칙

- **GitHub 릴리스에 배포할 때는 빌드된 `.dll` 파일 자체를 릴리스 에셋으로 올린다.** zip으로 묶어 올리지 않는다.
- 여러 DLL이 필요하면 각 `.dll`을 개별 에셋으로 첨부한다. (2026-12-01 사용자 지시)
