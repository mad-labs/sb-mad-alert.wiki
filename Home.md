MadAlert - Raccolta e formalizzazione dei requisiti

MadAlert - Raccolta e formalizzazione dei requisiti	1
Breve descrizione:	1
User Stories informali	1
Utenti tipici	2
User stories formali	2

Breve descrizione:

MadAlert: un servizio che notifica eventi agli iscritti, sviluppato con tecnologie serverless.
User Stories informali

L’applicazione deve poter:
Creare / Editare / Cancellare utenti
Recuperare eventi da 1 o più sorgenti esterne
Accettare / Annullare la sottoscrizione degli gli utenti
Riepilogare gli eventi disponibili e i passati
Create / Editare / Cancellare notifiche: di default (admin), personalizzare (sott.)
Notificare eventi agli iscritti secondo i loro settaggi (notifiche di default, personalizzate)
Notificare su N sistemi di notifica (inizialmente email, poi si potrà pensare di aggiungere slack, telegram, fb, twitter, whatsapp….)
Implementare i “@quote”: una sorta di comandi per dialogare con l’applicazione da API: “rispondendo al messaggio” si possono avere delle informazioni aggiuntive
Es. @partecipanti -> darà il numero dei partecipanti, @argomento -> ricorderà l’argomento del talk. @orario….
Es. l’utente X vuole sapere a quanti partecipanti siamo arrivati, oppure rivedere per esempio a che ora è l'evento perché non ricorda, può rispondere al messaggio di benvenuto con @partecipanti e l'app risponde in automatico :"Ciao Salva siamo arrivati a 150" oppure @orario "Ciao salvo, l'evento inizia alle 19.30"
Es. @evento <argomento> può essere utile a livello gestionale per fare una ricerca tra gli eventi passati con una tag o parola chiave, per cui se voglio avere informazioni su quanti eventi di nodejs son stati fatti fin qui, posso ottenere il numero di eventi o una mole di dati a piacere
Utenti tipici
Sottoscrittore: Salvatore è un iscritto a MadLabs che, come molti, non usa slack, non segue twitter, non guarda facebook e non controlla meetup. Le email che riceve da meetup e slack finiscono nello spam e va agli incontri solo perché qualcuno glielo ricorda. Vorrebbe essere avvisato in qualche modo degli incontri per poterci partecipare senza dover sempre dipendere dai suoi amici più zelanti.

Event Manager: Enrico è un un organizzatori di MadLabs eventi frustrato. Vive nella paura che nessuno venga al prossimo incontro senza un reminder, ma non vuole spammare su tutti i membri del gruppo per non farsi bloccare da filtri antispam o peggio. Vorrebbe un'applicazione che consenta di impostare dei reminder solo a chi ne fa richiesta, magari automatici e personalizzabili per singolo utente.

Amministratore: Andrea gestisce MadLabs e ama tenere tutto sotto controllo. Vorrebbe un’applicazione di reminder che gli desse anche una sezione dove poter gestire i vari “attori” e ogetti coinvolti  in modo autonomo (senza chiedere aiuto ad un tecnico), per configurarne le opzioni ed eventualmente, aiutare gli altri utenti a sistemare problemi.
User stories formali
Formato
COME <Utente>
VORREI <Funzionalità>
PER <Beneficio>

Esempi:
COME Amministratore
VORREI creare, editare e cancellare (o disabilitare) amministratori
PER dargli la possibilità di usare il sistema
COME Amministratore
VORREI creare, editare e cancellare (o disabilitare) event managers
PER dargli la possibilità di usare il sistema
COME Amministratore
VORREI creare, editare e cancellare (o disabilitare) sottoscrittori
PER poter correggere errori umani o di sistema
COME Amministratore
VORREI creare, editare e cancellare (o disabilitare) le sorgenti degli eventi
PER poter scegliere le piattaforme da dove recuperare gli eventi
COME Amministratore
VORREI poter schedulare il recupero di eventi da una o più sorgenti
PER poterli utilizzare nell’applicazione
COME Amministratore
VORREI creare, editare e cancellare (o disabilitare) dei comandi con cui gli utenti possono interrogare l’applicazione per ottenere informazioni
PER poter scegliere i possibili comandi utilizzati
COME Amministratore
VORREI creare, editare e cancellare (o disabilitare) le destinazioni delle notifiche
PER poter scegliere le piattaforme dove notificare gli eventi
COME Amministratore
VORREI creare, editare e cancellare notifiche di default
PER poter correggere errori umani o di sistema
COME Amministratore
VORREI associare una notifica di default ad una certa destinazione predefinita
PER poter correggere errori umani o di sistema
COME Amministratore
VORREI associare una notifica di default ad un certo evento
PER poter correggere errori umani o di sistema
COME Amministratore
VORREI sottoscrivere / disiscrivere i sottoscrittori agli eventi
PER poter correggere errori umani o di sistema
COME Amministratore
VORREI creare, editare e cancellare notifiche custom di ciascun sottoscrittore
PER poter correggere errori umani o di sistema

COME Event Manager
VORREI creare, editare e cancellare notifiche di default
PER poter associare diversi tipi di notifica per diversi tipi di evento
COME Event Manager
VORREI associare una notifica di default ad una certa destinazione predefinita
PER poter scegliere una destinazione predefinita per ciascuna notifica di default
COME Event Manager
VORREI associare una notifica di default ad un certo evento
PER poter notificare in automatico i sottoscrittori che non hanno notifiche custom
COME Event Manager
VORREI conoscere le statistiche degli eventi
PER elaborare strategie di comunicazione sui successivi

COME Sottoscrittore
VORREI potermi registrare all’applicazione
PER utilizzarne le funzionalità
COME Sottoscrittore
VORREI leggere l’elenco degli eventi
PER potermi sottoscrivere a quelli che mi interessano
COME Sottoscrittore [PRIORITY: 1]
VORREI potermi sottoscrivere ad un evento
PER ricevere la notifica
COME Sottoscrittore [PRIORITY: 1]
VORREI poter interrogare l’applicazione con comandi predefiniti
PER ricevere informazioni su uno o più eventi

