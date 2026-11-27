[Українська](../Session-Workflow.md) · [Русский](../ru/Session-Workflow.md) · [English](../en/Session-Workflow.md) · [Deutsch](../de/Session-Workflow.md) · [Français](Session-Workflow.md) · [Italiano](../it/Session-Workflow.md) · [Español](../es/Session-Workflow.md) · [繁體中文](../zh-tw/Session-Workflow.md) · [日本語](../ja/Session-Workflow.md) · [한국어](../ko/Session-Workflow.md)

# Travailler avec une session Manager

V65.0.3

Vous pouvez lancer le script sélectionné dans Manager avant de vous connecter. Les actions dans le monde du jeu nécessitent une connexion. `UO.Connect()` lance une connexion asynchrone avec les paramètres enregistrés du profil. Vérifiez `UO.Connected()` avant d’agir.

La fenêtre du jeu dispose de son propre processus. Si elle est fermée ou ne répond plus, la connexion et les scripts restent dans la session. La nouvelle fenêtre reçoit l’état actuel du monde et des conteneurs. Il peut être nécessaire de rouvrir les dialogues du serveur.

En cas de coupure, `UO.SetPauseScriptOnDisconnectStatus(1)` suspend l’exécution à un point prévu et permet de la reprendre après la reconnexion. Terminer la session dans Manager arrête aussi ses scripts.

Le catalogue de profils, les réglages et les listes de scripts sont généralement conservés dans `Game Manager`, à côté du programme. Le client graphique utilise `Data/Client` et `Data/Profiles`. Sauvegardez vos propres fichiers de scripts séparément.

[Erreurs](Errors.md) · [API](../Overview.md)
