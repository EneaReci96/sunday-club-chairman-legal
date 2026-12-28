# Informativa sulla privacy, Sunday Club Chairman

> La versione impaginata è su [questa pagina](https://eneareci96.github.io/sunday-club-chairman-legal/privacy/). English version below.

Ultimo aggiornamento: 24 dicembre 2026. Versione 1.2, per iPhone, iPad e Android

## 1. Premessa in 30 secondi

Sunday Club Chairman è un gioco **gratuito**, **offline-first**, **senza pubblicità** e **senza acquisti in-app**. Non chiediamo login, non creiamo account, non ti seguiamo tra app, non usiamo identificativi pubblicitari.

Le tue partite restano sul tuo dispositivo. Escono dal telefono due sole cose, ed è giusto che tu sappia quali:

1. **I rapporti di errore**, se il gioco va in crash. Servono a ripararlo.
2. **I dati d'uso anonimi**, *soltanto* se li accendi tu dalle impostazioni. Di partenza sono **spenti**.

Nel dettaglio qui sotto.

## 2. Dati personali raccolti

Non raccogliamo:

- Nome, email, telefono, indirizzo
- Identificativi pubblicitari (IDFA, GAID)
- Cronologia di navigazione, contatti, fotografie, posizione
- Registrazioni audio o video (l'app non chiede il permesso microfono)
- Dati sanitari

L'app **non richiede un account** per funzionare. Non c'è login.

Quello che raccogliamo è descritto al punto 4 e non permette di risalire a te: nessuno dei due servizi riceve un dato che ti identifichi.

## 3. Dati di gioco e archiviazione locale

L'app salva sul tuo dispositivo:

- Stato delle tue carriere (fino a 3 slot paralleli)
- Impostazioni (lingua, audio, notifiche, privacy)
- Progressi narrativi e storico partite

Questi dati **non lasciano mai il tuo dispositivo**: non esiste un salvataggio nel cloud, né un server di gioco. Se disinstalli l'app, il sistema operativo li elimina.

## 4. Servizi di terze parti e SDK

### 4.1 Diagnostica degli errori — Sentry (sempre attiva)

Quando il gioco va in crash o incontra un errore, viene inviato un rapporto a **Sentry**, su server nell'**Unione Europea**.

| Cosa viene inviato | Cosa NON viene inviato |
|---|---|
| Tipo di errore e punto del codice in cui è avvenuto | Il tuo nome, la tua email, il tuo indirizzo IP completo |
| Versione dell'app, modello del dispositivo, versione del sistema operativo | Il contenuto delle tue partite |
| Un campione delle prestazioni (circa 1 avvio su 10) per capire cosa è lento | Identificativi pubblicitari |
| Il testo che scrivi tu, **solo** se usi il modulo di segnalazione dentro l'app | — |

Base giuridica: legittimo interesse (art. 6.1.f GDPR) a mantenere l'app funzionante. Senza questi rapporti un crash che colpisce molte persone resterebbe invisibile.

### 4.2 Dati d'uso — PostHog (spenta di default)

**Di partenza è spenta.** Si accende da *Impostazioni → Privacy*, e da lì si rispegne quando vuoi. Finché è spenta il servizio non viene nemmeno avviato: non parte nessun evento, nemmeno l'apertura dell'app.

Se la accendi, vengono inviati a **PostHog** (server nell'Unione Europea) eventi di gioco — per esempio «carriera iniziata», «partita giocata», «settimana avanzata» — associati a un **identificativo casuale generato sul tuo dispositivo**, che non corrisponde a nessun dato personale e sparisce se disinstalli l'app.

Base giuridica: il tuo consenso (art. 6.1.a GDPR), revocabile in qualsiasi momento dallo stesso interruttore.

### 4.3 Componenti tecnici

L'app è costruita su **Expo** (React Native). Questi componenti non inviano nulla all'esterno:

| SDK | Scopo | Dati in uscita |
|---|---|---|
| `expo-audio` | Audio di gioco | Nessuno |
| `expo-file-system` | Lettura asset locali | Nessuno |
| `expo-haptics` | Feedback vibrazione | Nessuno |
| `expo-notifications` | Notifiche locali (promemoria partite) | Nessuno — pianificate sul dispositivo, non tramite server push |
| `expo-sqlite` / `async-storage` | Salvataggi locali | Nessuno |
| `react-native-skia` | Rendering grafico | Nessuno |

## 5. Notifiche

L'app può mostrare notifiche **locali** (es. «È arrivato il giorno della partita!») pianificate direttamente sul dispositivo. Non esiste un server che ci invii notifiche, e non sappiamo quali visualizzi o tocchi.

Puoi disattivarle in qualsiasi momento dalle impostazioni del sistema operativo.

## 6. Costi e acquisti in-app

L'app è **gratuita**. Non ci sono acquisti in-app, valute virtuali, loot box, abbonamenti né micropagamenti. Non trattiamo dati di pagamento perché non ci sono pagamenti.

## 7. Bambini

L'app non è pensata per bambini: si rivolge a chi ha almeno 13 anni. Non c'è gioco d'azzardo né violenza esplicita; qualche sponsor inventato è una birra, un vino o un whisky, e il racconto parla di guerre antiche. Classificazioni: **PEGI 3, ESRB Everyone 10+, App Store 13+**.

Non raccogliamo consapevolmente dati identificativi da utenti di alcuna età.

## 8. I tuoi diritti (GDPR)

Hai diritto di accesso, rettifica, cancellazione, limitazione, opposizione e portabilità sui dati che ti riguardano. In pratica:

- **Spegnere i dati d'uso**: *Impostazioni → Privacy*, interruttore. Effetto immediato.
- **Cancellare i salvataggi**: disinstalla l'app.
- **Chiedere la cancellazione dei rapporti di errore**: scrivi a [info@recitechnologies.it](mailto:info@recitechnologies.it). Poiché i rapporti non contengono dati identificativi, per rintracciarli servirà indicare data e modello del dispositivo.
- **Reclamo**: puoi rivolgerti al Garante per la protezione dei dati personali (garanteprivacy.it).

**Conservazione**: i rapporti di errore sono conservati 90 giorni; gli eventi d'uso 12 mesi.

## 9. Modifiche a questa informativa

Ogni aggiornamento sostanziale sarà pubblicato qui con una nuova versione e una nuova data, e le versioni precedenti restano consultabili. Se una futura versione introdurrà una raccolta dati nuova, l'informativa sarà aggiornata **prima** dell'attivazione.

### Cosa è cambiato dalla 1.1

Solo i contatti e i dati di chi pubblica il gioco, che ora è una ditta. I dati raccolti sono gli stessi.

### Cosa era cambiato dalla 1.0

La versione 1.0 dichiarava che nessun SDK di analytics o crash reporting fosse presente. **Non era esatto**: Sentry e PostHog erano già nell'app. La versione 1.1 lo ha detto, ha descritto che cosa raccolgono, e nello stesso momento la telemetria d'uso è stata **spenta di default** perché richieda il tuo consenso.

## 10. Dati del gioco e fair play

Nomi di giocatori, club, regni e tornei sono **generati proceduralmente** a partire da semi deterministici, oppure inventati come narrativa fantasy. **Non corrispondono a persone, squadre o organizzazioni reali**, e ogni somiglianza è casuale.

## 11. Contatti

- **Titolare del trattamento**: Enea Reci, con la ditta individuale RECI ENEA (nome commerciale Reci Technologies), partita IVA 13546960017
- **Email**: [info@recitechnologies.it](mailto:info@recitechnologies.it)

Versione precedente: 1.1, del 10 settembre 2026. I testi pubblicati prima di questo restano nella [cronologia del documento](https://gist.github.com/EneaReci96/b807ee57223c3372308e617b29cc7f13/revisions).
