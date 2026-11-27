[Українська](../Errors.md) · [Русский](../ru/Errors.md) · [English](../en/Errors.md) · [Deutsch](../de/Errors.md) · [Français](../fr/Errors.md) · [Italiano](Errors.md) · [Español](../es/Errors.md) · [繁體中文](../zh-tw/Errors.md) · [日本語](../ja/Errors.md) · [한국어](../ko/Errors.md)

# Errori di Manager, del client e degli script

Cerca il numero mostrato con l’errore e segui le indicazioni. Se si ripete, conserva il numero, l’identificativo del rapporto e l’azione che l’ha preceduto. Controlla il rapporto prima di condividerlo.

I codici del compilatore, come CS1002, si trovano nel pannello di diagnostica dell’IDE con file e posizione.

[API](../Overview.md)

| Numero errore | Causa | Cosa fare |
| --- | --- | --- |
| `MUO-1000` | La causa esatta non è ancora stata accertata. | Salva un rapporto di errore e indica l’azione che l’ha provocato. |
| `MUO-1001` | Il canale Manager–SessionHost non è disponibile. La causa è sconosciuta. | Aggiorna lo stato del profilo. Salva un rapporto se l’errore si ripete. |
| `MUO-1002` | Il gestore non ha potuto leggere uno stato valido della sessione. | Aggiorna il profilo. Se l’errore si ripete, salva un rapporto. |
| `MUO-1003` | Lo stato della sessione o del profilo è cambiato. | Aggiorna lo stato e ripeti l’azione per la sessione corrente. |
| `MUO-1004` | La sessione ha rifiutato l’azione. | Controlla il messaggio e lo stato del profilo prima di riprovare. |
| `MUO-1005` | L’interfaccia ha segnalato un errore. L’azione interessata è sconosciuta. | Salva un rapporto e annota l’azione in corso. |
| `MUO-1006` | La connessione al gioco è stata chiusa. L’iniziatore è sconosciuto. | Controlla i registri della connessione e del server prima di riconnetterti. |
| `MUO-1007` | La destinazione ha rifiutato la connessione. | Controlla indirizzo, porta e disponibilità del servizio. |
| `MUO-1008` | Non è stato possibile risolvere il nome del server. | Controlla il nome del server e le impostazioni DNS. |
| `MUO-1009` | La richiesta è scaduta. La causa del ritardo è sconosciuta. | Aggiorna lo stato e verifica se l’azione è terminata prima di riprovare. |
| `MUO-1010` | I dati non hanno superato la convalida. | Controlla il file selezionato e la compatibilità delle versioni. Salva un rapporto. |
| `MUO-1011` | Un file o una cartella necessari non sono stati trovati. | Controlla il percorso e ripristina il file mancante. |
| `MUO-1012` | Windows ha negato l’accesso. | Controlla le autorizzazioni del file o della cartella indicati. |
| `MUO-1013` | Un’altra operazione ha bloccato il file. | Chiudi il programma che usa il file e riprova. |
| `MUO-1014` | L’applicazione non ha potuto allocare memoria. | Controlla la memoria disponibile e chiudi le finestre inutilizzate. |
| `MUO-1015` | Il compilatore ha rilevato un errore nello script. | Correggi la riga indicata, salva il file e riprova. |
| `MUO-1016` | La mappa condivisa è cambiata dopo l’apertura. | Aggiorna la mappa e applica la modifica alla versione corrente. |
| `MUO-1017` | Impossibile avviare o caricare l’interfaccia in WebView2. | Riapri il gestore. Se l’errore si ripete, salva un rapporto. |
| `MUO-1018` | Un’operazione in background si è conclusa con un errore. | Salva un rapporto se l’errore si ripete o ostacola il lavoro. |
| `MUO-1019` | Un’altra operazione sta usando l’archivio C# condiviso. | Riprova più tardi. Gestisci questo errore temporaneo nello script. |
| `MUO-1020` | Un’impostazione obbligatoria del profilo di gioco è mancante o non valida. | Apri le impostazioni del profilo e correggi il campo indicato nel messaggio. |
| `MUO-1021` | Il profilo, il gruppo o le impostazioni salvate sono cambiati dopo l’apertura di questa vista. | Aggiorna la vista del gestore e applica la modifica alle impostazioni correnti. |
| `MUO-1022` | Il gestore non ha potuto aprire la finestra di gioco per questa sessione. | Controlla il messaggio e lo stato del profilo, quindi riprova ad aprire la finestra. |
| `MUO-1023` | Il SessionHost del profilo non si è avviato o non è diventato operativo. | Verifica che sia installato il pacchetto completo del gestore. Se il problema si ripete, salva un rapporto. |
| `MUO-1024` | Il client grafico selezionato o il relativo componente di sessione condivisa è mancante o incompatibile. | Seleziona l’eseguibile dalla cartella completa Full_Client o Client per questa versione del gestore. |
| `MUO-1025` | Il servizio locale del gestore non è riuscito a usare la porta configurata. | Seleziona Auto oppure indica una porta locale libera nelle impostazioni del gestore. |
| `MUO-1026` | L’indirizzo IP locale configurato per il gestore non è disponibile su questo computer. | Seleziona Auto oppure usa un indirizzo di loopback disponibile su questo computer. |
| `MUO-1027` | Il gestore non ha potuto chiudere una o più sessioni o servizi condivisi. | Controlla il messaggio e le finestre di gioco o dell’IDE, quindi scegli di nuovo Esci. |
| `MUO-1028` | L’IDE condiviso degli script attende una decisione sulle modifiche non salvate. | Rispondi nella finestra di salvataggio dell’IDE, poi scegli di nuovo Esci nel gestore. |
| `MUO-1029` | Il gestore non ha potuto ripristinare la disposizione salvata di finestre o pannelli. | Riapri il pannello interessato e sistemalo di nuovo. Se il problema si ripete, salva un rapporto. |
| `MUO-1030` | Il gestore non ha potuto acquisire o salvare le impostazioni correnti di finestre o pannelli. | Controlla i permessi di scrittura e lo spazio libero nella cartella dati del gestore. Se il problema si ripete, salva un rapporto. |
| `MUO-1031` | Il gestore non ha potuto aprire i registri o salvare il rapporto diagnostico. | Scegli una destinazione scrivibile con spazio sufficiente e riprova. |
| `MUO-1032` | La password salvata per l’account di gioco o il proxy non è disponibile. | Inserisci la password richiesta nelle impostazioni del profilo e riprova a connetterti. |
| `MUO-1033` | Un’altra versione del gestore controlla già la sessione attiva del profilo. | Chiudi la sessione nel gestore precedente, poi connettiti o apri la finestra di gioco in questa versione. |
| `MUO-1034` | L’ambiente di esecuzione C# della sessione non è disponibile o si sta ancora avviando. | Controlla lo stato del profilo e riavvia lo script quando la sessione è pronta. |
| `MUO-1050` | Nessun comando UO registrato corrisponde al nome e agli argomenti. | Controlla la chiamata nel manuale API. Avvia le procedure dal loro punto di ingresso. |
| `MUO-1051` | Il compilatore C# condiviso manca in questa installazione. | Ripara l’installazione o ripristina la cartella Compiler della stessa versione. |
| `MUO-1052` | Il compilatore e il runtime C# hanno versioni diverse. | Usa i file della stessa versione e riapri la sessione. |
| `MUO-1053` | Il servizio di compilazione non ha restituito il risultato dopo più tentativi. | Riprova. Se succede di nuovo, salva il rapporto e riavvia il servizio. |
| `MUO-1054` | Impossibile ottenere o verificare l’assembly C# nella cache. | Riprova a eseguire lo script. Se succede di nuovo, svuota la cache C# dalle impostazioni. |
| `MUO-1055` | Il file AutoLoad selezionato o la sua cartella non esistono. | Seleziona un file esistente o ripristinalo nella cartella degli script. |
| `MUO-1056` | Impossibile leggere il file AutoLoad selezionato. | Controlla l’accesso al file e ripeti il caricamento. |
| `MUO-1057` | Lo script non contiene una procedura con il nome richiesto. | Controlla il nome e salva la procedura nel file selezionato. |
| `MUO-1058` | Più procedure hanno il nome richiesto. | Assegna nomi distinti o seleziona la dichiarazione desiderata. |
| `MUO-1059` | Impossibile avviare la procedura con questi parametri. | Controlla il risultato della convalida, la visibilità e gli argomenti obbligatori. |
| `MUO-1060` | Una dipendenza C# è cambiata durante la compilazione. | Salva le dipendenze e ripeti la compilazione. |
| `MUO-1061` | L’SDK .NET non è riuscito a compilare il progetto C#. | Leggi l’output di MSBuild e correggi l’errore segnalato. |
| `MUO-1062` | La convalida del progetto C# ha superato il limite di tempo. | Controlla il ripristino dei pacchetti e le attività di compilazione, poi riprova. |
| `MUO-1063` | L’IDE C# non ha trovato una versione compatibile di Node.js. | Installa una versione supportata di Node.js x64 e riapri l’IDE. |
| `MUO-1064` | Mancano i file del backend di Eclipse Theia. | Ripara l’installazione usando la stessa versione. |
| `MUO-1065` | Il comando UO è registrato ma non implementato in questo client. | Cerca un comando supportato nel manuale API. |
| `MUO-1067` | Lo script si è interrotto per un’eccezione non gestita. | Controlla l’eccezione e la posizione indicata nell’IDE. |
| `MUO-1068` | Non è stato trovato dotnet.exe, necessario per avviare il compilatore. | Installa o ripara il runtime .NET compatibile. |
| `MUO-1100` | Il client di gioco si è arrestato per un errore imprevisto del motore. | Salva la segnalazione e indica cosa stavi facendo subito prima dell’errore. |
| `MUO-1101` | La cartella dati di Ultima Online selezionata non è accessibile oppure non contiene tiledata.mul. | Seleziona la cartella dati del gioco e verifica che tiledata.mul sia presente e leggibile. |
| `MUO-1102` | Impossibile determinare la versione del client dalle impostazioni o da client.exe. | Imposta la versione richiesta dal server e controlla il file client.exe selezionato. |
| `MUO-1103` | Il client non ha trovato un file di dati di gioco necessario. | Verifica che i dati di gioco nella cartella selezionata siano completi. |
| `MUO-1104` | Un file di dati di gioco non è stato letto nel formato previsto. | Verifica che i file di gioco siano completi e corrispondano alla versione selezionata. |
| `MUO-1105` | Il client non è riuscito a leggere o salvare un file delle impostazioni. | Controlla i permessi della cartella e ripristina una copia valida del file se è danneggiato. |
| `MUO-1106` | Il client non è riuscito a ripristinare la disposizione delle finestre o una delle finestre salvate. | Ripristina un file gumps.xml funzionante per il personaggio oppure disponi di nuovo le finestre. |
| `MUO-1110` | Il client non è riuscito a inizializzare la finestra grafica o il motore di rendering. | Controlla la modalità grafica e il driver video, quindi riapri la finestra di gioco. |
| `MUO-1111` | Si è verificato un errore nel disegno di un fotogramma o nell’aggiornamento della finestra grafica. | Riapri la finestra. Se l’errore si ripete, indica nella segnalazione l’azione che lo provoca. |
| `MUO-1112` | Si è verificato un errore durante il rilascio delle risorse della finestra grafica. | Se la finestra non si riapre, salva una segnalazione e descrivi come l’hai chiusa. |
| `MUO-1113` | La finestra grafica o il processo della sessione non risponde più. La chiamata bloccata non è nota. | Indica quando è avvenuto il blocco e cosa stavi facendo. Allega la segnalazione di Windows, se disponibile. |
| `MUO-1125` | Il client non è riuscito a caricare o visualizzare la mappa del mondo selezionata. | Controlla la disponibilità dei file delle mappe e segnala la mappa interessata se l’errore si ripete. |
| `MUO-1126` | Impossibile acquisire o salvare la schermata. | Controlla i permessi e lo spazio disponibile nella cartella delle schermate, quindi riprova. |
| `MUO-1127` | Lo sfondo della finestra del personaggio in stile BadNewbie copre le icone del profilo e del gruppo. | Se accade di nuovo, indica lo stile e quali icone sono scomparse. |
| `MUO-1128` | La sagoma di un giocatore o di una creatura rimane visibile dopo che esce dal campo visivo. | Indica quale entità è uscita dal campo visivo e quando la sua sagoma è rimasta sullo schermo. |
| `MUO-1129` | Una scorciatoia assegnata inserisce testo o interferisce con il mouse quando resta premuta. | Indica il tasto, il campo attivo e cosa cambia nell’uso del mouse. |
