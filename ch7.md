# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Capitolo 7: Sii udibile! (Progetto Fullstack Astro)

> … Le persone crederanno a ciò che vedono. Lascia che vedano.  
>  ― Henry David Thoreau

In questo capitolo, ti invito a guardare oltre le app statiche e a costruire applicazioni fullstack con Astro.

<br /> 
<br /> 
<br /> 
<br />

[![](/images/ch7/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)

<br /> 
<br />

[![](/images/ch7/view-project.png)]([https://github.com/understanding-astro/fullstack-astro])

## Cosa imparerai

- La capacità di aggiungere l'autenticazione a un'applicazione Astro.
- Una comprensione di come configurare un backend per un'applicazione Astro.
- Una conoscenza pratica della gestione delle sottomissioni di moduli senza percorsi API dedicati.
- Esperienza pratica nel caricare e recuperare dati in un'applicazione Astro.
- Una comprensione del tipo di app che puoi costruire con Astro.

## Configurazione del progetto

Abbiamo visto come costruire siti statici con Astro. Quindi, per rendere questa sezione focalizzata sulle funzionalità di scripting e Astro, ho configurato un sito statico su cui lavoreremo in questo capitolo.

Il sito è stato privato di qualsiasi funzionalità rilevante. Costruiremo quelle passo dopo passo insieme.

Inizia clonando il progetto:

```bash
git clone https://github.com/understanding-astro/fullstack-astro
```

Cambia directory:

```bash
cd fullstack-astro
```

Dovresti essere sul branch `clean-slate` per impostazione predefinita. Altrimenti, passa al branch `clean-slate`.

Successivamente, installa le dipendenze e avvia l'applicazione:

```bash
npm install && npm run start
```

L'applicazione dovrebbe avviarsi con successo su una delle porte del server locale.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2011.59.17@2x.png" width="70%" alt="L'app BeAudible inizializzata" align="center">
    <figcaption><em>L'app BeAudible inizializzata.</em></figcaption>
    <br><br><br>
</figure>

## Panoramica del progetto

La nostra applicazione è per una startup ipotetica, BeAudible, la cui missione è scoprire le voci del mondo.

In termini tecnici, BeAudible consente agli utenti autorizzati di creare registrazioni audio, caricarle sui loro server e avere una timeline in cui le persone possono ascoltare le registrazioni di tutti.

<figure>
    <img src="images/ch7/beaudible-overview.png" width="70%" alt="Una panoramica dell'applicazione BeAudible" align="center">
    <figcaption><em>Una panoramica dell'applicazione BeAudible.</em></figcaption>
    <br><br><br>
</figure>

Il progetto che abbiamo appena clonato riceverà e caricherà la registrazione di un utente e alla fine mostrerà ogni registrazione su una timeline condivisa.

Esploriamo le pagine del progetto.

#### La homepage

Innanzitutto, considera la homepage, ovvero la route base `/`.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2011.59.17@2x-1.png" width="70%" alt="Le sezioni dell'applicazione BeAudible" align="center">
    <figcaption><em>Le sezioni dell'applicazione BeAudible.</em></figcaption>
    <br><br><br>
</figure>

1. La barra di navigazione contiene un modulo di feedback per gli utenti per inviare i loro pensieri.
2. La barra di navigazione include un link per la registrazione per navigare a una pagina dedicata alla registrazione dell'audio di un utente.
3. La barra di navigazione contiene un pulsante di disconnessione. Per implicazione, la homepage dovrebbe essere protetta, ovvero solo gli utenti autenticati dovrebbero atterrare qui.
4. Infine, al centro della pagina si trova la timeline che dovrebbe elencare tutte le registrazioni degli utenti.

#### La pagina di registrazione

Se clicchi su "Record" dalla barra di navigazione, verrai reindirizzato alla route `/record` dove un utente può registrare il proprio audio.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2012.24.30.png" width="70%" alt="La pagina di registrazione" align="center">
    <figcaption><em>La pagina di registrazione.</em></figcaption>
    <br><br><br>
</figure>

Un componente React idratato nell'applicazione Astro alimenta l'elemento dell'interfaccia utente di registrazione.

#### La pagina di iscrizione

Ora, vai alla route `/signup`.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2012.22.45.png" width="70%" alt="La pagina di iscrizione" align="center">
    <figcaption><em>La pagina di iscrizione.</em></figcaption>
    <br><br><br>
</figure>

Questa è la pagina per iscrivere gli utenti a BeAudible!

#### La pagina di accesso

Infine, visita la route `/signin`.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2012.21.59.png" width="70%" alt="La pagina di accesso" align="center">
    <figcaption><em>La pagina di accesso.</em></figcaption>
    <br><br><br>
</figure>

Questa è la pagina per gli utenti precedentemente autenticati per accedere all'applicazione.

Vai avanti e termina l'applicazione in esecuzione dal terminale. Poi, continueremo con alcune configurazioni.

#### Componenti e utilità di supporto

Per garantire che il nostro focus rimanga su Astro, ho creato componenti dell'interfaccia utente e li ho memorizzati nella cartella `src/components`.
Importeremo e utilizzeremo questi componenti per sviluppare la nostra soluzione man mano che procediamo.

Allo stesso modo, le costanti sono state memorizzate in `src/constants` e gli script di utilità in `src/scripts`. Il nostro obiettivo è concentrarci sull'obiettivo critico di questo capitolo, ovvero costruire un'applicazione fullstack con Astro.

## Scelte tecnologiche

1. Firebase come servizio backend: possiamo scegliere qualsiasi servizio backend con Astro, ma useremo Firebase per semplicità. I principi di cui discuteremo funzionano con qualsiasi altro servizio preferito. Sfrutteremo i servizi di autenticazione e archiviazione cloud di Firebase.
2. Tailwind per lo stile: Tailwind è famoso per lo stile delle applicazioni. Invece di scrivere manualmente gli stili, il progetto utilizza Tailwind.
3. Astro come framework web principale: ovviamente, il framework web scelto per la nostra applicazione è Astro. Nessuna domanda! Tuttavia, sfrutteremo anche i componenti React per isole di interattività.

## Configurazione del backend

Rivolgiamo la nostra attenzione alla configurazione del nostro server backend. Ricorda, useremo Firebase come servizio backend.

Vai alla [homepage di Firebase]([https://firebase.google.com/]) e visita la console di Firebase.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2012.35.06@2x.png" width="70%" alt="La homepage di Firebase" align="center">
    <figcaption><em>La homepage di Firebase.</em></figcaption>
    <br><br><br>
</figure>

Il processo è molto più fluido se hai (e sei connesso a) un account Google (ad esempio, Gmail).

Successivamente, crea un nuovo progetto Firebase.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2012.36.54@2x.png" width="70%" alt="Creazione di un nuovo progetto Firebase" align="center">
    <figcaption><em>Creazione di un nuovo progetto Firebase.</em></figcaption>
    <br><br><br>
</figure>

Assegna un nome al progetto `BeAudible` e scegli se utilizzare Google Analytics nel progetto.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2012.41.10@2x.png" width="70%" alt="Scelta di Google Analytics e creazione del progetto" align="center">
    <figcaption><em>Scelta di Google Analytics e creazione del progetto.</em></figcaption>
    <br><br><br>
</figure>

Dopo aver creato con successo il progetto, aggiungi un'applicazione web al progetto Firebase.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2012.51.18@2x.png" width="70%" alt="Aggiunta di un'applicazione web al progetto Firebase" align="center">
    <figcaption><em>Aggiunta di un'applicazione web al progetto Firebase.</em></figcaption>
    <br><br><br>
</figure>

Ora, continua il processo di configurazione dell'app web scegliendo un nome (preferibilmente lo stesso di prima), configurando l'hosting di Firebase e registrando l'applicazione web.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2012.53.46@2x.png" width="70%" alt="Continuazione del processo di configurazione dell'applicazione" align="center">
    <figcaption><em>Continuazione del processo di configurazione dell'applicazione.</em></figcaption>
    <br><br><br>
</figure>

Il passaggio successivo è fondamentale.

**Copia la configurazione di Firebase della tua app web**. La useremo per inizializzare l'applicazione Firebase lato client.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2012.59.41@2x.png" width="70%" alt="Copia della configurazione di Firebase per l'SDK client" align="center">
    <figcaption><em>Copia della configurazione di Firebase per l'SDK client.</em></figcaption>
    <br><br><br>
</figure>

I passaggi successivi sono facoltativi. Segui il prompt guidato di Firebase e continua alla console di Firebase.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2013.02.36@2x.png" width="70%" alt="Seguendo il prompt guidato di Firebase" align="center">
    <figcaption><em>Seguendo il prompt guidato di Firebase.</em></figcaption>
    <br><br><br>
</figure>

Al termine, verremo reindirizzati alla dashboard dell'applicazione Firebase.

Vai alle impostazioni del progetto, trova la sezione dell'account di servizio e genera una nuova chiave privata che sfrutteremo nella nostra applicazione server.

<figure>
    <img src="images/ch7/CleanShot%202023-05-27%20at%2011.26.30.png" width="70%" alt="Panoramica del progetto > Impostazioni del progetto" align="center">
    <figcaption><em>Panoramica del progetto > Impostazioni del progetto.</em></figcaption>
    <br><br><br>
</figure>

<figure>
    <img src="images/ch7/CleanShot%202023-05-27%20at%2011.28.49.png" width="70%" alt="Generazione di una nuova chiave privata" align="center">
    <figcaption><em>Generazione di una nuova chiave privata.</em></figcaption>
    <br><br><br>
</figure>

Questo scaricherà un file JSON sul tuo computer. Tienilo al sicuro poiché fornisce l'accesso ai servizi di Firebase. Lo sfrutteremo per accedere alle risorse del server di Firebase dalla nostra applicazione server.

## Gestione dell'autenticazione

In generale, l'autenticazione è una questione seria e può assumere diverse forme.

Firebase fornisce un servizio di autenticazione, quindi sfrutteremo le sue librerie client per autenticare l'utente lato client.

<figure>
    <img src="images/ch7/simple-auth-flow.png" width="70%" alt="Processo di autenticazione semplificato" align="center">
    <figcaption><em>Processo di autenticazione semplificato.</em></figcaption>
    <br><br><br>
</figure>

L'autenticazione client comunicherà con i server di Firebase, ma successivamente esamineremo la verifica del token di autenticazione dell'utente (JWT) sul nostro server.

Innanzitutto, configura l'applicazione Firebase per ricevere richieste di autenticazione client.

Torna alla console di Firebase e configura l'autenticazione.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.13.50@2x.png" width="70%" alt="Seleziona l'autenticazione dall'elenco dei servizi forniti" align="center">
    <figcaption><em>Seleziona l'autenticazione dall'elenco dei servizi forniti.</em></figcaption>
    <br><br><br>
</figure>

Firebase fornisce diversi metodi di accesso. Manteniamo questo semplice. Abilita il metodo Email e password dalla console di Firebase.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.15.36@2x.png" width="70%" alt="Selezione del metodo di accesso email / password" align="center">
    <figcaption><em>Selezione del metodo di accesso email / password.</em></figcaption>
    <br><br><br>
</figure>

Assicurati di abilitare l'opzione e premi salva.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.16.33@2x.png" width="70%" alt="Abilitazione e salvataggio del metodo di accesso Email / Password" align="center">
    <figcaption><em>Abilitazione e salvataggio del metodo di accesso Email / Password.</em></figcaption>
    <br><br><br>
</figure>

### Inizializzazione di Firebase sul client

`src/scripts/firebase/init.ts` contiene lo script di inizializzazione per la nostra applicazione client.

Il codice responsabile dell'inizializzazione dell'applicazione è mostrato di seguito:

```js
// ...
// 📂 src/scripts/firebase/init.ts
export const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
```

Lo script esporta l'applicazione inizializzata tramite `app` e il modulo client di autenticazione tramite `auth` dove `initializeApp` e `getAuth` sono metodi importati dall'SDK di Firebase.

Ora dobbiamo sostituire la variabile `firebaseConfig` con l'oggetto copiato durante l'inizializzazione dell'applicazione firebase.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2012.59.41@2x-1.png" width="70%" alt="La configurazione del client firebase" align="center">
    <figcaption><em>La configurazione del client firebase.</em></figcaption>
    <br><br><br>
</figure>

Una volta fatto ciò, dovremmo avere il client Firebase correttamente inizializzato.

### Utilizzo degli emulatori Firebase

Parlare ai servizi di produzione di firebase durante il test e lo sviluppo locale è piuttosto sciocco.

<figure>
    <img src="images/ch7/talk-to-prod-firebase.png" width="70%" alt="Invio di richieste ai server di produzione di Firebase durante lo sviluppo locale" align="center">
    <figcaption><em>Invio di richieste ai server di produzione di Firebase durante lo sviluppo locale.</em></figcaption>
    <br><br><br>
</figure>

Invece, possiamo utilizzare la Firebase Emulator Suite durante lo sviluppo locale. La suite di emulatori intercetterà le nostre richieste di servizio Firebase e fornirà un terreno di prova locale senza colpire i servizi di produzione.

Ho configurato il progetto per utilizzare gli emulatori Firebase. Quindi, avviamoli.

Assicurati di avere installati gli strumenti della CLI di Firebase. Se non li hai, installa la CLI tramite il seguente comando:

```bash
npm install -g firebase-tools
```

Supponendo che tu abbia l'applicazione in esecuzione in una scheda del tuo terminale, apri un'altra scheda ed esegui lo script `emulators` di firebase per avviare gli emulatori firebase:

```bash
npm run emulators
```

Questo avvierà gli emulatori di autenticazione e archiviazione con un'interfaccia utente in esecuzione su `localhost:4001`. Possiamo visualizzare i dati di sviluppo nell'interfaccia utente dell'emulatore, ad esempio le iscrizioni degli utenti dell'applicazione e le registrazioni caricate.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2015.06.19.png" width="70%" alt="Avvio degli emulatori Firebase" align="center">
    <figcaption><em>Avvio degli emulatori Firebase.</em></figcaption>
    <br><br><br>
</figure>

### Gestione delle iscrizioni degli utenti

Quindi, come gestiremo le iscrizioni degli utenti?

Considera il diagramma di flusso complessivo di seguito:

<figure>
    <img src="images/ch7/sign-up-flow.png" width="70%" alt="Il flusso di iscrizione" align="center">
    <figcaption><em>Il flusso di iscrizione.</em></figcaption>
    <br><br><br>
</figure>

- Il flusso inizia con l'utente che invia il modulo di iscrizione.
- Quindi verifica se l'email e la password inviate sono valide.
- Se i valori del modulo non sono validi, visualizza un errore.
- Crea un nuovo utente tramite il metodo `createUserWithEmailAndPassword` del modulo di autenticazione di Firebase.
- Se la creazione del nuovo utente fallisce, visualizza un errore.
- Altrimenti, il nostro nuovo utente è ora in uno stato di accesso.
- Prendi il token di autenticazione dell'utente (questo è chiamato ID token nel linguaggio di Firebase e rappresenta un JSON Web Token (JWT))[^1].
- Reindirizza l'utente alla homepage con il token come parametro URL, ovvero `/?token=${USER_AUTH_TOKEN}`.

Prima di approfondire il codice per come farlo, vorrei sottolineare che il progetto ha configurato l'aliasing dei moduli per prevenire importazioni relative fastidiose. ad esempio,

```js
// Questo ...
import { auth } from "../../firebase/init";

// Diventa questo ...
import { auth } from "@scripts/firebase/init";
```

Questo viene ottenuto aggiornando il file `tsconfig.json` per includere l'alias:

```js
// 📂 tsconfig.json
{
   // ...
    "baseUrl": ".",
    "paths": {
      "@components/*": ["src/components/*"],
      "@layouts/*": ["src/layouts/*"],
      "@scripts/*": ["src/scripts/*"],
      "@stores/*": ["src/stores/*"],
      "@constants/*": ["src/constants/*"]
    }
  }
}
```

Faremo riferimento ai moduli esistenti nel progetto tramite l'alias del modulo pertinente.
Ora, ecco il codice annotato per gestire l'iscrizione dell'utente:

```html
<!-- 📂 src/pages/signup.astro -->
<script>
   // importa il Validator dalla piccola libreria "validator.tool"
   import Validator from "validator.tool";
   import { createUserWithEmailAndPassword } from "firebase/auth";
   // Importa il modulo di autenticazione da `src/scripts`
   import { auth } from "@scripts/firebase/init";
   // Importa le regole di convalida del modulo di base
   import { authClientValidationRules } from "@scripts/authClientValidationRules";

  // Alias di tipo per i valori del modulo
   type FormValues = {
     email?: string;
     password?: string;
   };

   // Prendi l'elemento del pulsante di invio
   const submitButton = document.getElementById(
     "submit-signup-form"
   ) as HTMLButtonElement | null;

   // Prendi l'elemento del modulo
   const form = document.getElementById("signup-form") as HTMLFormElement | null;

    // Inizializza il validator
   const validator = new Validator({
     form,
     // Passa le regole di base già esistenti nel progetto
     rules: authClientValidationRules,
   });


   if (validator.form) {
     // Aggiungi un gestore di eventi di invio al modulo
     validator.form.onsubmit = async (evt) => {
       evt.preventDefault();

       const errors = validator.errorMessages;
       const values = validator.getValues() as FormValues;

       //Verifica la presenza di errori
       if (Object.keys(errors).length > 0) {
         const errorMessages = Object.values(errors).join("...and...");
         return alert(errorMessages);
       }

       const { email, password } = values as Required<FormValues>;

       if (!submitButton) {
         return alert("Pulsante del modulo mancante");
       }

       try {
         // Mostra lo stato di invio
         submitButton.innerText = "Invio in corso";
         submitButton.disabled = true;

         // Crea il nuovo utente
         const { user } = await createUserWithEmailAndPassword(
           auth,
           email,
           password
         );

  		// reindirizza l'utente alla homepage con il loro token
         const token = await user.getIdToken();
         window.location.href = `/?token=${token}`;
       } catch (error) {
         submitButton.innerText = "Iscriviti";
         submitButton.disabled = false;

         alert(error);
       }
     };
   }
</script>
```

Nella soluzione sopra, stiamo gestendo la convalida del modulo tramite [validator.js](https://github.com/jaywcjlove/validator.js) ma avremmo potuto utilizzare qualsiasi altra libreria. Un'altra libreria minimalista agnostica del framework che fa una buona scelta è [Felte](https://github.com/pablo-abc/felte).

### Gestione dell'accesso degli utenti

Con l'iscrizione degli utenti gestita, il processo per l'accesso degli utenti è lo stesso tranne per un cambiamento. Invece di chiamare il metodo `createUserWithEmailAndPassword`, useremo il metodo `signInWithEmailAndPassword` di Firebase auth.

Nota come il flusso è identico nel codice seguente:

```html
<!-- 📂 src/pages/signin.astro -->
<!-- ... -->

<script>
  import { signInWithEmailAndPassword } from "firebase/auth";
  import Validator from "validator.tool";
  import { auth } from "@scripts/firebase/init";
  import { authClientValidationRules } from "@scripts/authClientValidationRules";

  type FormValues = {
    email?: string;
    password?: string;
  };

  const form = document.getElementById("signin-form") as HTMLFormElement | null;
  const submitButton = document.querySelector(
    "#signin-form button[type='submit']"
  ) as HTMLButtonElement | null;

  const validator = new Validator({
    form,
    rules: authClientValidationRules,
  });

  if (validator.form) {
    validator.form.onsubmit = async (evt) => {
      evt.preventDefault();

      const errors = validator.errorMessages;
      const values = validator.getValues() as FormValues;

      if (Object.keys(errors).length > 0) {
        const errorMessages = Object.values(errors).join("...and...");
        return alert(errorMessages);
      }

      const { email, password } = values as Required<FormValues>;

      if (!submitButton) {
        return alert("Pulsante del modulo mancante");
      }

      try {
        submitButton.innerText = "Invio in corso";
        submitButton.disabled = true;

        const { user } = await signInWithEmailAndPassword(
          auth,
          email,
          password
        );

        const token = await user.getIdToken();
        window.location.href = `/?token=${token}`;
      } catch (error) {
        submitButton.innerText = "Accedi";
        submitButton.disabled = false;

        alert(error);
      }
    };
  }
</script>
```

Con questi in atto, abbiamo gestito l'autenticazione!

Tuttavia, una domanda che potrebbe rimanere nel tuo cuore è, perché esattamente stiamo inviando il token dell'utente nell'URL di reindirizzamento della homepage?

## Implementazione delle pagine protette

Ogni pagina della nostra applicazione è generata staticamente tranne `index.astro`, ovvero la homepage.

La homepage è renderizzata lato server perché vogliamo assicurarci che sia protetta, ovvero solo gli utenti autenticati atterrano qui.

Discuteremo di come lo faremo, ma prima dobbiamo scrivere del codice che viene eseguito sul server qui.

### Inizializzazione di Firebase sul server

Durante l'inizializzazione del progetto, abbiamo scaricato una chiave privata per l'accesso al server. Questo è un file JSON nella forma:

```js
{
  type: "...",
  project_id: "..."
   // altre proprietà
}
```

Abbiamo bisogno di questi valori per inizializzare la nostra applicazione server. Quindi, crea un file `.env` per memorizzare questi segreti. Quindi, divideremo le chiavi JSON in variabili di ambiente individuali come mostrato di seguito:

```js
FIREBASE_PRIVATE_KEY_ID = "...";
FIREBASE_PRIVATE_KEY = "...";
FIREBASE_PROJECT_ID = "...";
FIREBASE_CLIENT_EMAIL = "...";
FIREBASE_CLIENT_ID = "...";
FIREBASE_AUTH_URI = "...";
FIREBASE_TOKEN_URI = "...";
FIREBASE_AUTH_PROVIDER_CERT_URL = "...";
FIREBASE_CLIENT_CERT_URL = "...";
```

Salva il file `env`. Senza questo, non saremo in grado di accedere alle risorse dell'applicazione dal nostro server.

> ✨ Curiosità: come discusso nel Capitolo 5, stiamo fornendo il supporto di Typescript per questi valori di ambiente in `.env.d.ts`.

### Protezione della route della homepage

Una volta che un utente ha effettuato correttamente l'accesso, Firebase genera un ID token univoco che funge da identificatore univoco e fornisce l'accesso a varie risorse, come Firebase Cloud Storage.

Ho fatto riferimento a questo come token di autenticazione. Useremo questo ID token per riconoscere l'utente sul nostro server.

> ✨ Curiosità: i token ID di Firebase sono di breve durata e durano un'ora.

Considera il flusso di seguito:

<figure>
    <img src="images/ch7/protected-route-flow.png" width="70%" alt="Il flusso della route protetta" align="center">
    <figcaption><em>Il flusso della route protetta.</em></figcaption>
    <br><br><br>
</figure>

- Il flusso inizia con l'utente che atterra sulla homepage.
  > Nota che i seguenti passaggi vengono eseguiti sul server, ovvero all'interno della sezione frontmatter della nostra pagina renderizzata lato server.
- Quindi, recupera l'ID token dell'utente dall'URL (utente per la prima volta) o dai cookie della richiesta (utente di ritorno).
- Verifica la validità del token. Useremo l'SDK server di Firebase (Firebase admin) per verificarlo.
- Se il token non è valido o non esiste, l'utente non è autorizzato. Reindirizzali alla pagina `/signin`.
- Se il token è valido, imposta il `token` come cookie.

> ✨Curiosità: impostando il token tramite cookie, possiamo rimuovere il token dall'URL e aggiornare senza perdere lo stato di accesso dell'utente. Ogni richiesta invierà indietro il cookie al server, dove possiamo ricontrollare la sua validità.

Ora, ecco l'implementazione:

```js
// 📂 src/pages/index.astro

// ...
import { serverApp } from "@scripts/firebase/initServer";
import { getAuth } from "firebase-admin/auth";
import { TOKEN } from "@constants/cookies";

// Ottieni il token client dal parametro URL
const url = new URL(Astro.request.url);
const urlTokenParam = url.searchParams.get("token");

// Ottieni il token dai cookie
const cookieToken = Astro.cookies.get(TOKEN);
const token = urlTokenParam || cookieToken.value;

if (!token) {
  // Utente non autorizzato. Reindirizza all'accesso
  return Astro.redirect("/signin");
}

const auth = getAuth(serverApp);

try {
  // verifica il token di autenticazione
  await auth.verifyIdToken(token);

  // imposta il cookie del token
  // Nota che la costante "TOKEN" si riferisce alla stringa "X-Token."
  Astro.cookies.set(TOKEN, token, {
    path: "/",
    httpOnly: true,
    secure: true,
  });
} catch (error) {
  console.error("Impossibile decodificare il token", {
    fromCookie: !!cookieToken.value,
    fromUrl: !!urlTokenParam,
  });

  // Si è verificato un errore, ad esempio token non valido. Reindirizza all'accesso
  return Astro.redirect("/signin");
}
```

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2015.41.52.png" width="70%" alt="Il cookie del token impostato nella risposta del browser" align="center">
    <figcaption><em>Il cookie del token impostato nella risposta del browser.</em></figcaption>
    <br><br><br>
</figure>

### Aggiornamento dell'URL di reindirizzamento

Quando un utente accede correttamente, l'utente sembra qualcosa come `localhost:3000/?token=${some-long-string}`.

Dopo aver eseguito la nostra convalida del token sul server e restituito la pagina HTML protetta, possiamo aggiornare l'URL per rimuovere il parametro `token`.

```js
// Prima
localhost:3000/?token=${some-long-string}

// Dopo
localhost:3000
```

Questo non è necessario, ma un bel tocco di UX.

Poiché vogliamo farlo sul client, la nostra soluzione di riferimento è aggiungere uno script client alla pagina!

Considera la soluzione di seguito:

```html
<!-- 📂 src/pages/index.astro -->
<!-- ... -->

<script>
  // Miglioramento: rimuovi il token dall'URL dopo che la pagina è stata analizzata.
  const url = new URL(window.location.href);
  const urlTokenParam = url.searchParams.get("token");

  if (urlTokenParam) {
    // elimina il parametro token dall'URL
    url.searchParams.delete("token");

    // aggiorna la cronologia senza un aggiornamento con il nuovo URL
    window.history.pushState({}, "", url.href);
  }
</script>
```

La soluzione è probabilmente facile da ragionare, con il fulcro dopo aver ottenuto il parametro di ricerca che è `window.history.pushState(...)`. [^2]

### Disconnessione di un utente dalla pagina protetta

La sezione in alto a sinistra della barra di navigazione dell'applicazione include un pulsante di disconnessione. Quando un utente fa clic su questo, lo disconnetteremo dall'applicazione.

Per disconnettere un utente, useremo l'SDK client di Firebase per disconnettere un utente dal dispositivo.

Tuttavia, ricorda che la pagina index protetta controlla il valore del cookie di richiesta `token`.

Quando disconnettiamo un utente utilizzando l'SDK client di Firebase, il token client emesso rimane valido per un massimo di un'ora (a seconda di quando è stato emesso).

Quindi, considera il flusso per la nostra soluzione di seguito:

<figure>
    <img src="images/ch7/sign-out-flow.png" width="50%" alt="Il flusso di disconnessione dell'utente." align="center">
    <figcaption><em>Il flusso di disconnessione dell'utente..</em></figcaption>
    <br><br><br>
</figure>

Iniziamo la nostra implementazione aggiornando l'applicazione client per gestire l'evento di clic sul pulsante di disconnessione e avviare il nostro flusso come mostrato di seguito:

```html
<!-- 📂 src/pages/layouts/BaseLayout.astro -->
<!-- ... -->
<script>
  import { auth } from "@scripts/firebase/init";

   // Prendi il pulsante di disconnessione
  const signoutButton = document.getElementById("sign-out-button") as
    | HTMLButtonElement
    | undefined;

  if (signoutButton) {
    // Aggiungi un listener di eventi di clic al pulsante
    signoutButton.addEventListener("click", async () => {
      try {
        // Disabilita il pulsante mentre disconnettiamo l'utente
        signoutButton.disabled = true;
        // Cambia il testo del pulsante per leggere "Disconnessione in corso ..."
        signoutButton.innerText = "Disconnessione in corso ...";
        // Invalida il cookie http del server
        const response = await fetch("/api/auth/signout", {
          method: "POST",
        });

        if (!response.ok) {
          throw new Error("disconnessione del server fallita");
        }
  /**
  	* disconnetti l'utente tramite il metodo signOut
  * sul modulo di autenticazione di Firebase
  */
        await auth.signOut ();
  // Reindirizza alla pagina di accesso
        window.location.href = "/signin";
      } catch (error) {
        signoutButton.disabled = false;
        alert(error);
      }
    });
  }
</script>
```

Stiamo facendo una richiesta a `/api/auth/signout`, ma la route API non esiste.

Cambiamolo con il seguente codice:

```js
// 📂 src/pages/api/auth/signout.ts
// ...

import { TOKEN } from "@constants/cookies";

export const post: APIRoute = (ctx) => {
  ctx.cookies.delete(TOKEN, {
    path: "/",
  });

  return {
    body: JSON.stringify({ message: "disconnessione avvenuta con successo" }),
  };
};
```

Dopo una disconnessione riuscita, prova a visitare la pagina protetta `localhost:3000` e verrai automaticamente reindirizzato a `/sign`.

Ora stiamo cucinando con il gas! 🔥

## Configurazione dell'archiviazione cloud

Abbiamo una grande parte della nostra applicazione funzionante, in gran parte l'autenticazione e la protezione della pagina index. Tuttavia, stiamo proteggendo una pagina vuota al momento. Quindi gli utenti non possono registrare o visualizzare le registrazioni di altri utenti.

Risolvamolo configurando l'archiviazione cloud per salvare le registrazioni degli utenti sul server.

Vai alla console di Firebase e fai clic su "Visualizza tutte le funzionalità di build" per trovare il servizio di archiviazione cloud.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.33.40@2x.png" width="70%" alt="Visualizzazione di tutte le funzionalità di build nella console di Firebase" align="center">
    <figcaption><em>Visualizzazione di tutte le funzionalità di build nella console di Firebase.</em></figcaption>
    <br><br><br>
</figure>

Successivamente, seleziona il servizio di archiviazione.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.33.58@2x.png" width="70%" alt="Selezione del servizio di archiviazione" align="center">
    <figcaption><em>Selezione del servizio di archiviazione.</em></figcaption>
    <br><br><br>
</figure>

Quindi inizia la configurazione.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.34.29@2x.png" width="70%" alt="Cliccando su inizia nella pagina del servizio di archiviazione" align="center">
    <figcaption><em>Cliccando su inizia nella pagina del servizio di archiviazione.</em></figcaption>
    <br><br><br>
</figure>

Mantieni le regole di archiviazione così come sono:

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.34.40@2x.png" width="70%" alt="La regola di archiviazione predefinita" align="center">
    <figcaption><em>La regola di archiviazione predefinita.</em></figcaption>
    <br><br><br>
</figure>

Quindi seleziona una posizione del server.

BeAudible è una startup ipotetica degli Stati Uniti, quindi sceglierò una posizione negli Stati Uniti qui.

<figure>
    <img src="images/ch7/CleanShot%202023-05-26%20at%2015.35.33@2x.png" width="70%" alt="Selezione di una posizione di archiviazione" align="center">
    <figcaption><em>Selezione di una posizione di archiviazione.</em></figcaption>
    <br><br><br>
</figure>

Una volta completata la configurazione, visita la pagina di archiviazione e copia il nome del bucket nella forma `gs://{name-of-project}.appspot.com.`

<figure>
    <img src="images/ch7/CleanShot%202023-05-27%20at%2016.43.07.png" width="70%" alt="Il nome del bucket di archiviazione" align="center">
    <figcaption><em>Il nome del bucket di archiviazione.</em></figcaption>
    <br><br><br>
</figure>

Eccellente!

Quando caricheremo e otterremo le registrazioni degli utenti, avremo bisogno di questo per connetterci ai server di archiviazione.

## Caricamento delle registrazioni audio

L'interfaccia utente del registratore è alimentata da un componente React Recorder idratato tramite la direttiva `client:load`.

```js
<Recorder client:load>...</Recorder>
```

Apri il componente `Recorder` e considera il callback `onAudioDownload`.

```js
// src/components/AudioRecorder.tsx
// ...
<VoiceRecorder
  onAudioDownload={(blob: Blob) => {
    // 👀 carica la registrazione
  }}
/>
```

Dopo che un utente ha completato la registrazione, questo callback verrà invocato. Il nostro primo compito è andare avanti e caricare il blob audio sul server.

<figure>
    <img src="images/ch7/upload-flow.png" width="70%" alt="Invio del blob audio a un endpoint del server" align="center">
    <figcaption><em>Invio del blob audio a un endpoint del server.</em></figcaption>
    <br><br><br>
</figure>

### Gestione dei caricamenti tramite una route API

Creiamo l'endpoint API che riceverà il blob audio dal client.

Considera il flusso per la nostra soluzione di seguito:

<figure>
    <img src="images/ch7/save-audio-recording-flow.png" width="70%" alt="Il diagramma di flusso dell'endpoint di salvataggio della registrazione" align="center">
    <figcaption><em>Il diagramma di flusso dell'endpoint di salvataggio della registrazione.</em></figcaption>
    <br><br><br>
</figure>

Ora, ecco il codice annotato:

```js
// 📂 src/pages/api/recording.ts
// ...
import type { APIRoute } from "astro";

// nanoid verrà utilizzato per generare ID univoci
import { nanoid } from "nanoid";
import { TOKEN } from "@constants/cookies";
import { getAuth } from "firebase-admin/auth";
import { BUCKET_NAME } from "@constants/firebase";
import { getStorage } from "firebase-admin/storage";
import { serverApp } from "@scripts/firebase/initServer";

// ottieni il modulo di autenticazione del server firebase
const auth = getAuth(serverApp);

export const post: APIRoute = async (ctx) => {
  // Crea una risposta di errore
  const authUserError = new Response("Utente non autenticato", { status: 401 });

  try {
    // Ottieni il cookie del token
    const authToken = ctx.cookies.get(TOKEN).value;

    // non presente, restituisci la risposta di errore
    if (!authToken) {
      return authUserError;
    }

    // verifica il token dell'utente
    await auth.verifyIdToken(authToken);
  } catch (error) {
    /**
     * Restituisci la risposta di errore, ad esempio,
     * se la verifica del token fallisce
     */
    return authUserError;
  }

  try {
    // Ottieni il blob audio dalla richiesta del client
    const blob = await ctx.request.blob();

    // Ottieni l'accesso all'archiviazione firebase
    const storage = getStorage(serverApp);
    const bucket = storage.bucket(BUCKET_NAME);

    // converti il Blob in un Buffer nativo di Node per l'archiviazione sul server
    const buffer = Buffer.from(await blob.arrayBuffer());
    const file = bucket.file(`recording-${nanoid()}.wav`);

    // salva nell'archiviazione firebase
    await file.save(buffer);

    // restituisci una risposta di successo
    return {
      body: JSON.stringify({
        message: "Registrazione caricata",
      }),
    };
  } catch (error) {
    console.error(error);
    return new Response("Qualcosa è andato terribilmente storto", {
      status: 500,
    });
  }
};
// ...
```

### Caricamento delle registrazioni dal client

Ora che abbiamo l'endpoint API pronto a ricevere le richieste del client, andiamo avanti e carichiamo le registrazioni degli utenti dal client.

Invece di intasare i nostri componenti dell'interfaccia utente con la logica di caricamento, trovo più gestibile spostare tale logica aziendale lontano dai componenti dell'interfaccia utente e, nel nostro caso, avere questo collocato con lo stato dell'applicazione gestito tramite `nanastores`.

Ricorda `nanostores`?

Useremo [nanostores](https://github.com/nanostores/nanostores) per la gestione dello stato. La libreria `~1kb` è semplice ed efficiente per il nostro caso d'uso.

Crea un nuovo file `audioRecording.ts` per gestire lo stato della registrazione e anche per essere responsabile dell'esposizione di un metodo `uploadRecording`.

Considera l'implementazione di seguito:

```js
// 📂 src/stores/audioRecording.ts
import { atom } from "nanostores";

/**
 * Rappresentazione dello stato deterministica
 */
type Store =
  | {
      blob: null,
      status: "idle",
    }
  | {
      blob: Blob,
      status: "uploading" | "completed" | "failed",
    };

/**
 * Convenzione di denominazione opzionale: $[name_of_store]
 * invece di [name_of_store]Store
 *, ovvero $audioRecording invece di audioRecordingStore
 */
export const $audioRecording =
  atom <
  Store >
  {
    // Inizializza l'atomo con lo stato predefinito
    blob: null,
    status: "idle",
  };

/**
 * azione di caricamento della registrazione audio
 */
export const uploadRecording = async (blob: Blob) => {
  // Aggiorna lo stato di $audioRecording a "uploading."
  $audioRecording.set({
    status: "uploading",
    blob,
  });

  try {
    // Richiesta POST al nostro endpoint di registrazione
    const response = await fetch("/api/recording", {
      method: "POST",
      body: blob, // passa il blob come corpo della richiesta
    });

    if (response.ok) {
      // Successo? Aggiorna lo stato a "completed."
      $audioRecording.set({
        status: "completed",
        blob,
      });
    } else {
      // Richiesta fallita. Aggiorna lo stato a "failed."
      $audioRecording.set({
        status: "failed",
        blob,
      });
    }
  } catch (error) {
    $audioRecording.set({
      status: "failed",
      blob,
    });
  } finally {
    // dopo 't' ripristina lo stato a idle
    const timeout = 3000;
    setTimeout(() => {
      $audioRecording.set({
        status: "idle",
        blob: null,
      });
    }, timeout);
  }
};
```

Il nostro stato dell'interfaccia utente è ben rappresentato e l'azione di caricamento è definita. Tuttavia, questo avrà effetto solo quando utilizzato nel componente dell'interfaccia utente.

### Reagire ai cambiamenti dell'interfaccia utente nei componenti del framework

Ora aggiorneremo il componente dell'interfaccia utente `AudioRecorder` per reagire allo stato nel negozio `$audioRecording` come mostrato di seguito:

```js
// 📂 src/components/AudioRecorder.tsx

/**
 * Il hook useStore aiuterà con i rerender dei componenti React.
 * In termini semplici, si collegherà al negozio e reagirà a qualsiasi cambiamento.
 */
import { useStore } from "@nanostores/react";
import { VoiceRecorder } from "react-voice-recorder-player";
// Importa il negozio e l'azione di caricamento della registrazione
import { $audioRecording, uploadRecording } from "@stores/audioRecording";

type Props = {
  cta?: string,
};

export const Recorder = (props: Props) => {
  // Ottieni lo stato attuale dell'applicazione dal negozio
  const state = useStore($audioRecording);

  // Reagisci in modo deterministico in base allo stato del negozio
  switch (state.status) {
    case "idle":
      return (
        <div>
          <VoiceRecorder
            // 👀 Invoca uploadRecording dopo che un utente ha completato la registrazione
            onAudioDownload={(blob: Blob) => uploadRecording(blob)}
          />

          {props.cta}
        </div>
      );
    /** 
 Mostra l'interfaccia utente rilevante durante lo stato di caricamento. 
**/
    case "uploading":
      return (
        <div className="flex items-center justify-center w-56 h-56 border border-gray-200 rounded-lg bg-gray-50 dark:bg-gray-800 dark:border-gray-700">
          <div className="px-3 py-1 text-xs font-medium leading-none text-center text-blue-800 bg-blue-200 rounded-full animate-pulse dark:bg-blue-900 dark:text-blue-200">
            Caricamento in corso ...
          </div>
        </div>
      );
    /** 
 Mostra l'interfaccia utente rilevante durante lo stato di errore. 
**/
    case "failed":
      return (
        <div className="bg-red-400 rounded-md py-6 px-3 text-slate-100 motion-safe:animate-bounce">
          Si è verificato un errore durante il caricamento della tua
          registrazione
        </div>
      );
    /** 
 Mostra l'interfaccia utente rilevante durante lo stato completato. 
**/
    case "completed":
      return (
        <div className="bg-green-400 rounded-md py-6 px-3 text-slate-100 motion-safe:animate-bounce">
          Registrazione pubblicata con successo!
        </div>
      );
    /** 
 Controllo esaustivo di Typescript
 @see https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking
**/

    default:
      const _exhaustiveCheck: never = state;
      return _exhaustiveCheck;
  }
};
```

Ora, un utente dovrebbe essere in grado di registrare nel browser e andremo avanti e salveremo la registrazione sul nostro backend!

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2019.15.22@2x.png" width="70%" alt="Visualizzazione delle registrazioni salvate nell'emulatore di Firebase" align="center">
    <figcaption><em>Visualizzazione delle registrazioni salvate nell'emulatore di Firebase.</em></figcaption>
    <br><br><br>
</figure>

## Recupero dei dati dal server

Stiamo salvando correttamente le registrazioni degli utenti, ma al momento non possono essere visualizzate sulla homepage.

Risolvamolo.

La nostra soluzione è recuperare le registrazioni sul server e inviare la pagina HTML renderizzata al client.

Ecco la soluzione del codice:

```js
// 📂 src/pages/index.astro


import { BUCKET_NAME } from "@constants/firebase";
import LinkCTA from "@components/LinkCTA.astro";
import AudioPlayer from "@components/AudioPlayer.astro";
// ...

// Rappresenta le registrazioni con l'alias di tipo "Audible"
type Audible = { url: string; timeCreated: string };

// audibles conterrà l'elenco degli "Audible"
let audibles: Audible[] = [];
const storage = getStorage(serverApp);


try {
   /**
	 *  Dopo aver verificato il token di autenticazione dell'utente
  	 * e aver impostato il cookie del token ...
	*/
    try {
    // ottieni tutte le registrazioni nel bucket di archiviazione
    const bucket = storage.bucket(BUCKET_NAME);
    const [files] = await bucket.getFiles();

    audibles = await Promise.all(
      files.map(async (file) => {
        const [metadata] = await file.getMetadata();

        // restituisci l'url e i metadati timeCreated
        return {
          url: file.publicUrl(),
          timeCreated: metadata.timeCreated,
        };
      })
    );
  } catch (error) {
    console.error(error);
    console.error("Errore durante il recupero degli audibles");
    return Astro.redirect("/signin");
  }
}

//...

```

Ora aggiorna la sezione del modello del componente per renderizzare gli "audibles". Sfrutteremo il componente `AudioPlayer`, passandogli l'`url` udibile e i metadati `timeCreated`.

```html
<div class="flex flex-col items-center">
    {
      audibles.length === 0 ? (
        <>
          <Empty />
          <LinkCTA href="/record">Registra</LinkCTA>
        </>
      ) : (
        audibles
          .sort((a, b) =>
            new Date(a.timeCreated) < new Date(b.timeCreated) ? 1 : -1
          )
          .map((audible) => (
            <AudioPlayer url={audible.url} timeCreated={audible.timeCreated} />
          ))
      )
    }
</div>
```

Nel codice sopra, visualizziamo un'interfaccia utente `Empty` se non ci sono audibles. Altrimenti, renderizziamo un elenco ordinato di audibles.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2019.06.31@2x.png" width="70%" alt="Rendering dell'elenco ordinato delle registrazioni audio" align="center">
    <figcaption><em>Rendering dell'elenco ordinato delle registrazioni audio.</em></figcaption>
    <br><br><br>
</figure>

## Invio di moduli HTML

L'ultimo pezzo del puzzle nella nostra applicazione è la gestione dell'invio del modulo di feedback.

Ho incluso questa funzionalità per mostrare un esempio di gestione di un modulo all'interno della stessa pagina renderizzata lato server, ovvero senza creare un endpoint API per gestire la richiesta del modulo.

Dai un'occhiata all'elemento del modulo e nota come il suo attributo method sia impostato su `POST`:

```js
// 📂 src/layouts/BaseLayout.astro
// ...
<form class="mx-auto flex" method="POST">
  ...
</form>
```

Per impostazione predefinita, il browser invierà una richiesta POST al server quando questo modulo viene inviato, che possiamo catturare e reagire.

Nella sezione frontmatter della pagina `index.astro`, possiamo aggiungere una condizione per gestire le richieste del modulo di feedback come mostrato di seguito:

```js
// ...
if (Astro.request.method === "POST") {
  try {
    // Ottieni i dati del modulo
    const data = await Astro.request.formData();
    /**
     * Ottieni il valore del feedback.
     * Corrisponde al valore dell'elemento di input del modulo con il nome "feedback".
     */
    const feedback = data.get("feedback");

    // Fai qualcosa con i dati
    console.log({ feedback });

    // Fai qualcosa con i dati
  } catch (error) {
    if (error instanceof Error) {
      console.error(error.message);
    }
  }
}
// ...
```

Sto mantenendo questo semplice registrando solo il feedback sul server. Tuttavia, nel mondo reale, potremmo salvare questo valore in un database. Il fulcro qui è ricevere i valori del modulo, come mostrato sopra.

<figure>
    <img src="images/ch7/CleanShot%202023-05-29%20at%2019.14.07@2x.png" width="70%" alt="I dati del feedback registrati" align="center">
    <figcaption><em>I dati del feedback registrati.</em></figcaption>
    <br><br><br>
</figure>

## Conclusione

Astro è ottimo per costruire siti web incentrati sui contenuti come blog, landing page, ecc. Tuttavia, possiamo fare molto di più con Astro!

Supponiamo che tu possa costruire l'applicazione come un'applicazione multi-pagina (MPA), ovvero non un'applicazione a pagina singola, e puoi sfruttare le isole di interattività (component islands). In tal caso, puoi costruirla con Astro.

[^1]: Cos'è un JWT? [https://jwt.io/introduction](https://jwt.io/introduction)
[^2]: Il metodo pushState: [https://developer.mozilla.org/en-US/docs/Web/API/History/pushState](https://developer.mozilla.org/en-US/docs/Web/API/History/pushState)
