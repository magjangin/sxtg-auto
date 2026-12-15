# 환경 · 버전 · 빌드 (Environment & Build)

> 작성일 2026-11-15. 폴더의 코드·프로젝트 파일·기존 문서와 실제 게임 설치 폴더(Steam `.acf`, `UnityPlayer.dll`, `MelonLoader.dll`)를 읽어 정리했다.
> 이 문서 작성 시점에 인게임 재검증은 하지 않았다. **"실측"** 표시는 디스크에서 직접 읽은 값, **"미확인"**은 다음 세션에서 확인할 항목이다.

## 프로젝트 메타 및 이력

- **종류:** 게임 모드 (Sixtar Gate STARTRAIL 오토플레이 모드)
- **최근 수정일(파일 기준):** 2026-11-05
- **git 원격:** `H:\local-repos\sxtg`
- **최근 커밋:**
  - `fd8fb45 Add GitHub Sponsors funding configuration`
  - `415031d Add Korean README`
  - `63f8fb3 Initial SXTG Auto source`
- **먼저 읽을 기존 문서:**
  - [README.md](../../README.md)
  - [오토 조작 모드\AUTOPLAY_GUIDE.md](../../오토%20조작%20모드/AUTOPLAY_GUIDE.md)
  - [오토 조작 모드\README.md](../../오토%20조작%20모드/README.md)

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

## 3. 빌드 명령 및 배포 경로

- 솔루션: `sxtg auto.sln`
- `sxtg auto\sxtg auto.csproj` (구형 csproj → Visual Studio MSBuild 필요):
  ```powershell
  msbuild "sxtg auto\sxtg auto.csproj" /p:Configuration=Release
  ```
  - 게임 경로 속성: `H:\Sixtar Gate STARTRAIL custom mode` (`-p:` 로 덮어쓸 수 있으면 다른 설치 경로로 빌드 가능)
- 빌드/배포 스크립트: `build.bat`, `install.bat`
- 배포는 스크립트가 처리한다: `build.bat`, `install.bat` (내용에 Mods 경로 복사 포함)
- 배포 위치: `H:\Sixtar Gate STARTRAIL custom mode\Mods\`

## 4. GitHub 릴리스 배포 규칙

- **GitHub 릴리스에 배포할 때는 빌드된 `.dll` 파일 자체를 릴리스 에셋으로 올린다.** zip으로 묶어 올리지 않는다.
- 여러 DLL이 필요하면 각 `.dll`을 개별 에셋으로 첨부한다. (2026-12-01 사용자 지시)
