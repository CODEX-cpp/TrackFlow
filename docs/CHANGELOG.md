# Changelog

Ogni versione ha una sezione `### it` e una `### en` — l'app mostra solo
quella della lingua attiva, per la versione in esecuzione (vedi
`src-tauri/src/about.rs`, che scarica questo file da GitHub Pages).
Non toccare questo formato senza aggiornare anche quel parser.

## 0.1.30

### it
- VPN Enodia: il watcher ora legge anche il nuovo formato delle righe di cronologia di Enodia (lo stesso file può contenerne di vecchie e nuove) e cerca il servizio e la cartella con il nome attuale di Enodia. Al primo avvio con questa versione rilegge tutta la cronologia di Enodia, quindi compaiono anche le sessioni passate non ancora registrate.
- VPN Enodia: se una connessione cade mentre si sta ricollegando, Enodia scrive solo "collegamento non riuscito"; ora questo chiude la sessione che risultava ancora aperta invece di lasciarla aperta all'infinito.

### en
- Enodia VPN: the watcher now also reads Enodia's new history line format (the same file can contain old and new lines) and looks for the service and folder under Enodia's current name. On the first start with this version it re-reads Enodia's whole history, so past sessions that were not yet recorded show up too.
- Enodia VPN: when a connection drops while reconnecting, Enodia writes only "connection failed"; this now closes the session that was still shown as open instead of leaving it open forever.

## 0.1.29

### it
- Nuovo programma VPN supportato: Enodia. Le sessioni VPN di Enodia (anche più connessioni insieme) compaiono in "Top clienti VPN" e nella Timeline con il nome del cliente, come già per OpenVPN Connect e ZyWALL. Se la connessione è già attiva all'avvio di TrackFlow viene presa in carico da subito, e se Enodia si chiude senza disconnettersi la sessione si chiude da sola.
- Le app non riconosciute non mostrano più l'estensione ".exe" nel nome (per esempio "Lemora" invece di "Lemora.exe"), anche negli elenchi delle Impostazioni.

### en
- New VPN program supported: Enodia. Enodia VPN sessions (including several connections at once) now appear in "Top VPN clients" and in the Timeline with the client's name, as already happens for OpenVPN Connect and ZyWALL. If a connection is already active when TrackFlow starts it is picked up right away, and if Enodia is closed without disconnecting the session closes by itself.
- Unrecognized apps no longer show the ".exe" extension in their name (for example "Lemora" instead of "Lemora.exe"), including in the Settings lists.

## 0.1.28

### it
- Il modulo "Uso Claude" ora raggruppa le sessioni di Claude Desktop per chat, con il nome che la chat ha nell'app (anche se rinominata): le sessioni riprese o duplicate della stessa chat finiscono sotto un'unica voce. Le chat senza cartella di progetto appaiono come "Chat senza cartella" con la data.
- Le sessioni già registrate in passato con il vecchio nome (cartella o titolo automatico) vengono riallineate da sole al nome attuale della chat, man mano che arrivano nuovi dati. Se due chat usano la stessa cartella non si può sapere a quale appartenga un evento vecchio, quindi in quel caso resta com'è.
- Corretto "Claude Desktop (finestra)": contava anche il tempo già attribuito a una chat, quindi cresceva senza dire per cosa. Ora resta solo il tempo con la finestra di Claude in primo piano e nessuna chat attiva.
- Corretta la Timeline: un evento che non è attività (la schermata di blocco del PC, o una VPN rimasta connessa tutta la notte) faceva partire il giorno da ore prima del lavoro vero, con la barra AFK rossa fino all'arrivo. Ora la giornata parte dalla prima attività reale.
- Chat con l'assistente AI (Claude, abbonamento Desktop): corretto il caso in cui TrackFlow non trovava Claude Desktop installata (le versioni recenti lo mettono in una sottocartella in più) e il caso in cui risultava "collegato" senza esserlo. Lo stato ora viene chiesto a Claude stesso e, se manca l'accesso, basta premere "Accedi" in Impostazioni → Agente AI (niente più comandi da copiare a mano).

### en
- The "Claude Usage" module now groups Claude Desktop sessions by chat, using the name the chat has in the app (even if renamed): resumed or duplicated sessions of the same chat end up under a single entry. Chats without a project folder show as "Chat senza cartella" with the date.
- Sessions recorded in the past under the old name (folder or automatic title) are realigned automatically to the chat's current name as new data arrives. If two chats share the same folder there is no way to tell which one an old event belongs to, so it is left as it is.
- Fixed "Claude Desktop (finestra)": it also counted time already attributed to a chat, so it kept growing without saying what for. Now only the time with the Claude window in the foreground and no active chat remains.
- Fixed the Timeline: an event that is not activity (the PC lock screen, or a VPN left connected overnight) made the day start hours before the real work, with the AFK bar red until you arrived. Now the day starts at the first real activity.
- AI assistant chat (Claude, Desktop subscription): fixed the case where TrackFlow could not find an installed Claude Desktop (recent versions put it one folder deeper) and the case where it showed as "signed in" without being so. The status is now asked to Claude itself and, if sign-in is missing, you just press "Sign in" in Settings → AI Agent (no more commands to copy by hand).

## 0.1.27

### it
- Corretto un consumo di memoria anomalo del processo webview durante l'uso prolungato (poteva arrivare a 2-3GB e bloccare l'interfaccia): la Timeline e i moduli della Home continuavano ad aggiornarsi in sottofondo anche a finestra nascosta nella system tray, senza mai fermarsi.
- Corretto un bug per cui il modulo "Top clienti VPN" poteva restare in un ciclo infinito di aggiornamento quando non aveva dati, causando un accumulo di richieste e un rallentamento generale dell'app.
- Riduzione del consumo di RAM a riposo: dopo qualche secondo di inattività l'app ora libera esplicitamente la memoria non più necessaria (nessun impatto su velocità o aspetto, torna normale al primo movimento del mouse).

### en
- Fixed an abnormal memory usage of the webview process during prolonged use (it could reach 2-3GB and freeze the interface): the Timeline and Home modules kept refreshing in the background even while the window was hidden in the system tray, and never stopped.
- Fixed a bug where the "Top VPN clients" module could get stuck in an infinite refresh loop when it had no data, piling up requests and slowing the whole app down.
- Reduced idle RAM usage: after a few seconds of inactivity the app now explicitly releases memory it no longer needs (no impact on speed or appearance, back to normal at the first mouse move).

## 0.1.26

### it
- Il modulo VoiSpeed è stato disattivato in questa versione per un problema che ne compromette l'affidabilità. Chi lo aveva attivo se lo ritroverà disattivato e il pulsante di attivazione non è disponibile. Verrà riabilitato una volta risolto.
- Novità: nella lista "Vedi elenco completo" dei moduli Applicazioni principali, Titoli finestra principali e File Excel principali, cliccando una voce si apre di fianco lo stesso popup di dettaglio della Timeline (foto, orari, elenco cronologico "durante questo blocco"); i due popup restano affiancati e cliccando altre voci cambia solo il contenuto del dettaglio, senza chiudere e riaprire.
- Corretto un bug per cui, con più file Excel aperti, cliccare un singolo titolo Excel in "Titoli finestra principali" evidenziava tutta la corsia Excel nella Timeline invece del solo file di quel titolo.
- Corretto un bug grafico per cui il popup "Vedi elenco completo" di un modulo Home poteva aprirsi fuori posto e sovrapposto agli altri moduli quando il modulo era già espanso.

### en
- The VoiSpeed module has been turned off in this version due to an issue affecting its reliability. If you had it enabled it will now be disabled, and the enable button is unavailable. It will be re-enabled once the issue is fixed.
- New: in the "See full list" popup of the Top Applications, Top Window Titles and Top Excel Files modules, clicking a row opens the same detail popup as the Timeline right beside it (screenshots, times, the chronological "during this block" list); the two popups stay side by side, and clicking other rows just swaps the detail content instead of closing and reopening.
- Fixed a bug where, with multiple Excel files open, clicking a single Excel window title in "Top Window Titles" highlighted the whole Excel lane in the Timeline instead of just that title's file.
- Fixed a visual bug where a Home module's "See full list" popup could open misplaced and overlapping the other modules when the module was already expanded.

## 0.1.25

### it
- Sezione Screenshot completamente ridisegnata: il riepilogo foto nel dettaglio di un blocco, la galleria (schede "Cronologica"/"Per finestra") e il visualizzatore a schermo intero hanno ora un design più pulito, con una nuova timeline trascinabile in basso nel visualizzatore per saltare rapidamente da una foto all'altra.
- **Nuova funzionalità**: Esportazione/Importazione dati (pagina Watchers) — porta su un altro PC (o tieni come backup) eventi tracciati, impostazioni generali, progetti, moduli e disposizione della Home, icone/nomi riconosciuti delle app e la cronologia AFK (quando e quanto sei stato assente), scegliendo quali sezioni includere; gli screenshot restano sempre esclusi (troppo pesanti). L'importazione evita duplicati anche se ripetuta più volte.
- Corretto un bug per cui, in Home, cliccare un titolo nel modulo "Uso Claude" selezionava sempre l'intera corsia Claude nella Timeline invece del solo titolo cliccato.
- La barra AFK sopra la Timeline (l'andamento presenza/assenza della giornata) ora si ingrandisce e mostra un popup con l'orario di inizio/fine al passaggio del mouse, come i blocchi della Timeline.
- Corretto un bug per cui cliccando, trascinando o muovendo il mouse dentro la Timeline il testo delle etichette (nomi app, titoli) poteva rimanere selezionato come un normale testo.
- Watcher personalizzati: eliminare un watcher ora elimina anche il modulo collegato in Home, che prima restava vuoto per sempre.
- Corretto un bug per cui l'opzione "app sempre attive" (Impostazioni) non funzionava per app il cui eseguibile non è tutto minuscolo (es. Excel/EXCEL.EXE) — il confronto ora ignora maiuscole/minuscole.
- Excel: il tracciamento di un file aperto ora appare subito nella Timeline invece di comparire solo alla chiusura del file; corretti anche due bug di riconoscimento titoli (la finestra di caricamento "Apertura" trattata come un file vero, e più indicatori di modalità concatenati come "[Gruppo] [Sola lettura]" che facevano apparire lo stesso file come file diversi).
- Rilevamento inattività (AFK) e Finestra attiva: la loro configurazione ora vive nella cartella dati di TrackFlow invece che in una cartella condivisa di una vera installazione di ActivityWatch — migrata automaticamente al primo avvio, senza perdere personalizzazioni già fatte (es. il timeout AFK). Ripulita anche una cartella orfana lasciata da versioni precedenti.
- Impostazioni → Sviluppatore: rimossa la scorciatoia "Cartella database", che per un bug apriva una cartella estranea (di una vera installazione ActivityWatch, mai usata da TrackFlow) invece del vero database dell'app.
- L'assistente AI di TrackFlow (chat e categorizzazione automatica) non genera più righe fasulle nella corsia Claude della Timeline per le proprie sessioni interne.

### en
- Completely redesigned Screenshot section: the photo summary in a block's detail, the gallery ("Chronological"/"By window" tabs) and the full-screen viewer all have a cleaner design now, with a new draggable timeline at the bottom of the viewer to quickly jump between photos.
- **New feature**: Data export/import (Watchers page) — take to another PC (or keep as a backup) tracked events, general settings, projects, Home modules and layout, recognized app icons/names, and AFK history (when and how long you were away), choosing which sections to include; screenshots are always excluded (too heavy). Re-importing avoids duplicates even if run more than once.
- Fixed a bug where, in Home, clicking a title in the "Claude Usage" module always selected the entire Claude lane in the Timeline instead of just the clicked title.
- The AFK bar above the Timeline (the day's presence/absence shape) now enlarges and shows a popup with the start/end time on hover, just like Timeline blocks.
- Fixed a bug where clicking, dragging or moving the mouse inside the Timeline could leave label text (app names, titles) selected like ordinary text.
- Custom watchers: deleting a watcher now also deletes its linked Home module, which used to stay empty forever.
- Fixed a bug where the "always active apps" option (Settings) didn't work for apps whose executable isn't all lowercase (e.g. Excel/EXCEL.EXE) — the comparison is now case-insensitive.
- Excel: tracking an open file now shows up in the Timeline right away instead of only appearing when the file is closed; also fixed two title-recognition bugs (the "Opening" splash window treated as a real file, and multiple concatenated mode indicators like "[Shared] [Read-only]" making the same file show up as different files).
- AFK detection and Active window: their configuration now lives in TrackFlow's own data folder instead of a shared folder from a real ActivityWatch installation — migrated automatically on first launch, without losing customizations already made (e.g. the AFK timeout). Also cleaned up a leftover orphan folder from previous versions.
- Settings → Developer: removed the "Database folder" shortcut, which due to a bug opened an unrelated folder (from a real ActivityWatch installation, never used by TrackFlow) instead of the app's real database.
- TrackFlow's own AI assistant (chat and automatic categorization) no longer creates fake rows in the Timeline's Claude lane for its own internal sessions.

## 0.1.24

### it
- Excel: corretto un bug per cui finestre di utilità come "Trova e sostituisci" venivano tracciate come se fossero file veri, comparendo come righe fasulle nella corsia Excel della Timeline.
- Impostazioni → Agente AI: con il provider "Claude (abbonamento Desktop)", ora viene rilevato se manca ancora un login separato del componente usato da TrackFlow (indipendente da quello dell'app Claude Desktop stessa) — con istruzioni passo-passo e un comando pronto da copiare, invece di scoprirlo solo con un errore poco chiaro nella chat.
- La chat dell'assistente AI mostra ora un messaggio comprensibile (con collegamento diretto alle impostazioni) quando quel collegamento non è ancora completo, invece del messaggio grezzo del componente sottostante.
- Impostazioni → Sviluppatore → Stato watcher: nuovo interruttore "Log dettagliato" per il watcher Excel — registra in un file dedicato (separato dal log generale) tutto il possibile su ogni finestra Excel rilevata (titolo, tipo di finestra, versione, stato), con un pulsante per aprirlo subito; utile per indagare eventuali problemi di tracciamento durante un uso reale.
- La tendina delle Impostazioni nel menu laterale ora si richiude da sola quando si torna a un'altra pagina, invece di restare aperta.

### en
- Excel: fixed a bug where utility windows like "Find and Replace" were tracked as if they were real files, showing up as fake rows in the Excel Timeline lane.
- Settings → AI Agent: with the "Claude (Desktop subscription)" provider, TrackFlow now detects when the component it uses still needs its own separate sign-in (independent from signing into the Claude Desktop app itself) — with step-by-step instructions and a ready-to-copy command, instead of only surfacing as an unclear error in the chat.
- The AI assistant chat now shows a clear message (with a direct link to settings) when that sign-in isn't complete yet, instead of the underlying component's raw error text.
- Settings → Developer → Watcher status: new "Detailed log" toggle for the Excel watcher — logs everything possible about every detected Excel window (title, window type, version, state) to its own dedicated file (separate from the general log), with a button to open it right away; useful for investigating tracking issues during real use.
- The Settings dropdown in the side menu now collapses on its own when you navigate away to another page, instead of staying open.

## 0.1.23

### it
- Corretto un bug per cui la chat con l'assistente AI restava bloccata con il messaggio "serve prima una chiave API" anche con il provider "Claude (abbonamento Desktop)" correttamente collegato — quel provider non ha mai bisogno di una chiave, ma il controllo la richiedeva comunque.
- Corretto un bug per cui la categorizzazione automatica delle app non scattava mai con il provider "Claude (abbonamento Desktop)" — stessa causa del bug sopra, ma nella logica di categorizzazione, che ora funziona con entrambi i provider.
- Screenshot: ora organizzati automaticamente in una sottocartella per ogni giorno ("gg.mm.yyyy") invece di finire tutti insieme nella stessa cartella; gli screenshot già esistenti vengono ordinati da soli al primo avvio dopo l'aggiornamento, senza bisogno di alcuna azione manuale.

### en
- Fixed a bug where the AI assistant chat stayed stuck on "an API key is needed first" even with the "Claude (Desktop subscription)" provider correctly connected — that provider never needs a key, but the check required one anyway.
- Fixed a bug where automatic app categorization never ran with the "Claude (Desktop subscription)" provider — same root cause as the bug above, but in the categorization logic, which now works with both providers.
- Screenshots: now automatically organized into a per-day subfolder ("dd.mm.yyyy") instead of all landing in the same folder; existing screenshots are sorted automatically on the first launch after updating, no manual action needed.

## 0.1.21

### it
- **Nuova opzione per l'assistente AI**: usa l'abbonamento Claude Pro/Max già attivo su Claude Desktop invece di una chiave API Anthropic a consumo (Impostazioni → Agente AI → "Claude (abbonamento Desktop)") — nessuna chiave da procurarsi, stessi strumenti e le stesse limitazioni di sicurezza di prima (nessun accesso a file o comandi del sistema). Ora è l'opzione proposta di default a chi non ha ancora configurato nulla. La sessione resta attiva tra un messaggio e l'altro della stessa conversazione, così solo il primo messaggio paga il costo di avvio.
- Corretto un bug per cui, disattivando il watcher Excel dedicato, l'attività su Excel spariva del tutto dalla Timeline invece di tornare visibile nella corsia Generale come qualunque altra app.
- Il modulo Home "File Excel principali" mostra ora una classifica anche a watcher Excel disattivato, ricavata dai titoli delle finestre tracciate dal watcher generico invece di restare vuoto.

### en
- **New AI assistant option**: use the Claude Pro/Max subscription already active on Claude Desktop instead of a pay-per-token Anthropic API key (Settings → AI Agent → "Claude (Desktop subscription)") — no key to get, same tools and the same security restrictions as before (no access to files or system commands). Now the default option offered to anyone who hasn't configured anything yet. The session stays alive between messages of the same conversation, so only the first message pays the process startup cost.
- Fixed a bug where disabling the dedicated Excel watcher made Excel activity disappear entirely from the Timeline instead of showing up in the general lane like any other app.
- The Home "Top Excel Files" module now shows a ranking even with the Excel watcher disabled, derived from window titles tracked by the generic watcher instead of staying empty.

## 0.1.20

### it
- Cambiare giorno nella Timeline e nei moduli della Home è ora molto più veloce e fluido, specialmente scorrendo rapidamente tra più giorni: i giorni già visti restano pronti in memoria, e i moduli aggiornano i valori sul posto invece di sparire e riapparire ad ogni cambio.
- Corretto un bug per cui, lasciando l'app aperta a cavallo della mezzanotte, Home/Timeline/Moduli restavano bloccati sui dati del giorno precedente anche se la barra in alto mostrava già "Oggi".
- Corretto un bug segnalato da un utente (**@pupontech**, issue [#2](https://github.com/CODEX-cpp/TrackFlow/issues/2)) per cui il menu dell'icona nella barra delle applicazioni restava sempre in italiano, ignorando la lingua scelta nell'app — ora segue subito la lingua, senza bisogno di riavviare.
- Screenshot: corretta una drastica perdita di qualità con più monitor o uno schermo molto grande (ora la riduzione è proporzionata all'area totale, non più concentrata su un solo lato); alzata anche la qualità di base, prima i testi di dimensione media non si leggevano bene.
- Impostazioni → Screenshot: nuovo interruttore per catturare solo la finestra in primo piano invece di tutti i monitor uniti, e una nuova riga per aprire la cartella degli screenshot, vedere lo spazio occupato ed eliminarli tutti in un clic.
- L'assistente AI ora può rispondere a domande come "ho lavorato con qualche cliente oggi?" guardando direttamente i titoli reali delle finestre, invece di doverti chiedere quali parole cercare.
- VoiSpeed: corretto un bug per cui collegare l'account disconnetteva la sessione dell'app desktop usata per le chiamate; il rinnovo automatico dell'accesso ora avviene anche meno spesso.
- Impostazioni → Sviluppatore: nuova opzione per un log diagnostico avanzato (per indagare eventuali problemi di prestazioni), disattivato di default, con scelta della cartella dove salvarlo.

### en
- Switching days in the Timeline and Home modules is now much faster and smoother, especially when scrolling quickly through several days: already-seen days stay ready in memory, and modules update their values in place instead of disappearing and reappearing on every change.
- Fixed a bug where, with the app left open across midnight, Home/Timeline/Modules stayed stuck on the previous day's data even though the top bar already showed "Today".
- Fixed a bug reported by a user (**@pupontech**, issue [#2](https://github.com/CODEX-cpp/TrackFlow/issues/2)) where the tray icon's menu always stayed in Italian, ignoring the app's chosen language — it now follows the language immediately, no restart needed.
- Screenshots: fixed a drastic quality loss with multiple monitors or one very large screen (the reduction is now proportional to total area, not concentrated on a single dimension); also raised the base quality, since medium-sized text used to be hard to read.
- Settings → Screenshot: new toggle to capture only the active foreground window instead of all monitors combined, plus a new row to open the screenshots folder, see how much space they use, and delete them all in one click.
- The AI assistant can now answer questions like "did I work with any client today?" by looking directly at real window titles, instead of having to ask you which words to search for.
- VoiSpeed: fixed a bug where connecting the account would disconnect the desktop app session used for calls; automatic session renewal is now also less frequent.
- Settings → Developer: new option for an advanced diagnostics log (for troubleshooting performance issues), off by default, with a choice of folder to save it to.

## 0.1.19

### it
- VPN: la mappatura indirizzo→cliente ora si aggiorna in tempo reale (ogni ~15 secondi, non più ogni 30 minuti) — le notifiche per client non ancora mappati arrivano più in fretta e non risultano più sbagliate, e registrare un nuovo cliente aggiorna subito anche le sessioni storiche già in Timeline, senza dover riavviare l'app.
- Impostazioni → VPN: l'elenco degli indirizzi mappati è ora scorrevole invece di allungare la finestra all'infinito; "Aggiungi indirizzo" porta subito la vista alla nuova riga.
- La finestra, se chiusa massimizzata, torna davvero massimizzata al riavvio (prima tornava a una dimensione fissa che lasciava vedere il desktop attorno).
- Timeline: cliccando un singolo blocco (senza aver selezionato l'intera app da un modulo riepilogo) si vede ora l'elenco cronologico preciso delle attività di quel blocco, con orari precisi e attività sotto i 15 secondi filtrate — utile per trovare "cosa stavo facendo alle 12:11" senza scorrere decine di voci raggruppate per titolo.
- Corretto un bug per cui uno stesso file Excel aperto in sola lettura e poi in modifica appariva come due file diversi in Timeline — ora è un unico blocco, con la modalità (sola lettura/normale) indicata nel dettaglio di ogni sessione.
- Timeline: le corsie VPN, Claude, VS Code, Excel e VoiSpeed assegnano ora ad ogni nuovo client/file/progetto della giornata un colore ben distinguibile dagli altri già in uso, invece di un colore semi-casuale che poteva far sembrare uguali due elementi diversi.
- Nuovo pulsante nella Timeline per allegare un'attività direttamente alla chat dell'assistente AI (come rispondere a un messaggio) — l'assistente riceve così i dati esatti di quel blocco senza doverli cercare da solo. La finestra della chat è anche ridimensionabile a mano e ricorda la dimensione scelta tra un riavvio e l'altro.

### en
- VPN: the address→client mapping now updates in real time (every ~15 seconds instead of every 30 minutes) — notifications for unmapped clients arrive faster and are no longer occasionally wrong, and registering a new client immediately updates historical sessions already in the Timeline too, without needing an app restart.
- Settings → VPN: the mapped addresses list now scrolls instead of stretching the window indefinitely; "Add address" jumps the view straight to the new row.
- The window, if closed while maximized, now genuinely returns maximized on restart (it used to come back at a fixed size that left the desktop visible around it).
- Timeline: clicking a single block (without an entire app selected from a summary module) now shows a precise chronological list of that block's activity, with exact times and activities under 15 seconds filtered out — useful for finding "what was I doing at 12:11" without scrolling dozens of title-grouped entries.
- Fixed a bug where the same Excel file opened read-only and then editable showed up as two different files in the Timeline — it's now a single block, with the mode (read-only/normal) shown in each session's detail.
- Timeline: the VPN, Claude, VS Code, Excel and VoiSpeed lanes now give each new client/file/project of the day a color clearly distinguishable from the ones already in use, instead of a semi-random one that could make two different things look the same.
- New button in the Timeline to attach an activity directly to the AI assistant chat (like replying to a message) — the assistant gets that block's exact data without having to look it up itself. The chat window is also resizable by hand and remembers the chosen size across restarts.

## 0.1.18

### it
- Corretto un bug per cui il database poteva corrompersi dopo una chiusura non pulita (es. "Termina attività" da Gestione attività), lasciando l'app con lo schermo bianco al riavvio successivo. Ora, ad ogni avvio, l'app controlla l'integrità del database e, se lo trova danneggiato, si ripristina da sola dall'ultimo backup automatico (il file danneggiato non viene mai cancellato, resta disponibile per un recupero manuale). L'app si fa anche un backup automatico ogni 3 ore quando il database è sano.
- Nuovo modulo Home "Flusso di lavoro": una riga per ciascuna delle tue categorie, colonne da 15 minuti sull'arco della giornata, colorate in base a quanto di quello slot era davvero occupato da attività di quella categoria; un'ultima riga mostra i periodi di assenza dal PC. Passando il mouse su un quadratino, la Timeline evidenzia l'esatto intervallo corrispondente con due linee e scurisce il resto.
- Impostazioni → Categorizzazione: ogni categoria ha ora un'icona a forma di matita per assegnarle un colore a scelta tra 21 tonalità tenui — usato ovunque compaia un colore di categoria (barra Categorie, diagramma ad albero, modulo "Flusso di lavoro").
- Corretto un bug per cui il changelog in Impostazioni → Info poteva comparire in inglese anche con l'app impostata in italiano.
- Timeline: le icone dentro le barre hanno ora uno sfondo proprio, per restare visibili anche quando il colore dell'icona coincide con quello della barra.

### en
- Fixed a bug where the database could get corrupted after an unclean shutdown (e.g. "End task" from Task Manager), leaving the app stuck on a white screen on the next launch. Now, on every startup, the app checks the database's integrity and, if it finds it damaged, restores itself from the latest automatic backup (the damaged file is never deleted, and stays available for manual recovery). The app also takes an automatic backup every 3 hours while the database is healthy.
- New Home module "Workflow": one row per category, 15-minute columns across the day, colored by how much of that slot was actually covered by activity in that category; a final row shows time away from the PC. Hovering a cell highlights the matching time range in the Timeline with two lines and dims the rest.
- Settings → Categorization: every category now has a pencil icon to assign it a color from 21 muted tones — used everywhere a category color appears (Categories bar, treemap, "Workflow" module).
- Fixed a bug where the changelog in Settings → About could show in English even with the app set to Italian.
- Timeline: icons inside bars now have their own background, so they stay visible even when the icon's color matches the bar's.

## 0.1.17

### it
- Corretto un bug per cui la finestra risultava invisibile al riavvio se era stata chiusa minimizzata: Windows salvava una posizione/dimensione fittizia, e la finestra ripartiva fuori schermo e microscopica.
- Rimossa la finestra della console che si apriva ad ogni avvio dell'app.
- Nuovo modulo Home "Ore lavorate (calendario)": una griglia stile "contributi GitHub" degli ultimi 6 mesi, colorata in base alle ore effettivamente lavorate rispetto a un budget giornaliero configurabile (Impostazioni → orari di lavoro).
- Nuovo modulo Home "Categorie (treemap)": un diagramma ad albero proporzionale che mostra il tempo per categoria, con le app più usate di ciascuna categoria annidate all'interno — le voci troppo piccole per essere leggibili si accorpano automaticamente in "Altro" o vengono nascoste.
- Modalità "Modifica moduli" nella Home: trascinare un modulo ora lo fissa nella colonna scelta invece di farlo ricadere sempre nella colonna più corta, con un'anteprima tratteggiata di dove verrà rilasciato. Corretto anche un bug di animazione per cui, rilasciando un modulo, quelli sotto potevano accavallarsi o lasciare uno spazio vuoto.
- Timeline: le barre ora mostrano icona e nome dell'app quando c'è spazio a sufficienza, aggiornandosi dal vivo durante lo zoom; il testo passa automaticamente a nero sui colori più chiari per restare leggibile.

### en
- Fixed a bug where the window was invisible on restart if it had been closed while minimized: Windows saved a fake off-screen position/size, and the window came back tiny and off-screen.
- Removed the console window that used to open on every app launch.
- New Home module "Hours worked (calendar)": a GitHub-contributions-style grid of the last 6 months, colored by actual hours worked against a configurable daily budget (Settings → working hours).
- New Home module "Categories (treemap)": a proportional treemap showing time per category, with each category's most-used apps nested inside — entries too small to read merge automatically into "Other" or are hidden.
- Home "Edit modules" mode: dragging a module now pins it to the chosen column instead of always falling back to the shortest one, with a dashed preview of where it will land. Also fixed an animation bug where releasing a module could make the ones below overlap or leave an empty gap.
- Timeline: bars now show the app's icon and name when there's enough room, updating live while zooming; the text automatically switches to black on lighter colors to stay readable.

## 0.1.16

### it
- Corretto un bug per cui import ed export dipendevano dal nome del PC: un file esportato da un computer non veniva mai riconosciuto importandolo su un altro, anche se il watcher corrispondente esisteva eccome. Ora l'abbinamento non guarda più il nome macchina, e i file esportati non lo rivelano più.
- Corretto un bug più raro nello stesso import, che poteva sovrascrivere un evento cambiato nel frattempo con una versione più vecchia da un reimport.
- Impostazioni → Integrazioni → VPN: gli indirizzi rilevati automaticamente e quelli aggiunti a mano sono ora in un'unica tabella modificabile, ordinata per nome cliente — prima una voce aggiunta a mano non compariva mai insieme a quelle automatiche.
- Watcher Excel: ora traccia un file finché resta aperto, non solo mentre la sua finestra è a fuoco — passare ad un'altra finestra non interrompe più la registrazione. Intervallo di controllo aumentato da 2 a 20 secondi.
- Watcher VPN: la disconnessione viene ora rilevata anche chiudendo del tutto OpenVPN Connect dalla system tray, non solo disconnettendosi dalla sua interfaccia — prima la sessione restava segnata come "in corso" per sempre in quel caso.
- Corretto un raro rischio di corruzione del database alla chiusura dell'app.

### en
- Fixed a bug where import and export depended on the machine's name: a file exported from one computer was never recognized when imported on another, even when the matching watcher existed. Matching no longer looks at the machine name, and exported files no longer reveal it.
- Fixed a rarer bug in the same import feature that could overwrite an event changed in the meantime with an older version from a re-import.
- Settings → Integrations → VPN: auto-detected and manually added addresses now live in a single editable table, sorted by client name — previously a manually added entry never showed up alongside the automatic ones.
- Excel watcher: now tracks a file for as long as it stays open, not only while its window is focused — switching to another window no longer interrupts tracking. Check interval increased from 2 to 20 seconds.
- VPN watcher: disconnection is now detected even when fully closing OpenVPN Connect from the system tray, not only when disconnecting from within its interface — previously the session stayed marked as "ongoing" forever in that case.
- Fixed a rare database corruption risk on app shutdown.

## 0.1.15

### it
- Corretto un bug per cui "Importa bucket" (pagina Watcher) non funzionava mai davvero trascinando o scegliendo un file reale — l'importazione falliva in silenzio, senza nessun messaggio.
- Nuovo: trascinando un file JSON/CSV sopra la finestra, la pagina si oscura ed evidenzia con un bordo dorato dove rilasciarlo; a importazione completata viene mostrato quante attività sono state aggiunte e quante erano già presenti.
- Corretto un bug per cui reimportare più volte lo stesso file continuava ad aggiungere attività invece di riconoscerle come già presenti.
- Corretto un bug più serio nella stessa importazione, che in rari casi poteva sovrascrivere dati più recenti con una versione più vecchia dello stesso evento.
- Corretto un bug per cui alcune impostazioni non comparivano cercandole dalla barra di ricerca in Impostazioni.
- Nuovo: attivando "Avvia con Windows", l'app si avvia ora in background senza aprire la finestra, restando comunque attiva nella system tray.
- Nuovo: la finestra principale ricorda ora schermo, posizione e dimensione tra un riavvio e l'altro.
- Se il sistema operativo non è né in italiano né in inglese, l'app si apre ora in inglese invece che in italiano.
- Al primo avvio, i moduli VPN, Claude Code, Excel e VoiSpeed partono ora disattivati di default; anche "Nascondi moduli/corsie Timeline quando vuoti" parte disattivato.
- Cambiati i moduli mostrati di default nella Home al primo avvio.
- Piccole rifiniture grafiche in Impostazioni (notifiche, integrazione Claude).

### en
- Fixed a bug where "Import buckets" (Watchers page) never actually worked when dragging or picking a real file — the import silently failed with no message.
- New: dragging a JSON/CSV file over the window now dims the page and highlights where to drop it with a gold border; once the import completes, it shows how many activities were added and how many were already present.
- Fixed a bug where re-importing the same file repeatedly kept adding activities instead of recognizing them as already present.
- Fixed a more serious bug in the same import feature that, in rare cases, could overwrite newer data with an older version of the same event.
- Fixed a bug where some settings didn't show up when searched for in the Settings search bar.
- New: enabling "Start with Windows" now launches the app in the background without opening the window, while staying fully active in the system tray.
- New: the main window now remembers its screen, position, and size between restarts.
- If the operating system isn't in Italian or English, the app now opens in English instead of Italian.
- On first launch, the VPN, Claude Code, Excel, and VoiSpeed modules now start disabled by default; "Hide modules/Timeline lanes when empty" also starts disabled.
- Changed the modules shown by default on the Home page on first launch.
- Small visual polish in Settings (notifications, Claude integration).

## 0.1.14

### it
- Nuovo: l'attività dei browser (Chrome, Firefox, Edge, Zen, Brave e molti altri) ha ora una corsia dedicata nella Timeline della Home, invece di riempire la corsia "Generale" con un blocco per ogni pagina/scheda visitata.
- Nuovo: nel dettaglio di un blocco della Timeline, quando ci sono più titoli distinti (es. più pagine visitate nello stesso browser), "Altre occorrenze" li mostra ora raggruppati per titolo invece che come un unico elenco mescolato.
- Nuovo: ogni titolo raggruppato ha un pulsante per vedere solo gli screenshot catturati durante gli orari di quel titolo specifico, non quelli dell'intero blocco.
- Corretto un bug per cui, cliccando un'attività specifica di un browser da "Titoli finestra principali", la Timeline evidenziava per sbaglio tutta la corsia (tutte le sessioni della giornata) invece della sola attività cliccata.

### en
- New: browser activity (Chrome, Firefox, Edge, Zen, Brave and many others) now gets its own dedicated lane in the Home Timeline, instead of filling the "General" lane with one block per page/tab visited.
- New: in a Timeline block's detail popup, when there are multiple distinct titles (e.g. several pages visited in the same browser), "Other occurrences" now groups them by title instead of one mixed list.
- New: each grouped title has a button to view only the screenshots captured during that specific title's own time ranges, not the whole block's.
- Fixed a bug where clicking a specific browser activity from "Top Window Titles" incorrectly highlighted the entire lane (every session that day) instead of just the clicked activity.

## 0.1.13

### it
- Nuovo: quando crei un watcher personalizzato puoi scegliere tra 8 modelli di visualizzazione pronti per la Home (stato acceso/spento, valore numerico, testo, barra di avanzamento, ultimo aggiornamento, elenco a pillole, tempo totale acceso oggi, classifica dei valori più frequenti oggi).
- Nuovo: ogni watcher personalizzato ha ora una pagina di dettaglio con stato del processo, tempo totale tracciato, un log in tempo reale di ogni esecuzione, e la possibilità di cambiare in qualsiasi momento lo script associato (con rilevamento automatico dell'interprete: PowerShell, Python, JavaScript, cmd/bat).
- Nuovo: la dimensione e il modello di visualizzazione scelti per un watcher personalizzato vengono ora ricordati, anche rimuovendo e riaggiungendo il suo modulo dalla Home.
- Nuovo: i watcher personalizzati appena creati includono un collegamento diretto alla documentazione online.
- Corretto un bug per cui eliminare un watcher personalizzato non fermava il suo processo né cancellava la sua cartella, lasciandolo "riapparire" da solo senza alcun controllo per rimuoverlo davvero.
- Corretto un crash dell'app che poteva verificarsi creando un nuovo watcher personalizzato.
- Corretto un bug per cui il campo "Numero eventi" nella pagina di dettaglio di una sorgente dati era sempre vuoto.
- Corretto un bug per cui la scelta del modello di visualizzazione durante la creazione di un watcher personalizzato mostrava solo l'opzione "predefinito" invece dell'elenco completo.
- Corretto un fastidioso lampeggiare di finestre nere (prompt dei comandi) quando un watcher personalizzato viene avviato.
- Corretto un bug per cui, dopo aver creato un watcher personalizzato, il pulsante "Apri" per vederne i dati poteva non comparire mai, restando bloccato su "in attesa di dati" anche a watcher funzionante.
- Rifatta la pagina di dettaglio di una sorgente dati: nuova timeline nello stesso stile di quella della Home (al posto della vecchia libreria non più coerente col resto dell'app), selettore dell'intervallo semplificato a "1h / 4h / Giorno", e sia la timeline che la tabella eventi ora si aggiornano da sole quasi in tempo reale.
- Rifatta anche la tabella eventi sotto la timeline: colonne chiare invece di un unico elenco di etichette, altezza fissa con scorrimento invece di allungare tutta la pagina.
- Corretto l'aspetto della finestra di modifica di un evento: i campi data/ora avevano uno stile chiaro stonato in mezzo a una finestra scura.
- Il pulsante "Cerca" nella barra in alto è ora nascosto nella pagina "Sorgenti dati", dove non aveva alcun effetto.
- Rifatta la documentazione online sui watcher personalizzati, ora divisa in guide separate e più complete.

### en
- New: when creating a custom watcher you can now pick from 8 ready-made visualization templates for its Home module (on/off status, numeric value, text, progress bar, last update, pill list, total on-time today, top values ranking today).
- New: every custom watcher now has a detail page with process status, total tracked time, a live log of every run, and the ability to change its associated script at any time (with automatic interpreter detection: PowerShell, Python, JavaScript, cmd/bat).
- New: the width and visualization template chosen for a custom watcher's Home module are now remembered, even if you remove and re-add it.
- New: newly created custom watchers now include a direct link to the online documentation.
- Fixed a bug where deleting a custom watcher didn't stop its process or delete its folder, causing it to silently reappear with no way to actually remove it.
- Fixed a crash that could occur when creating a new custom watcher.
- Fixed a bug where the "Event count" field on a data source's detail page was always empty.
- Fixed a bug where choosing a visualization template while creating a custom watcher only showed the "default" option instead of the full list.
- Fixed black command-prompt windows briefly flashing on screen when a custom watcher starts running.
- Fixed a bug where, after creating a custom watcher, the "Open" button to view its data could never appear, staying stuck on "waiting for data" even though the watcher was working fine.
- Redesigned a data source's detail page: a new timeline in the same style as the Home page's (replacing the old, no-longer-consistent library), a simplified time-range picker ("1h / 4h / Day"), and both the timeline and the events table now update on their own, near real-time.
- Also redesigned the events table below the timeline: clear columns instead of a single wall of tags, fixed height with scrolling instead of stretching the whole page.
- Fixed the look of the event-edit popup: the date/time fields had a jarring light style in the middle of a dark window.
- The "Search" button in the top bar is now hidden on the Data sources page, where it had no effect.
- Rewrote the online documentation for custom watchers into separate, more complete guides.

## 0.1.11

### it
- L'assistente AI ora categorizza subito tutte le app già tracciate non appena colleghi una chiave API, invece di aspettare che ognuna ricompaia per caso in Timeline.
- Le liste di app in Impostazioni (Notifiche e Categorizzazione) ora mostrano solo le app davvero comparse nella Timeline, non più anche processi di sistema in background mai usati attivamente.
- Corretto un bug per cui, dopo un aggiornamento, l'app poteva continuare a girare sulla versione precedente invece di quella appena installata.
- La disinstallazione ora rimuove davvero tutti i dati raccolti (in precedenza alcuni file potevano restare sul disco anche scegliendo di eliminarli).

### en
- The AI assistant now immediately categorizes all already-tracked apps as soon as you connect an API key, instead of waiting for each one to reappear in the Timeline by chance.
- App lists in Settings (Notifications and Categorization) now only show apps that actually appeared in the Timeline, no longer background system processes you never actively used.
- Fixed a bug where, after an update, the app could keep running the previous version instead of the newly installed one.
- Uninstalling now genuinely removes all collected data (previously some files could remain on disk even when choosing to delete them).

## 0.1.10

### it
- Corretto un bug per cui i moduli "Applicazioni principali" e "Titoli finestra principali" nella Home potevano mostrare "Nessun dato" tornando da un'altra pagina, pur essendoci dati reali.
- Corretto un piccolo difetto grafico in Impostazioni → Informazioni (titolo troppo vicino al riquadro sottostante).

### en
- Fixed a bug where the "Top Applications" and "Top Window Titles" Home modules could show "No data" after navigating back from another page, even with real data available.
- Fixed a minor visual glitch in Settings → About (section title sitting too close to the box below it).
