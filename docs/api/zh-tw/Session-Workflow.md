[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](../en/Session-Workflow.md) · [Deutsch](../de/Session-Workflow.md) · [Français](../fr/Session-Workflow.md) · [Italiano](../it/Session-Workflow.md) · [Español](../es/Session-Workflow.md) · [繁體中文](Session-Workflow.md) · [日本語](../ja/Session-Workflow.md) · [한국어](../ko/Session-Workflow.md)

# 使用 Manager 工作階段

V65.0.3

在 Manager 中可先啟動選定的指令碼，再連線。遊戲世界的操作需要連線。`UO.Connect()` 根據已儲存的設定檔啟動非同步連線。執行遊戲操作前請先用 `UO.Connected()` 檢查。

遊戲視窗在獨立程序中運作。視窗關閉或無回應時，連線和指令碼仍保留在工作階段。新視窗會接收目前世界與容器的狀態。伺服器對話框可能需要再開一次。

若連線中斷，`UO.SetPauseScriptOnDisconnectStatus(1)` 可在檢查點暫停這次執行，並在重新連線後繼續。在 Manager 結束工作階段也會停止其中的指令碼。

設定檔目錄、設定和指令碼清單通常保存在程式旁的 `Game Manager`。受管理的客戶端使用 `Data/Client` 與 `Data/Profiles`。請另外備份自行建立的指令碼。

[錯誤](Errors.md) · [API](../Overview.md)
