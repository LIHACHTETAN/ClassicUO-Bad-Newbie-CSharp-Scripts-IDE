[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](../en/Session-Workflow.md) · [Deutsch](Session-Workflow.md) · [Français](../fr/Session-Workflow.md) · [Italiano](../it/Session-Workflow.md) · [Español](../es/Session-Workflow.md) · [繁體中文](../zh-tw/Session-Workflow.md) · [日本語](../ja/Session-Workflow.md) · [한국어](../ko/Session-Workflow.md)

# Mit einer Manager-Sitzung arbeiten

V65.0.3

Sie können das gewählte Skript in Manager vor dem Verbinden starten. Aktionen in der Spielwelt brauchen eine Verbindung. `UO.Connect()` startet den Verbindungsaufbau mit den gespeicherten Profileinstellungen asynchron. Prüfen Sie zuvor `UO.Connected()`.

Das Spielfenster läuft in einem eigenen Prozess. Wird es geschlossen oder reagiert es nicht mehr, bleiben Verbindung und Skripte in der Sitzung bestehen. Ein neues Fenster erhält den aktuellen Zustand der Spielwelt und der Container. Serverdialoge müssen gegebenenfalls neu geöffnet werden.

Bei einem Verbindungsabbruch pausiert `UO.SetPauseScriptOnDisconnectStatus(1)` den aktuellen Lauf an einem kontrollierten Punkt. Nach der erneuten Verbindung wird er fortgesetzt. Beim Beenden der Sitzung in Manager werden ihre Skripte ebenfalls gestoppt.

Profilkatalog, Einstellungen und Skriptlisten liegen in der Regel in `Game Manager` neben dem Programm. Verwaltete Grafikeinstellungen und Profile verwenden `Data/Client` und `Data/Profiles`. Sichern Sie eigene Skriptdateien getrennt.

[Fehler](Errors.md) · [API](../Overview.md)
