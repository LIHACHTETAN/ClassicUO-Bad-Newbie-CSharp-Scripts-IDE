[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](../en/Session-Workflow.md) · [Deutsch](../de/Session-Workflow.md) · [Français](../fr/Session-Workflow.md) · [Italiano](../it/Session-Workflow.md) · [Español](Session-Workflow.md) · [繁體中文](../zh-tw/Session-Workflow.md) · [日本語](../ja/Session-Workflow.md) · [한국어](../ko/Session-Workflow.md)

# Trabajar con una sesión de Manager

V65.0.3

En Manager puedes iniciar el script seleccionado antes de conectarte. Las acciones en el mundo necesitan conexión. `UO.Connect()` inicia una conexión asíncrona con los ajustes guardados del perfil. Comprueba `UO.Connected()` antes de actuar.

La ventana del juego tiene su propio proceso. Al cerrarla o si deja de responder, la conexión y los scripts permanecen en la sesión. La nueva ventana recibe el estado actual del mundo y de los contenedores. Puede ser necesario volver a abrir los diálogos del servidor.

Si se pierde la conexión, `UO.SetPauseScriptOnDisconnectStatus(1)` pausa la ejecución actual en un punto controlado y permite reanudarla al reconectar. Terminar la sesión en Manager también detiene sus scripts.

El catálogo de perfiles, los ajustes y las listas de scripts suelen guardarse en `Game Manager` junto al programa. La configuración gráfica y los perfiles administrados se guardan en `Data/Client` y `Data/Profiles`. Guarda una copia de tus propios scripts por separado.

[Errores](Errors.md) · [API](../Overview.md)
