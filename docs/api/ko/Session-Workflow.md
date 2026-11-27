[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](../en/Session-Workflow.md) · [Deutsch](../de/Session-Workflow.md) · [Français](../fr/Session-Workflow.md) · [Italiano](../it/Session-Workflow.md) · [Español](../es/Session-Workflow.md) · [繁體中文](../zh-tw/Session-Workflow.md) · [日本語](../ja/Session-Workflow.md) · [한국어](Session-Workflow.md)

# Manager 세션으로 작업하기

V65.0.3

Manager에서는 연결 전에 선택한 스크립트를 시작할 수 있습니다. 게임 세계의 명령에는 연결이 필요합니다. `UO.Connect()`는 저장된 프로필 설정으로 비동기 연결을 시작합니다. 게임 명령 전에는 `UO.Connected()`로 연결을 확인하세요.

게임 창은 별도의 프로세스에서 실행됩니다. 창이 닫히거나 응답하지 않아도 연결과 스크립트는 세션에 남습니다. 새 창은 현재 게임 세계와 컨테이너 상태를 받습니다. 서버 대화창은 다시 열어야 할 수 있습니다.

연결이 끊겼을 때 `UO.SetPauseScriptOnDisconnectStatus(1)`을 사용하면 제어 지점에서 일시 정지하고 재연결 뒤 계속 실행할 수 있습니다. Manager에서 세션을 종료하면 해당 스크립트도 중지됩니다.

프로필 목록, 설정, 스크립트 작업 목록은 보통 프로그램 옆 `Game Manager`에 저장됩니다. 관리되는 클라이언트는 `Data/Client`와 `Data/Profiles`를 사용합니다. 개인 스크립트 파일은 따로 백업하세요.

[오류](Errors.md) · [API](../Overview.md)
