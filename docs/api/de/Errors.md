[Українська](../Errors.md) · [Русский](../ru/Errors.md) · [English](../en/Errors.md) · [Deutsch](Errors.md) · [Français](../fr/Errors.md) · [Italiano](../it/Errors.md) · [Español](../es/Errors.md) · [繁體中文](../zh-tw/Errors.md) · [日本語](../ja/Errors.md) · [한국어](../ko/Errors.md)

# Fehler in Manager, Client und Skripten

Suchen Sie die angezeigte Fehlernummer und folgen Sie den beschriebenen Schritten. Tritt der Fehler erneut auf, notieren Sie Nummer, Berichts-ID und vorherigen Schritt. Prüfen Sie den Bericht vor der Weitergabe.

Compilerfehler wie CS1002 stehen im Diagnosebereich der IDE mit Quelldatei und Position.

[API](../Overview.md)

| Fehlernummer | Ursache | Nächster Schritt |
| --- | --- | --- |
| `MUO-1000` | Die genaue Ursache ist noch nicht bekannt. | Speichern Sie einen Fehlerbericht und nennen Sie die auslösende Aktion. |
| `MUO-1001` | Der Kanal Manager–SessionHost ist nicht verfügbar. Die Ursache ist unbekannt. | Aktualisieren Sie den Profilzustand. Speichern Sie bei Wiederholung einen Bericht. |
| `MUO-1002` | Der Manager konnte keinen gültigen Sitzungsstatus lesen. | Aktualisieren Sie das Profil. Speichern Sie bei Wiederholung einen Fehlerbericht. |
| `MUO-1003` | Der Sitzungs- oder Profilzustand hat sich geändert. | Aktualisieren Sie den Zustand und wiederholen Sie die Aktion für die aktuelle Sitzung. |
| `MUO-1004` | Die Sitzung hat die Aktion abgelehnt. | Prüfen Sie die Meldung und den Profilstatus vor einem erneuten Versuch. |
| `MUO-1005` | Die Oberfläche hat einen Fehler gemeldet. Die betroffene Aktion ist unbekannt. | Speichern Sie einen Fehlerbericht und notieren Sie Ihre letzte Aktion. |
| `MUO-1006` | Die Spielverbindung wurde getrennt. Der Initiator ist unbekannt. | Prüfen Sie vor dem erneuten Verbinden die Verbindungs- und Serverprotokolle. |
| `MUO-1007` | Die Gegenstelle hat die Verbindung abgelehnt. | Prüfen Sie Adresse, Port und Verfügbarkeit des Dienstes. |
| `MUO-1008` | Der Servername konnte nicht aufgelöst werden. | Prüfen Sie Servername und DNS-Einstellungen. |
| `MUO-1009` | Die Anfrage hat das Zeitlimit überschritten. Die Ursache ist unbekannt. | Aktualisieren Sie den Zustand und prüfen Sie vor dem erneuten Versuch, ob die Aktion abgeschlossen ist. |
| `MUO-1010` | Die Daten haben die Prüfung nicht bestanden. | Prüfen Sie die ausgewählte Datei und die Versionskompatibilität. Speichern Sie einen Bericht. |
| `MUO-1011` | Eine benötigte Datei oder ein Ordner wurde nicht gefunden. | Prüfen Sie den Pfad und stellen Sie die fehlende Datei wieder her. |
| `MUO-1012` | Windows hat den Zugriff verweigert. | Prüfen Sie die Berechtigungen der angegebenen Datei oder des Ordners. |
| `MUO-1013` | Eine andere Operation hat die Datei gesperrt. | Schließen Sie das Programm, das die Datei verwendet, und versuchen Sie es erneut. |
| `MUO-1014` | Die Anwendung konnte keinen Speicher reservieren. | Prüfen Sie den verfügbaren Speicher und schließen Sie ungenutzte Fenster. |
| `MUO-1015` | Der Compiler hat einen Fehler im Skript gefunden. | Korrigieren Sie die angegebene Zeile, speichern Sie die Datei und starten Sie erneut. |
| `MUO-1016` | Die gemeinsame Karte wurde seit dem Öffnen geändert. | Aktualisieren Sie die Karte und bearbeiten Sie die aktuelle Version. |
| `MUO-1017` | Die Oberfläche konnte in WebView2 nicht gestartet oder geladen werden. | Öffnen Sie den Manager erneut. Speichern Sie bei Wiederholung einen Fehlerbericht. |
| `MUO-1018` | Ein Hintergrundvorgang wurde mit einem Fehler beendet. | Speichern Sie einen Fehlerbericht, wenn der Fehler erneut auftritt oder Ihre Arbeit beeinträchtigt. |
| `MUO-1019` | Eine andere Operation verwendet den gemeinsamen C#-Speicher. | Versuchen Sie es später erneut. Behandeln Sie diesen vorübergehenden Fehler im Skript. |
| `MUO-1020` | Eine erforderliche Einstellung des Spielprofils fehlt oder ist ungültig. | Öffnen Sie die Profileinstellungen und korrigieren Sie das in der Meldung genannte Feld. |
| `MUO-1021` | Das Profil, die Gruppe oder gespeicherte Einstellungen wurden seit dem Öffnen der Ansicht geändert. | Aktualisieren Sie die Manager-Ansicht und übernehmen Sie die Änderung in den aktuellen Einstellungen. |
| `MUO-1022` | Der Manager konnte das Spielfenster für diese Sitzung nicht öffnen. | Prüfen Sie die Meldung und den Profilstatus und versuchen Sie erneut, das Fenster zu öffnen. |
| `MUO-1023` | Der SessionHost dieses Profils konnte nicht starten oder wurde nicht betriebsbereit. | Prüfen Sie, ob das vollständige Manager-Paket installiert ist. Speichern Sie bei Wiederholung einen Fehlerbericht. |
| `MUO-1024` | Der gewählte Grafikclient oder seine Komponente für gemeinsame Sitzungen fehlt oder ist inkompatibel. | Wählen Sie die EXE-Datei aus dem vollständigen Ordner Full_Client oder Client dieser Manager-Version. |
| `MUO-1025` | Der lokale Manager-Dienst konnte den konfigurierten Port nicht binden. | Wählen Sie Auto oder geben Sie in den Manager-Einstellungen einen freien lokalen Port an. |
| `MUO-1026` | Die für den Manager konfigurierte lokale IP-Adresse ist auf diesem Computer nicht verfügbar. | Wählen Sie Auto oder verwenden Sie eine verfügbare Loopback-Adresse dieses Computers. |
| `MUO-1027` | Der Manager konnte eine oder mehrere Sitzungen oder gemeinsame Dienste nicht beenden. | Prüfen Sie die Meldung und die geöffneten Spiel- und IDE-Fenster und wählen Sie erneut Beenden. |
| `MUO-1028` | Die gemeinsame Skript-IDE wartet auf eine Entscheidung zu ungespeicherten Änderungen. | Bearbeiten Sie den Speicherdialog in der IDE und wählen Sie anschließend im Manager erneut Beenden. |
| `MUO-1029` | Der Manager konnte die gespeicherte Anordnung der Fenster oder Bedienfelder nicht wiederherstellen. | Öffnen Sie das betreffende Bedienfeld und ordnen Sie es erneut an. Speichern Sie bei Wiederholung einen Bericht. |
| `MUO-1030` | Der Manager konnte die aktuellen Fenster- oder Bedienfeldeinstellungen nicht erfassen oder speichern. | Überprüfen Sie Schreibrechte und freien Speicherplatz im Manager-Datenordner. Speichern Sie bei Wiederholung einen Bericht. |
| `MUO-1031` | Der Manager konnte seine Protokolle nicht öffnen oder den Diagnosebericht nicht speichern. | Wählen Sie einen beschreibbaren Speicherort mit genügend freiem Platz und versuchen Sie es erneut. |
| `MUO-1032` | Das gespeicherte Passwort für das Spielkonto oder den Proxy ist nicht verfügbar. | Geben Sie das benötigte Passwort in den Profileinstellungen ein und stellen Sie die Verbindung erneut her. |
| `MUO-1033` | Eine andere Manager-Version verwaltet bereits die aktive Sitzung dieses Profils. | Beenden Sie die Sitzung im bisherigen Manager. Stellen Sie dann hier die Verbindung her oder öffnen Sie das Spiel. |
| `MUO-1034` | Die C#-Laufzeit dieser Sitzung ist nicht verfügbar oder wird noch gestartet. | Prüfen Sie den Profilstatus und starten Sie das Skript erneut, sobald die Sitzung bereit ist. |
| `MUO-1050` | Kein registrierter UO-Befehl passt zu diesem Namen und diesen Argumenten. | Prüfen Sie den Aufruf im API-Handbuch. Starten Sie Skriptprozeduren über ihren Einstiegspunkt. |
| `MUO-1051` | Der gemeinsame C#-Compiler fehlt in dieser Installation. | Reparieren Sie die Installation oder stellen Sie den Compiler-Ordner derselben Version wieder her. |
| `MUO-1052` | C#-Compiler und Laufzeit haben unterschiedliche Versionen. | Verwenden Sie Dateien derselben Version und öffnen Sie die Sitzung erneut. |
| `MUO-1053` | Der Compilerdienst lieferte nach mehreren Versuchen kein Ergebnis. | Versuchen Sie es erneut. Speichern Sie bei Wiederholung den Bericht und starten Sie den Dienst neu. |
| `MUO-1054` | Die C#-Assembly im Cache konnte nicht geladen oder geprüft werden. | Starten Sie das Skript erneut. Leeren Sie bei Wiederholung den C#-Cache in den Einstellungen. |
| `MUO-1055` | Die ausgewählte AutoLoad-Datei oder ihr Ordner fehlt. | Wählen Sie eine vorhandene Datei oder stellen Sie sie im Skriptordner wieder her. |
| `MUO-1056` | Die ausgewählte AutoLoad-Datei konnte nicht gelesen werden. | Prüfen Sie den Dateizugriff und laden Sie die Datei erneut. |
| `MUO-1057` | Das Skript enthält keine Prozedur mit diesem Namen. | Prüfen Sie den Namen und speichern Sie die Prozedur in der ausgewählten Datei. |
| `MUO-1058` | Mehrere Prozeduren haben den angeforderten Namen. | Vergeben Sie eindeutige Namen oder wählen Sie die gewünschte Deklaration. |
| `MUO-1059` | Die Prozedur lässt sich mit diesen Einstellungen nicht starten. | Prüfen Sie das Validierungsergebnis, die Sichtbarkeit und die Pflichtargumente. |
| `MUO-1060` | Eine C#-Abhängigkeit wurde während der Kompilierung geändert. | Speichern Sie die Abhängigkeiten und kompilieren Sie erneut. |
| `MUO-1061` | Das .NET SDK konnte das C#-Projekt nicht erstellen. | Lesen Sie die MSBuild-Ausgabe und beheben Sie den gemeldeten Fehler. |
| `MUO-1062` | Die Prüfung des C#-Projekts hat das Zeitlimit überschritten. | Prüfen Sie die Paketwiederherstellung und Build-Aufgaben und versuchen Sie es erneut. |
| `MUO-1063` | Die C#-IDE hat keine passende Node.js-Version gefunden. | Installieren Sie eine unterstützte Node.js-Version für x64 und öffnen Sie die IDE erneut. |
| `MUO-1064` | Dateien des Eclipse-Theia-Backends fehlen. | Reparieren Sie die Installation mit derselben Version. |
| `MUO-1065` | Der UO-Befehl ist registriert, aber in diesem Client nicht implementiert. | Suchen Sie im API-Handbuch nach einem unterstützten Befehl. |
| `MUO-1067` | Das Skript wurde wegen einer unbehandelten Ausnahme beendet. | Prüfen Sie die Ausnahme und die angegebene Quelltextstelle in der IDE. |
| `MUO-1068` | Die zum Starten des Compilers nötige dotnet.exe wurde nicht gefunden. | Installieren oder reparieren Sie die kompatible .NET-Laufzeit. |
| `MUO-1100` | Der Spielclient wurde durch einen unerwarteten Fehler der Spiel-Engine beendet. | Speichern Sie den Fehlerbericht und geben Sie an, was Sie unmittelbar vor dem Fehler getan haben. |
| `MUO-1101` | Der gewählte Ultima-Online-Datenordner ist nicht zugänglich oder enthält keine tiledata.mul. | Wählen Sie den Spieldatenordner und stellen Sie sicher, dass tiledata.mul vorhanden und lesbar ist. |
| `MUO-1102` | Die Clientversion konnte weder aus den Einstellungen noch aus client.exe ermittelt werden. | Stellen Sie die vom Server verlangte Version ein und prüfen Sie die gewählte client.exe. |
| `MUO-1103` | Der Client konnte eine benötigte Spieldatendatei nicht finden. | Prüfen Sie, ob die Spieldateien im ausgewählten Ordner vollständig sind. |
| `MUO-1104` | Eine Spieldatendatei konnte nicht im erwarteten Format gelesen werden. | Prüfen Sie, ob die Dateien vollständig sind und zur ausgewählten Clientversion passen. |
| `MUO-1105` | Der Client konnte eine Einstellungsdatei nicht lesen oder speichern. | Prüfen Sie die Ordnerberechtigungen und stellen Sie bei Bedarf eine gültige Einstellungsdatei wieder her. |
| `MUO-1106` | Der Client konnte eine gespeicherte Fensteranordnung oder eines ihrer Fenster nicht wiederherstellen. | Stellen Sie eine funktionierende gumps.xml für die Spielfigur wieder her oder ordnen Sie die Fenster erneut an. |
| `MUO-1110` | Das Grafikfenster oder die Grafikdarstellung konnte nicht initialisiert werden. | Prüfen Sie den Grafikmodus und den Grafiktreiber. Öffnen Sie anschließend das Spielfenster erneut. |
| `MUO-1111` | Beim Zeichnen eines Bildes oder Aktualisieren des Grafikfensters ist ein Fehler aufgetreten. | Öffnen Sie das Grafikfenster erneut. Geben Sie im Bericht an, welche Aktion den Fehler ausgelöst hat, falls er wiederholt auftritt. |
| `MUO-1112` | Beim Freigeben der Ressourcen des Grafikfensters ist ein Fehler aufgetreten. | Falls sich das Fenster nicht erneut öffnen lässt, speichern Sie einen Bericht und beschreiben Sie, wie Sie es geschlossen haben. |
| `MUO-1113` | Das Grafikfenster oder der Sitzungsprozess reagiert nicht. Der blockierte Aufruf ist unbekannt. | Notieren Sie den Zeitpunkt und die letzte Aktion. Fügen Sie einen vorhandenen Windows-Bericht bei. |
| `MUO-1125` | Der Client konnte die gewählte Weltkarte nicht laden oder zeichnen. | Prüfen Sie die Kartendateien und nennen Sie bei erneutem Auftreten die betroffene Karte. |
| `MUO-1126` | Der Screenshot konnte nicht erstellt oder gespeichert werden. | Prüfen Sie den Zugriff auf den Screenshot-Ordner und den freien Speicherplatz. Versuchen Sie es danach erneut. |
| `MUO-1127` | Der Hintergrund des Charakterfensters im BadNewbie-Stil verdeckt die Symbole für Profil und Gruppe. | Falls es erneut auftritt, geben Sie den Desktop-Stil und die betroffenen Symbole an. |
| `MUO-1128` | Die Silhouette eines Spielers oder einer Kreatur bleibt nach dem Verlassen des Sichtbereichs sichtbar. | Notieren Sie, welche Figur den Sichtbereich verlassen hat und wann ihre Silhouette auf dem Bildschirm blieb. |
| `MUO-1129` | Eine belegte Tastenkombination fügt Text ein oder stört die Maus, solange sie gedrückt gehalten wird. | Geben Sie die Taste, das aktive Feld und die Veränderung der Mausbedienung an. |
