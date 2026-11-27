[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](../en/Session-Workflow.md) · [Deutsch](../de/Session-Workflow.md) · [Français](../fr/Session-Workflow.md) · [Italiano](Session-Workflow.md) · [Español](../es/Session-Workflow.md) · [繁體中文](../zh-tw/Session-Workflow.md) · [日本語](../ja/Session-Workflow.md) · [한국어](../ko/Session-Workflow.md)

# Lavorare con una sessione di Manager

V65.0.3

In Manager puoi avviare lo script selezionato prima di connetterti. Le azioni nel mondo richiedono una connessione. `UO.Connect()` avvia una connessione asincrona con le impostazioni salvate del profilo. Controlla `UO.Connected()` prima di agire.

La finestra di gioco usa un processo separato. Se viene chiusa o smette di rispondere, la connessione e gli script restano nella sessione. La nuova finestra riceve lo stato attuale del mondo e dei contenitori. Potrebbe essere necessario riaprire le finestre del server.

Se cade la connessione, `UO.SetPauseScriptOnDisconnectStatus(1)` sospende l’esecuzione in un punto controllato e permette di riprenderla dopo la riconnessione. Terminare la sessione in Manager arresta anche i suoi script.

Il catalogo dei profili, le impostazioni e gli elenchi di script sono normalmente in `Game Manager`, accanto al programma. Le impostazioni grafiche e i profili gestiti usano `Data/Client` e `Data/Profiles`. Salva separatamente una copia dei tuoi script.

[Errori](Errors.md) · [API](../Overview.md)
