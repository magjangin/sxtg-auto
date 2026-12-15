# 실패 이력 및 인수인계 주의사항 (Dead Ends)

## 1. 시도했다가 실패한 것들 (Dead Ends)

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

## 2. 다음 작업자에게

- 작업 전 Build ID([environment-and-build.md](environment-and-build.md) 1절)와 현재 설치본 `.acf`의 `buildid`를 비교한다. 다르면 훅 대상 시그니처부터 다시 확인한다.
- 인게임 동작을 확인하면 설계 의도·실패 이력 문서의 **미확인** 항목을 실제 내용으로 바꾼다.
