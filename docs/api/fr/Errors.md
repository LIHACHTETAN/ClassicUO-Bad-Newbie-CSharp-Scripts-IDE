[Українська](../Errors.md) · [Русский](../ru/Errors.md) · [English](../en/Errors.md) · [Deutsch](../de/Errors.md) · [Français](Errors.md) · [Italiano](../it/Errors.md) · [Español](../es/Errors.md) · [繁體中文](../zh-tw/Errors.md) · [日本語](../ja/Errors.md) · [한국어](../ko/Errors.md)

# Erreurs de Manager, du client et des scripts

Recherchez le numéro affiché et suivez les étapes indiquées. Si l’erreur revient, conservez son numéro, l’identifiant du rapport et l’action qui l’a précédée. Vérifiez le rapport avant de le partager.

Consultez le panneau de diagnostic de l’IDE pour les codes du compilateur, comme CS1002. Il indique le fichier et la position.

[API](../Overview.md)

| Numéro d’erreur | Cause | Action à effectuer |
| --- | --- | --- |
| `MUO-1000` | La cause exacte n’a pas encore été établie. | Enregistrez un rapport d’erreur et indiquez l’action qui l’a déclenchée. |
| `MUO-1001` | Le canal Manager–SessionHost est indisponible. La cause est inconnue. | Actualisez l’état du profil. Enregistrez un rapport si l’erreur se répète. |
| `MUO-1002` | Le gestionnaire n’a pas pu lire un état valide de la session. | Actualisez le profil. Enregistrez un rapport si l’erreur se reproduit. |
| `MUO-1003` | L’état de la session ou du profil a changé. | Actualisez l’état et réessayez pour la session actuelle. |
| `MUO-1004` | La session a refusé l’action. | Vérifiez le message et l’état du profil avant de réessayer. |
| `MUO-1005` | L’interface a signalé une erreur. L’action en cause est inconnue. | Enregistrez un rapport et notez ce que vous faisiez. |
| `MUO-1006` | La connexion au jeu a été fermée. L’initiateur est inconnu. | Vérifiez les journaux de connexion et du serveur avant de vous reconnecter. |
| `MUO-1007` | La destination a refusé la connexion. | Vérifiez l’adresse, le port et la disponibilité du service. |
| `MUO-1008` | Le nom du serveur n’a pas pu être résolu. | Vérifiez le nom du serveur et les paramètres DNS. |
| `MUO-1009` | Le délai de la requête a expiré. La cause du retard est inconnue. | Actualisez l’état et vérifiez si l’action est terminée avant de réessayer. |
| `MUO-1010` | Les données n’ont pas passé la validation. | Vérifiez le fichier sélectionné et la compatibilité des versions. Enregistrez un rapport. |
| `MUO-1011` | Un fichier ou dossier nécessaire est introuvable. | Vérifiez le chemin et restaurez le fichier manquant. |
| `MUO-1012` | Windows a refusé l’accès. | Vérifiez les autorisations du fichier ou dossier indiqué. |
| `MUO-1013` | Une autre opération a verrouillé le fichier. | Fermez le programme qui utilise le fichier et réessayez. |
| `MUO-1014` | L’application n’a pas pu allouer de mémoire. | Vérifiez la mémoire disponible et fermez les fenêtres inutilisées. |
| `MUO-1015` | Le compilateur a détecté une erreur dans le script. | Corrigez la ligne indiquée, enregistrez le fichier et réessayez. |
| `MUO-1016` | La carte partagée a changé depuis son ouverture. | Actualisez la carte et appliquez la modification à la version actuelle. |
| `MUO-1017` | L’interface n’a pas pu démarrer ou se charger dans WebView2. | Rouvrez le gestionnaire. Enregistrez un rapport si l’erreur se reproduit. |
| `MUO-1018` | Une opération en arrière-plan s’est terminée par une erreur. | Enregistrez un rapport si l’erreur se répète ou gêne votre travail. |
| `MUO-1019` | Une autre opération utilise le stockage C# partagé. | Réessayez plus tard. Gérez cette erreur temporaire dans le script. |
| `MUO-1020` | Un paramètre obligatoire du profil de jeu est manquant ou invalide. | Ouvrez les paramètres du profil et corrigez le champ indiqué. |
| `MUO-1021` | Le profil, le groupe ou les paramètres enregistrés ont changé depuis l’ouverture de cette vue. | Actualisez la vue du gestionnaire et appliquez le changement aux paramètres actuels. |
| `MUO-1022` | Le gestionnaire n’a pas pu ouvrir la fenêtre de jeu pour cette session. | Vérifiez le message et l’état du profil, puis réessayez d’ouvrir la fenêtre. |
| `MUO-1023` | Le SessionHost du profil n’a pas démarré ou n’a pas atteint l’état prêt. | Vérifiez que le gestionnaire est installé dans son intégralité. Si l’erreur se reproduit, enregistrez un rapport. |
| `MUO-1024` | Le client graphique sélectionné ou son composant de session partagée est absent ou incompatible. | Sélectionnez l’exécutable du dossier complet Full_Client ou Client correspondant à cette version du gestionnaire. |
| `MUO-1025` | Le service local du gestionnaire n’a pas pu utiliser le port configuré. | Choisissez Auto ou indiquez un port local libre dans les paramètres. |
| `MUO-1026` | L’adresse IP locale configurée est indisponible sur cet ordinateur. | Choisissez Auto ou indiquez une adresse de bouclage disponible sur cet ordinateur. |
| `MUO-1027` | Le gestionnaire n’a pas pu arrêter une ou plusieurs sessions ou services partagés. | Vérifiez le message et les fenêtres de jeu ou d’IDE ouvertes, puis choisissez à nouveau Quitter. |
| `MUO-1028` | L’IDE de scripts partagé attend une décision sur des modifications non enregistrées. | Répondez dans la boîte de dialogue de l’IDE, puis choisissez à nouveau Quitter dans le gestionnaire. |
| `MUO-1029` | Le gestionnaire n’a pas pu rétablir la disposition enregistrée de la fenêtre ou des panneaux. | Rouvrez le panneau concerné et replacez-le. Enregistrez un rapport si l’erreur revient. |
| `MUO-1030` | Le gestionnaire n’a pas pu récupérer ou enregistrer les paramètres de disposition actuels. | Vérifiez l’accès en écriture et l’espace libre dans le dossier de données. Enregistrez un rapport si l’erreur revient. |
| `MUO-1031` | Le gestionnaire n’a pas pu ouvrir ses journaux ou enregistrer le rapport de diagnostic. | Choisissez un emplacement accessible en écriture avec assez d’espace, puis réessayez. |
| `MUO-1032` | Le mot de passe enregistré du compte de jeu ou du proxy est indisponible. | Saisissez le mot de passe requis dans les paramètres du profil et reconnectez-vous. |
| `MUO-1033` | Une autre version du gestionnaire contrôle déjà la session de ce profil. | Fermez la session dans le gestionnaire précédent, puis connectez-vous ou ouvrez le jeu avec cette version. |
| `MUO-1034` | L’environnement d’exécution C# de la session est indisponible ou encore en cours de démarrage. | Vérifiez l’état du profil et relancez le script une fois la session prête. |
| `MUO-1050` | Aucune commande UO enregistrée ne correspond au nom et aux arguments. | Consultez le manuel de l’API. Pour une procédure de script, utilisez son point d’entrée. |
| `MUO-1051` | Le compilateur C# partagé est absent de cette installation. | Réparez l’installation ou restaurez le dossier Compiler de la même version. |
| `MUO-1052` | Les versions du compilateur et de l’environnement C# diffèrent. | Utilisez les fichiers de la même version et rouvrez la session. |
| `MUO-1053` | Le service de compilation n’a pas renvoyé de résultat après plusieurs tentatives. | Réessayez. Si l’erreur revient, enregistrez le rapport et redémarrez le service. |
| `MUO-1054` | Impossible d’obtenir ou de vérifier l’assembly C# en cache. | Relancez le script. Si l’erreur revient, videz le cache C# dans les paramètres. |
| `MUO-1055` | Le fichier AutoLoad sélectionné ou son dossier n’existe pas. | Sélectionnez un fichier existant ou restaurez-le dans le dossier des scripts. |
| `MUO-1056` | Impossible de lire le fichier AutoLoad sélectionné. | Vérifiez l’accès au fichier et relancez son chargement. |
| `MUO-1057` | Le script ne contient aucune procédure portant ce nom. | Vérifiez le nom et enregistrez la procédure dans le fichier sélectionné. |
| `MUO-1058` | Plusieurs procédures portent le nom demandé. | Donnez-leur des noms distincts ou sélectionnez la déclaration voulue. |
| `MUO-1059` | La procédure ne peut pas démarrer avec ces paramètres. | Consultez les résultats de validation et vérifiez la visibilité et les arguments requis. |
| `MUO-1060` | Une dépendance C# a changé pendant la compilation. | Enregistrez les dépendances et relancez la compilation. |
| `MUO-1061` | Le SDK .NET n’a pas pu générer le projet C#. | Consultez la sortie de MSBuild et corrigez l’erreur signalée. |
| `MUO-1062` | La validation du projet C# a dépassé le délai imparti. | Vérifiez la restauration des paquets et les tâches de génération, puis réessayez. |
| `MUO-1063` | L’IDE C# n’a pas trouvé de version compatible de Node.js. | Installez une version prise en charge de Node.js x64 et rouvrez l’IDE. |
| `MUO-1064` | Des fichiers du serveur Eclipse Theia sont manquants. | Réparez l’installation avec la même version. |
| `MUO-1065` | La commande UO est enregistrée mais non implémentée dans ce client. | Consultez le manuel de l’API pour trouver une commande prise en charge. |
| `MUO-1067` | Le script s’est arrêté sur une exception non gérée. | Examinez l’exception et l’emplacement indiqué dans l’IDE. |
| `MUO-1068` | L’exécutable dotnet.exe requis par le compilateur est introuvable. | Installez ou réparez l’environnement .NET compatible. |
| `MUO-1100` | Le client de jeu s’est arrêté à la suite d’une erreur inattendue du moteur. | Enregistrez le rapport et indiquez ce que vous faisiez avant l’arrêt. |
| `MUO-1101` | Le dossier de données Ultima Online sélectionné est inaccessible ou ne contient pas tiledata.mul. | Sélectionnez le dossier de données du jeu et vérifiez que tiledata.mul est présent et lisible. |
| `MUO-1102` | La version du client n’a pas pu être déterminée à partir des paramètres ou de client.exe. | Indiquez la version requise par votre serveur et vérifiez le fichier client.exe sélectionné. |
| `MUO-1103` | Le client n’a pas trouvé un fichier de données nécessaire. | Vérifiez que le dossier de données du jeu est complet. |
| `MUO-1104` | Un fichier de données du jeu n’a pas pu être lu dans le format attendu. | Vérifiez que les fichiers du jeu sont complets et correspondent à la version sélectionnée. |
| `MUO-1105` | Le client n’a pas pu lire ou enregistrer un fichier de paramètres. | Vérifiez les droits d’accès au dossier et rétablissez un fichier de paramètres valide s’il est endommagé. |
| `MUO-1106` | Le client n’a pas pu restaurer la disposition des fenêtres ou l’une de ses fenêtres. | Rétablissez un fichier gumps.xml fonctionnel pour le personnage ou réorganisez les fenêtres. |
| `MUO-1110` | Le client n’a pas pu initialiser la fenêtre graphique ou le moteur de rendu. | Vérifiez le mode graphique et le pilote vidéo, puis rouvrez la fenêtre de jeu. |
| `MUO-1111` | Une erreur s’est produite dans la fenêtre graphique lors du rendu ou de la mise à jour de son état. | Rouvrez la fenêtre graphique. Si l’erreur se reproduit, indiquez dans le rapport l’action qui l’a déclenchée. |
| `MUO-1112` | Une erreur s’est produite lors de la libération des ressources de la fenêtre graphique. | Si la fenêtre ne se rouvre pas, enregistrez un rapport en décrivant comment vous l’avez fermée. |
| `MUO-1113` | La fenêtre graphique ou le processus de session ne répond plus. L’appel bloqué reste inconnu. | Indiquez quand le blocage s’est produit et ce que vous faisiez. Joignez le rapport Windows s’il est disponible. |
| `MUO-1125` | Le client n’a pas pu charger ou afficher la carte du monde sélectionnée. | Vérifiez que les fichiers de carte sont disponibles et indiquez la carte concernée si l’erreur se reproduit. |
| `MUO-1126` | La capture d’écran n’a pas pu être réalisée ou enregistrée. | Vérifiez l’accès au dossier des captures et l’espace disque disponible, puis réessayez. |
| `MUO-1127` | L’arrière-plan de la fenêtre du personnage dans le style BadNewbie masque les icônes de profil et de groupe. | Si cela se reproduit, indiquez le style du bureau et les icônes concernées. |
| `MUO-1128` | La silhouette d’un joueur ou d’une créature reste visible après sa sortie du champ de vision. | Indiquez quelle entité a quitté le champ de vision et quand sa silhouette est restée à l’écran. |
| `MUO-1129` | Un raccourci saisi au clavier ajoute un caractère ou gêne l’utilisation de la souris tant qu’il est maintenu. | Indiquez la touche, le champ actif et le comportement de la souris. |
