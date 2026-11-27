[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](../en/Session-Workflow.md) · [Deutsch](../de/Session-Workflow.md) · [Français](../fr/Session-Workflow.md) · [Italiano](../it/Session-Workflow.md) · [Español](../es/Session-Workflow.md) · [繁體中文](../zh-tw/Session-Workflow.md) · [日本語](Session-Workflow.md) · [한국어](../ko/Session-Workflow.md)

# Manager のセッションを使う

V65.0.3

Manager では、接続前に選択したスクリプトを開始できます。ゲーム内の処理には接続が必要です。`UO.Connect()` は保存済みの設定で非同期接続を開始します。ゲーム内の処理の前に `UO.Connected()` で確認してください。

ゲームウィンドウは別プロセスで動作します。閉じたり応答しなくなったりしても、接続とスクリプトはセッションに残ります。新しいウィンドウは現在の世界とコンテナーの状態を受け取ります。サーバーダイアログは開き直しが必要な場合があります。

接続が切れた場合、`UO.SetPauseScriptOnDisconnectStatus(1)` を使うと、制御可能な箇所で一時停止して再接続後に再開できます。Manager でセッションを終了すると、そのスクリプトも停止します。

プロファイル一覧、設定、スクリプト一覧は通常、プログラムの隣の `Game Manager` に保存されます。管理対象クライアントは `Data/Client` と `Data/Profiles` を使用します。自分のスクリプトは別途バックアップしてください。

[エラー](Errors.md) · [API](../Overview.md)
