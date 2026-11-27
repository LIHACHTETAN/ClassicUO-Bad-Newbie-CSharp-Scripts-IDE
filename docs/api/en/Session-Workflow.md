[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](Session-Workflow.md) · [Deutsch](../de/Session-Workflow.md) · [Français](../fr/Session-Workflow.md) · [Italiano](../it/Session-Workflow.md) · [Español](../es/Session-Workflow.md) · [繁體中文](../zh-tw/Session-Workflow.md) · [日本語](../ja/Session-Workflow.md) · [한국어](../ko/Session-Workflow.md)

# Working with a Manager session

V65.0.3

You can start the selected script in Manager before connecting. Game-world actions require a connection. `UO.Connect()` starts connecting asynchronously with the saved profile settings. Check `UO.Connected()` before acting in the game world.

The game window runs in a separate process. If the window closes or stops responding, the connection and scripts stay in the session. A new window receives the current world and container state. Server dialogs may need to be opened again.

If the connection drops, `UO.SetPauseScriptOnDisconnectStatus(1)` pauses the current run at a controlled point and lets it resume after reconnection. Ending the session in Manager also stops its scripts.

Manager normally stores the profile catalog, settings and script workspaces in `Game Manager` next to the program. The managed graphical client uses the nearby `Data/Client` and `Data/Profiles` folders. Back up your own script files separately.

[Errors](Errors.md) · [API](../Overview.md)
