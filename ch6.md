# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Capitolo 6: Rendering lato server (SSR) in Astro

Questo capitolo ti guiderà nell'abilitare l'SSR in un progetto Astro e discuteremo anche una panoramica dettagliata delle ampie funzionalità offerte da un progetto Astro con rendering lato server.

<br /> 
<br /> 
<br /> 
<br />

[![](images/ch1/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)

<br /> 
<br />

[![](images/ch1/view-project.png)](https://github.com/understanding-astro/ssr)

<br /> 
<br />

## Cosa imparerai

- Comprendere come abilitare l'SSR in un progetto Astro.
- Utilizzare le variabili d'ambiente per memorizzare segreti.
- Fornire routing server flessibile tramite rotte dinamiche.
- Comprendere il ciclo richiesta-risposta e le sue proprietà rilevanti.
- Sfruttare le rotte API di Astro per alimentare applicazioni robuste.

## Quando hai bisogno dell'SSR?

In un capitolo precedente, abbiamo discusso diverse tecniche di rendering per un'applicazione frontend. Il motivo era permetterci di prendere decisioni efficaci su quando scegliere una tecnica di rendering rispetto a un'altra.

Riassumerò brevemente perché potremmo aver bisogno dell'SR in un progetto Astro. Ricorda che la tua esperienza può variare, quindi fai sempre riferimento ai concetti di base discussi nel Capitolo 3: Costruisci la tua isola di componenti.

Ora, i seguenti sono i punti in cui potremmo aver bisogno di abilitare l'SSR in un progetto Astro:

- **Contenuto soggetto a frequenti cambiamenti.**: Potremmo aver bisogno dell'SSR se il contenuto di una pagina cambia frequentemente, piuttosto che utilizzare una pagina costruita staticamente che richiederebbe una ricostruzione per ogni nuovo cambiamento.
- **La necessità di endpoint API**: L'SSR ci consente di creare endpoint API mantenendo i dati sensibili nascosti dai client. Vedremo come fare questo più avanti nel capitolo.
- **Creazione di pagine con accesso limitato**: Per limitare l'accesso a una pagina, abilita il rendering lato server per la gestione lato server dei privilegi utente.

## Come abilitare l'SSR

Ok, ecco come inizia tutto. Per abilitare l'SSR in un progetto Astro, imposta l'opzione di configurazione `output` su `server` nel file `astro.config.mjs`.

```ts
// 📂 astro.config.mjs

import { defineConfig } from "astro/config";

export default defineConfig({
  // Questo abiliterà l'SSR
  output: "server",
});
```

E questo è tutto!

Vediamo questo in azione avviando un nuovo progetto con il seguente comando:

```ts
npm create astro@latest --  --template=minimal --yes --skip-houston ssr
```

Questo utilizzerà il template `minimal`, `--skip-houston` salterà l'animazione di Houston e l'opzione `--yes` salterà tutti i prompt e accetterà i valori predefiniti.

Ora, cambia directory in `ssr` e avvia il progetto:

```bash
cd ssr && npm start
```

L'app dovrebbe essere eseguita su un server locale con una singola pagina `index.astro`.

Se costruiamo l'applicazione per la produzione tramite `npm build`, dovremmo avere la singola pagina `index.astro` pre-renderizzata, cioè costruita staticamente.

<figure>
    <img src="images/ch6/CleanShot%202023-04-22%20at%2007.13.56.png" width="70%" alt="Rendering statico della pagina index.astro." align="center">
    <figcaption><em>Rendering statico della pagina index.astro.</em></figcaption>
    <br><br><br>
</figure>

Per ribadire, un'applicazione pre-renderizzata è essenzialmente un sito statico, cioè non renderizzato lato server.

Per avviare il rendering lato server, cambiamo la configurazione per includere la proprietà `output` come mostrato di seguito:

```js
// 📂 src/astro.config.mjs
import { defineConfig } from "astro/config";

// https://astro.build/config
export default defineConfig({
  output: "server",
});
```

Se eseguiamo nuovamente la build di produzione, avremo un errore nella console.

```She
[error] Cannot use `output: 'server'` without an adapter. Please install and configure the appropriate server adapter for your final deployment.
```

## Distribuire un progetto SSR

La causa principale dell'errore sopra è che per costruire la tua applicazione per il rendering lato server, il comando di build di Astro deve sapere su quale server verrà eventualmente distribuito.

L'SSR richiede un runtime del server, cioè il codice che viene eseguito all'interno del server che renderizza le nostre pagine Astro. Per ottenere questo, Astro fornisce adattatori che corrispondono al nostro runtime di distribuzione.

Un adattatore consente ad Astro di fare due cose. Innanzitutto, determinare l'ambiente di runtime del server. In secondo luogo, generare uno script che esegue il codice SSR sul runtime specificato.

<figure>
    <img src="images/ch6/astro_adapter_needs.png" width="70%" alt="Le esigenze dell'adattatore Astro.." align="center">
    <figcaption><em>Le esigenze dell'adattatore Astro..</em></figcaption>
    <br><br><br>
</figure>

Al momento della scrittura, gli adattatori Astro disponibili sono Cloudfare, Deno, Netlify, NodeJS e Vercel.

Possiamo distribuire il nostro progetto SSR su uno qualsiasi di questi runtime con adattatori supportati nativamente.

Per installare uno qualsiasi di questi adattatori, utilizza il comando:

```bash
npx astro add [name-of-adapter]
```

`[name-of-adapter]` potrebbe essere `cloudfare`, `deno`, `netlify`, `node` o `vercel`.

Raccomando di consultare il [riferimento ufficiale](https://docs.astro.build/en/guides/deploy/) per qualsiasi adattatore di cui hai bisogno nel tuo progetto, poiché sarebbe irragionevole coprire tutti questi nel libro. Tuttavia, ci atterremo a `netlify` andando avanti.

Per aggiungere l'adattatore `netlify`, vai avanti ed inserisci il seguente comando nel terminale:

```bash
npx astro add netlify
```

Questo installerà l'adattatore e aggiornerà il nostro file di configurazione come segue:

```js
import { defineConfig } from "astro/config";
// 👀 guarda qui
import netlify from "@astrojs/netlify/functions";

// https://astro.build/config
export default defineConfig({
  output: "server",
  // 👀 guarda qui
  adapter: netlify(),
});
```

Essenzialmente, l'adattatore viene importato nella seconda riga della configurazione e aggiunto alla proprietà `adapter`.

Ora esegui nuovamente il comando di build:

```js
npm run build
```

Questo costruirà con successo il nostro progetto SSR per la produzione generando snippet di codice specifici per `netlify` nelle directory `dist` e `.netlify`.

Ora, siamo in affari 🚀

## Usa l'adattatore corretto

È ovvio che dopo aver aggiunto un adattatore, il progetto dovrebbe essere distribuito all'adattatore specificato, `netlify`, e non a qualche altro provider, ad esempio, `vercel`.

Usa l'adattatore corretto per il tuo runtime di distribuzione.

<figure>
    <img src="images/ch6/adapter_deploy.png" width="70%" alt="Distribuire un adattatore Vercel su Netlify è sbagliato." align="center">
    <figcaption><em>Distribuire un adattatore Vercel su Netlify è sbagliato.</em></figcaption>
    <br><br><br>
</figure>

I nostri effettivi passaggi di distribuzione varieranno a seconda del runtime del server distribuito. Ad esempio, per Netlify, possiamo seguire i passaggi descritti nella distribuzione di un sito statico nel Capitolo 1. Questi passaggi saranno identici per runtime simili come Vercel.

Per altri runtime, le guide di distribuzione ufficiali di Astro [deployment guides](https://docs.astro.build/en/guides/deploy/) fanno un ottimo lavoro nello spiegare i passaggi di distribuzione richiesti.

## SSR con pagine statiche

Con la proprietà di configurazione `output` impostata su `server`, ogni pagina nel nostro progetto Astro sarà renderizzata lato server. Tuttavia, c'è una grande possibilità che potremmo voler generare una o più pagine staticamente al momento della build, cioè alcune pagine renderizzate lato server e altre pre-renderizzate.

<figure>
    <img src="images/ch6/hybrid_rendering.png" width="50%" alt="Avere un mix di pagine renderizzate lato server e staticamente." align="center">
    <figcaption><em>Avere un mix di pagine renderizzate lato server e staticamente.</em></figcaption>
    <br><br><br>
</figure>

In tali casi, possiamo optare per il pre-rendering aggiungendo `export const prerender = true` a qualsiasi pagina che supporta l'esportazione di variabili, ad esempio `.astro`, `.mdx`, `.ts` e `.js`.

Proviamo questo creando una nuova pagina `about.astro` con il seguente contenuto:

```js
// 📂 src/pages/about.astro

---
// 👀 nota l'esportazione prerender
export const prerender = true;
---

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    <title>Astro</title>
  </head>
  <body>
    <h1>About us</h1>
  </body>
</html>

```

Con l'esportazione `prerender`, la pagina `about` sarà renderizzata staticamente al momento della build, mentre la pagina `index` rimane renderizzata lato server.

Esegui `npm run build` per vedere questo in azione.

<figure>
    <img src="images/ch6/CleanShot%202023-04-22%20at%2008.33.08.png" width="70%" alt="Pagine generate staticamente e lato server nello stesso progetto." align="center">
    <figcaption><em>Pagine generate staticamente e lato server nello stesso progetto.</em></figcaption>
    <br><br><br>
</figure>

## Dal Richiesta alla Risposta

L'interazione tra un client e un server può essere semplificata in due passaggi:

- il client effettua una **richiesta**.
- il server invia una **risposta**.

Le due principali entità in questa interazione semplificata sono la richiesta del client e la risposta del server. Fortunatamente, con il rendering lato server, possiamo accedere ai dettagli dell'oggetto richiesta e risposta.

### L'oggetto Richiesta

L'oggetto `request` può essere accesso sul globale `Astro` come mostrato di seguito:

```js
---
 const request = Astro.request
---
```

L'oggetto contiene informazioni sulla richiesta corrente ed è rappresentato dall'interfaccia standard [Request](https://developer.mozilla.org/en-US/docs/Web/API/Request) dell'API fetch.

```js
interface Request extends Body {
    readonly cache: RequestCache
    readonly credentials: RequestCredentials;
    readonly destination: RequestDestination;
    readonly headers: Headers;
    readonly integrity: string;
    readonly keepalive: boolean;
    readonly method: string;
    readonly mode: RequestMode;
    readonly redirect: RequestRedirect;
    readonly referrer: string;
    readonly referrerPolicy: ReferrerPolicy;
    readonly signal: AbortSignal;
    readonly url: string;
    clone(): Request;
}
```

Ad esempio, possiamo accedere alle intestazioni della richiesta tramite `Astro.request.headers` e l'URL della richiesta corrente come stringa tramite `Astro.request.url`.

### L'oggetto Risposta

L'oggetto `Response` è l'interfaccia corrispondente che rappresenta la risposta a una richiesta. Questo è anche rappresentato dall'interfaccia standard [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) dell'API Fetch.

Invece di accedere all'oggetto sul globale `Astro`, l'oggetto `Response` viene creato utilizzando il costruttore `Response()`.

Il costruttore `Response()` ha la seguente firma:

```js
new Response(body, options);
```

Dove `body` definisce il corpo della risposta e `options` è un oggetto contenente impostazioni personalizzate da applicare alla risposta, cioè `status`, `statusText` e `headers`.

Ad esempio, potremmo aggiornare la nostra pagina `index` per restituire una nuova risposta se presumibilmente fossimo in beta - rappresentato da una semplice variabile.

```js
---
const isBeta = true;

if (isBeta) {
  return new Response("app non disponibile - riprova più tardi", {
    status: 200,
    statusText: "OK!",
  });
}
---

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    <title>Astro</title>
  </head>
  <body>
    <h1>Siamo live!</h1>
  </body>
</html>
```

Invece di restituire la pagina `HTML`, ora dovremmo avere una semplice risposta di testo inviata al client.

<figure>
    <img src="images/ch6/CleanShot%202023-04-22%20at%2010.43.19.png" width="70%" alt="Restituire una semplice risposta di testo al client." align="center">
    <figcaption><em>Restituire una semplice risposta di testo al client.</em></figcaption>
    <br><br><br>
</figure>

C'è anche un oggetto `response` sul globale `Astro`. Accidenti!
Tuttavia, è importante notare che questo non è lo stesso del costruttore dell'oggetto `Response`. Quindi, riscrivere il nostro esempio per utilizzare `Astro.response` fallirà.

```js
---
const isBeta = true;

if (isBeta) {
  // ❌ Questo è sbagliato e fallirà
  return new Astro.response("app non disponibile - riprova più tardi", {
    status: 200,
    statusText: "Eccellente!",
  });
}
---
```

<figure>
    <img src="images/ch6/CleanShot%202023-04-22%20at%2011.28.52.png" width="70%" alt="Errore: Astro.response non è un costruttore." align="center">
    <figcaption><em>Errore: Astro.response non è un costruttore.</em></figcaption>
    <br><br><br>
</figure>

Questo perché `Astro.response` rappresenta l'inizializzatore dell'oggetto risposta. Viene utilizzato per impostare le `options` sulla risposta del server, cioè `status`, `statusText` e `headers`.

Ad esempio, per impostare un'intestazione personalizzata sulla risposta del server, potremmo fare quanto segue:

```js
// 📂 src/pages/index.astro
---
Astro.response.headers.set("beta_id", "some_header_value");
---

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    <title>Astro</title>
  </head>
  <body>
    <h1>Siamo live!</h1>
  </body>
</html>

```

Il server restituirà la pagina `HTML` e la nostra intestazione personalizzata `beta_id`.

<figure>
    <img src="images/ch6/CleanShot%202023-04-22%20at%2011.31.50.png" width="70%" alt="Impostare un'intestazione personalizzata sulla risposta del server." align="center">
    <figcaption><em>Impostare un'intestazione personalizzata sulla risposta del server.</em></figcaption>
    <br><br><br>
</figure>

### Risposta di reindirizzamento

È abbastanza comune ricevere una richiesta del client e eseguire un reindirizzamento sul server.

Ci sono due modi per ottenere questo in Astro.

Il primo è sfruttare l'oggetto `Response` standard tramite `Response.redirect`.

Considera un caso in cui vogliamo reindirizzare un utente a un'altra pagina se non è loggato, come mostrato di seguito:

```js
{/** 📂 src/index.astro **/}
---
const getIsLoggedOut = () => true;
const isLoggedOut = getIsLoggedOut();

if (isLoggedOut) {
  return Response.redirect(`${Astro.request.url}about`, 307);
}
---
```

In questo esempio, chiamiamo `Response.redirect` mentre gli passiamo un URL di reindirizzamento e un codice di stato, cioè:

```js
Response.redirect(URL, status);
```

È importante notare che l'`URL` in questo caso è un percorso assoluto. Quindi costruire da `Astro.request.url` che punta al percorso base assoluto, ad esempio, `http://localhost:3001/`.

Quando non è loggato, l'utente verrà reindirizzato alla pagina `about` e il codice di stato opzionale `307` indica un reindirizzamento temporaneo.

Come abbiamo visto sopra, costruire l'URL assoluto potrebbe diventare inutilmente complesso. Fortunatamente, c'è un modo alternativo per eseguire un reindirizzamento.

Possiamo anche sfruttare il metodo `Astro.redirect` per reindirizzare a un'altra pagina. Ad esempio, potremmo riscrivere la nostra soluzione per utilizzare `Astro.redirect` come mostrato di seguito:

```js
---
const getIsLoggedOut = () => true;
const isLoggedOut = getIsLoggedOut();

if (isLoggedOut) {
  return Astro.redirect("/about", 307);
}
---
```

Abbiamo un'API molto più semplice qui. Possiamo reindirizzare semplicemente passando il percorso relativo a cui reindirizzare. Il codice di stato è anche opzionale qui.

> È importante notare che i reindirizzamenti dovrebbero essere fatti nei componenti di pagina, cioè non all'interno di altri componenti, ad esempio, layout o componenti di base.

### Utilità per la manipolazione dei cookie

In modalità SSR, potremmo aver bisogno di leggere o manipolare i cookie. Bene, Astro ci copre con `Astro.cookies`. Questo contiene utilità per leggere e utilizzare i cookie in modalità SSR.

Considera gli esempi di recupero di un cookie:

```js
// Ottieni un oggetto AstroCookie
const cookieObject = Astro.cookies.get("coooookiee");

// Ottieni il valore stringa del cookie
const cookieValue = cookieObject.value;

// Analizza il valore del cookie tramite JSON.parse. Restituisce un oggetto se il cookie è un JSON valido. Altrimenti, genera un errore.

const cookieJSON = cookieObject.json();

// Analizza il valore del cookie come Numero
const cookieNumber = cookieObject.number();

// Analizza il cookie come booleano
const cookieBoolean = cookieObject.boolean();
```

Questa è molta flessibilità!!

Possiamo anche verificare se un cookie esiste con il metodo `has`, come mostrato di seguito:

```js
// verifica se il cookie "cooooookies" esiste. restituisce un booleano
const hasCookie = Astro.cookies.has("cooooookies");
```

È anche possibile impostare un cookie come mostrato di seguito:

```js
// Imposta un cookie
Astro.cookies.set("cooookiees", "the-cookie-value");
```

La firma per `Astro.cookies.set` è mostrata di seguito:

```js
// Astro.set(key, value, options)
key: string,
value: string | number | boolean | object,
options?: CookieOptions) => void
```

Nota come possono essere impostati diversi tipi di valore del cookie e passate opzioni di cookie aggiuntive se necessario, ad esempio, `domain`, `encode`, `expires`, `maxAge` o `httpOnly`.

### L'indirizzo IP della richiesta

Comprendere gli [indirizzi IP](https://en.wikipedia.org/wiki/IP_address) è al di là dello scopo di questo libro. Tuttavia, possiamo accedere all'indirizzo IP della richiesta sul server tramite la proprietà `Astro.clientAddress`.

Di seguito un semplice esempio:

```js
---
const ip = Astro.clientAddress;
---

<div>Il tuo indirizzo IP è: {ip}</div>
```

---

## Variabili d'ambiente

Se sei completamente nuovo alle variabili d'ambiente, potresti pensare, _"Ehi, cosa sono le variabili d'ambiente e perché dovrei preoccuparmi?"_

In generale, le variabili d'ambiente ci aiutano a memorizzare informazioni importanti come chiavi API o dati sensibili senza doverle mai rivelare ai client che accedono alla tua applicazione.

Come qualsiasi segreto, le variabili d'ambiente possono essere leggermente complicate da gestire. Devi sapere esattamente dove trovarle, come usarle e, soprattutto, come tenerle al sicuro da occhi indiscreti.

### Recupero delle variabili d'ambiente

In Astro, le variabili d'ambiente sono accessibili sull'oggetto `import.meta.env`.

Quindi, ad esempio, se avessimo un valore `CAT_API_TOKEN`, lo accederemmo come segue:

```js
---
import.meta.env.CAT_API_TOKEN
---
```

Se sei familiare con le variabili d'ambiente negli ambienti node, noterai che questo differisce dall'oggetto classico `process.env`. Astro sfrutta Vite, che utilizza la funzionalità Javascript [import.meta](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import.meta).

### Variabili d'ambiente predefinite

Tutti abbiamo segreti.

Non ne sono del tutto sicuro. Lasciami riformulare: la maggior parte delle persone ha segreti.

Allo stesso modo, ogni progetto Astro ha alcuni segreti predefiniti, alias variabili d'ambiente, pronti all'uso. Considera i valori predefiniti di seguito:

```js
// Ottieni la modalità in cui il sito Astro è in esecuzione: "development" | "production"
import.meta.env.MODE;

// Il sito è in esecuzione in produzione? restituisce true o false
import.meta.env.PROD;

// Il sito è in esecuzione in sviluppo? restituisce true o false
import.meta.env.DEV;

// L'URL di base del sito Astro
import.meta.env.BASE_URL;

// Ottieni l'URL finale distribuito del sito Astro
import.meta.env.SITE;

// Ottieni il prefisso per i link alle risorse generate da Astro
import.meta.env.ASSETS_PREFIX;
```

Per `import.meta.env.BASE_URL`, è importante notare che questo predefinito sarà `/` a meno che non sia esplicitamente dichiarato nella configurazione del progetto. ad esempio:

```js
import { defineConfig } from "astro/config";

export default defineConfig({
  base: "/docs",
});
```

Astro utilizzerà ora `/docs` come radice per le nostre pagine e risorse nella build di sviluppo e produzione.

Allo stesso modo, `import.meta.env.SITE` si basa sulla proprietà `site` impostata nella configurazione di astro, ad esempio:

```js
import { defineConfig } from "astro/config";

export default defineConfig({
  site: "https://www.ohansemmanuel.com",
});
```

Astro utilizzerà questo URL completo per generare la sitemap del sito e gli URL canonici dove rilevanti.

`import.meta.env.ASSETS_PREFIX` si basa anche sull'opzione `build.assetsPrefix` impostata nella configurazione del progetto, ad esempio:

```js
import defineConfig from "astro/config";

export default defineConfig({
  build: {
    assetsPrefix: "https://cdn.example.com",
  },
});
```

Questo può essere utilizzato se le risorse sono servite da un dominio diverso rispetto al sito corrente, ad esempio, con il prefisso `https://cdn.example.com`, le risorse saranno recuperate da `https://cdn.example.com/_astro/...`. Questo implica che i file nella directory di build predefinita di astro `./dist/astro` devono essere caricati nella directory CDN per servire le risorse.

Phew! Fuori con i segreti!

### Creazione di variabili d'ambiente

Non serve a molto se non possiamo creare i nostri segreti. Accidenti, aiuta con il mistero.

Il modo più comune per creare variabili d'ambiente è utilizzare i file `.env`.

Ad esempio, creiamo un file `.env` nella directory principale del nostro progetto con il seguente contenuto:

```js
// 📂 src/.env
CAT_API_TOKEN = "this-is-the-cat-production-token";
```

Possiamo quindi accedere al segreto lato server tramite `import.meta.env.CAT_API_TOKEN`.

Devo menzionare che è possibile esporre alcune variabili d'ambiente al client (browser). Per fare questo, prefissa la variabile d'ambiente con un `PUBLIC_`, ad esempio:

```js
PUBLIC_INSENSITIVE_TOKEN = "this-is-public";
```

`PUBLIC_INSENSITIVE_TOKEN` sarà ora accessibile sia lato server che lato client. Questo è un segreto aperto. Chiunque, e intendo chiunque, può vedere il tuo bucato sporco qui. Usa questo solo per variabili d'ambiente non sensibili.

Ricorda che le variabili d'ambiente sono disponibili solo nel codice lato server per impostazione predefinita. Prefissa le variabili d'ambiente con `PUBLIC_` per esporle al client.

È anche possibile eseguire il tuo progetto e fornire variabili d'ambiente dalla CLI, come mostrato di seguito:

```bash
CAT_API_TOKEN="this-is-the-cat-production-token npm run dev"
```

In questo caso, `CAT_API_TOKEN` sarà disponibile sia lato server che lato client. Usa con cautela. Diciamo i segreti solo alle persone di cui ci fidiamo e non ci fidiamo mai ciecamente di un client, ad esempio, il browser di un utente.

### IntelliSense di Typescript

Non otteniamo il supporto IntelliSense di Typescript se tentiamo di accedere a `CAT_API_TOKEN` in `pages/index.astro` dopo aver creato il file `.env`.

<figure>
    <img src="images/ch6/CleanShot%202023-04-23%20at%2009.44.07.png" width="70%" alt="Nessun IntelliSense di Typescript per la nostra variabile d'ambiente personalizzata." align="center">
    <figcaption><em>Nessun IntelliSense di Typescript per la nostra variabile d'ambiente personalizzata.</em></figcaption>
    <br><br><br>
</figure>

Siamo sviluppatori professionisti; dai. Risolviamo questo problema.

Troveremo un file `src/env.d.ts` con progetti avviati con un template Astro. Altrimenti, vai avanti e creane uno.

Ecco il contenuto iniziale del file se esiste già:

```ts
/// <reference types="astro/client" />
```

Estendiamo l'interfaccia `ImportMeta` predefinita che fornisce le definizioni dei tipi per `import.meta.env` aggiungendo quanto segue:

```ts
interface ImportMetaEnv {
  readonly CAT_API_TOKEN: string;
  // aggiungi altre variabili d'ambiente personalizzate...
}
```

E voilà! Typescript conosce i nostri segreti - per il meglio.

<figure>
    <img src="images/ch6/CleanShot%202023-04-23%20at%2009.50.10.png" width="70%" alt="IntelliSense di Typescript attivato." align="center">
    <figcaption><em>IntelliSense di Typescript attivato.</em></figcaption>
    <br><br><br>
</figure>

## Rotte dinamiche

Le rotte statiche sono probabilmente facili da ragionare. Ad esempio, i file `.astro`, `.md` e `.mdx` nella directory `src/pages` diventeranno automaticamente pagine sul nostro sito web.

Tuttavia, a volte abbiamo bisogno di rotte dinamiche per evitare ripetizioni. Questo accade tipicamente quando abbiamo diverse rotte con minimi cambiamenti nell'interfaccia utente.

Ad esempio, se stessimo vendendo prodotti sul nostro sito web, avremmo una rotta diversa per ogni prodotto.

```ts
// esempio di rotte per diversi prodotti
www.example.com/product/understanding-astro
www.example.com/product/astro-a-to-z
www.example.com/product/astro-for-beginners
www.example.com/product/fullstack-astro
```

```ts
// ❌ Fornire più pagine per ogni prodotto
/pages/understanding-astro.astro
/pages/astro-a-to-z
/pages/astro-for-beginners
/pages/fullstack-astro
```

La struttura URL delle pagine dei prodotti potrebbe essere rappresentata da `www.example.com/product/${name}` dove `name` significa il nome del prodotto.

Invece di creare diverse pagine per rappresentare ogni prodotto, possiamo gestire dinamicamente il routing dei prodotti in uno dei due modi.

### 1. Parametri nominati

Possiamo rappresentare le variabili nel percorso della rotta con un parametro nominato circondato da parentesi quadre. Ad esempio, creando un file nella directory `pages` come segue:

```js
/pages/products/[product].astro
```

Possiamo quindi ottenere il valore del percorso `product` sulla pagina come segue:

```js
{
  /** 📂 src/pages/[product].astro **/
}
<h1>{Astro.params.product}</h1>;
```

In alternativa:

```js
---
 const {product} = Astro.params
---

<h1>{product}</h1>
```

Ora, se visitiamo la pagina `/products/understanding-astro`, dovremmo avere il titolo del prodotto visualizzato.

<figure>
    <img src="images/ch6/CleanShot%202023-04-24%20at%2010.25.23.png" width="70%" alt="Ottenere i valori del percorso della rotta dinamica." align="center">
    <figcaption><em>Ottenere i valori del percorso della rotta dinamica.</em></figcaption>
    <br><br><br>
</figure>

Nella maggior parte dei casi, il nostro parametro di percorso variabile includerà un identificatore univoco, ad esempio, `/pages/products/[id].astro`.

Lo stesso routing funziona.

È anche possibile sfruttare più parametri nominati nel percorso della rotta, come mostrato di seguito:

```js
{/** /products/[product]_[id].astro **/}
<h1>Nome del prodotto: {Astro.params.product}</h1>
<h1>ID del prodotto: {Astro.params.id}</h1>
```

Questo sarà abbinato a un URL simile a `/products/understanding-astro_09u34359534530903453450`

<figure>
    <img src="images/ch6/CleanShot%202023-04-24%20at%2010.31.22.png" width="70%" alt="Abbinare più parametri nominati della rotta." align="center">
    <figcaption><em>Abbinare più parametri nominati della rotta.</em></figcaption>
    <br><br><br>
</figure>

### 2. Parametri rest

I parametri rest forniscono la massima flessibilità nel nostro routing URL. Ad esempio, possiamo utilizzare `[...path]` per abbinare percorsi di file di qualsiasi profondità. Dove `path` potrebbe essere rappresentato da qualsiasi stringa, ad esempio, `[...file]` o `[...somestring]`.

Considera le seguenti pagine dei prodotti:

```js
/products/product-id
/products/category/product-id/
/products/types/category/product-id
```

Le rotte sopra saranno tutte abbinate dalla pagina `pages/products/[...path].astro`, e possiamo accedere all'intero percorso stringa dinamico all'interno del nostro codice.

Ad esempio, crea un file in `/pages/products/[...path].astro` con il seguente contenuto:

```js
---
const { path } = Astro.params;
console.log({ path });
---

<h1>Ciao</h1>
```

Per i percorsi sopra, la variabile `path` corrisponde a `product-id`, `category/product-id` e `types/category/product-id`.

Con grande potere viene grande responsabilità.

Con l'aumentata flessibilità che i percorsi rest forniscono, viene la responsabilità di gestire i percorsi nel nostro codice. Ad esempio, considera come potremmo gestire i percorsi multipli dei prodotti di seguito:

```js
---
// Ottieni il percorso della rotta dinamica
const { path } = Astro.params;

// Tieni un elenco di tutti i percorsi previsti e dei dati corrispondenti, ad esempio, il titolo.
const page = [
  {
    path: undefined,
    title: "Visualizza tutti i prodotti"
  },
  {
    path: "product-id",
    title: "Un prodotto",
  },
  {
    path: "category/product-id",
    title: "Un elemento di categoria del prodotto",
  },
  {
    path: "types/category/product-id",
    title: "Un elemento di tipo categoria del prodotto",
  },
];

// Questo è un percorso valido? cioè, esiste nel nostro elenco?
const relevantPageDetails = page.find((v) => v.path === path);

if (!relevantPageDetails) {
  // reindirizza se la pagina dinamica non è valida.
  return Astro.redirect("/404");
}
---

// renderizza il titolo della pagina
<h1>{relevantPageDetails.title}</h1>
```

<figure>
    <img src="images/ch6/CleanShot%202023-04-24%20at%2012.42.28@2x.png" width="70%" alt="Rendering dei percorsi dei parametri rest." align="center">
    <figcaption><em>Rendering dei percorsi dei parametri rest.</em></figcaption>
    <br><br><br>
</figure>

È importante notare che se il `path` è undefined, il percorso root sarà abbinato, cioè corrisponde a `pages/product`.

Mentre questo dimostra l'uso dei percorsi rest nelle pagine renderizzate lato server, è un esempio artificiale in cui abbiamo assunto la stringa letterale "product-id".

Nel mondo reale, la stringa letterale sarà rappresentata da diverse stringhe di ID prodotto piuttosto che `product-id`; e potremmo non sapere quali sono in anticipo!

Come abbiamo fatto nella soluzione precedente, mantenere un enorme elenco di tutti gli ID prodotto nella nostra applicazione diventa insostenibile.

Per questo caso d'uso, un modo per ottenere questo sarebbe aggiornare la nostra soluzione per avere una logica di abbinamento sufficientemente complessa, ad esempio, tramite espressioni regolari, perché non conosciamo gli ID prodotto in anticipo.

```js
---
const { path = "index" } = Astro.params;

const page = [
  {
    match: /some-regex/,
    title: "Visualizza tutti i prodotti",
  },
  {
    match: /some-regex/,
    title: "Un prodotto",
  },
  {
    match: /some-regex/,
    title: "Un elemento di categoria del prodotto",
  },
  {
    match: /some-regex/,
    title: "Un elemento di tipo categoria del prodotto",
  },
];

const relevantPageDetails = page.find((v) => path.match(v.match));

if (!relevantPageDetails) {
  return Astro.redirect("/404");
}
---

<h1>{relevantPageDetails.title}</h1>
```

Come questione di preferenza personale, ho giurato un giuramento di sangue per evitare i percorsi rest per più percorsi di pagine SSR quando non posso determinare deterministiciamente le variabili di percorso in anticipo.

A volte semplice è meglio.

In questo caso, suggerisco di separare le pagine, cioè creare più directory e lasciare che il routing automatico predefinito di Astro entri in gioco.

Ad esempio, abbina il percorso `category/product-id` creando una pagina in `category/[id]` e `types/category/[id]` per abbinare la rotta `types/category/product-id`.

Possono anche essere composti con un layout comune o componenti condivisi se hanno interfacce utente identiche.

### Ordine di priorità

Come abbiamo discusso, i percorsi URL possono essere abbinati in modi diversi, il che solleva la domanda, cosa succede quando diversi percorsi di file abbinano lo stesso percorso URL nel nostro progetto?

Bene, Astro deve prendere una decisione, e questo seguendo l'elenco di priorità di seguito:

1. Le rotte statiche, cioè senza parametri di percorso, hanno la massima priorità, ad esempio, `/pages/products/this-is-a-product`.
2. Le rotte dinamiche con parametri nominati hanno la prossima priorità, ad esempio, `/pages/products/[id]`.
3. Le rotte dinamiche con parametri rest hanno la priorità più bassa, ad esempio, `/pages/products/[...path]`.
4. Seguendo quanto sopra, eventuali pareggi saranno risolti in ordine alfabetico.

<figure>
    <img src="images/ch6/route_priority.png" width="70%" alt="Ordine di priorità delle rotte dal primo all'ultimo." align="center">
    <figcaption><em>Ordine di priorità delle rotte dal primo all'ultimo.</em></figcaption>
    <br><br><br>
</figure>

## Endpoint del server

Gli endpoint del server sono come le armi segrete nel nostro arsenale quando eseguiamo funzioni lato server.

Possono essere utilizzati come endpoint API REST per eseguire funzioni come l'accesso al database, autenticazioni e verifiche senza esporre dati sensibili al client, cioè possiamo eseguire in modo sicuro il codice sul server in tempo reale in queste funzioni.

Considera lo stato attuale del nostro progetto con una directory `page/products`. Cosa succederebbe se volessimo creare una rotta API per gestire alcune richieste del client? Come faremmo questo?

### Creazione di endpoint del server

Per creare una rotta API in modalità `server`, crea un file `.ts` o `.js` all'interno della directory `pages`. Facoltativamente, potresti vedere endpoint creati con il tipo di dati che l'endpoint restituisce nel nome del file, ad esempio, `.json.ts`

Preferisco mantenere gli endpoint del server semplici e omettere nomi di file aggiuntivi. Creiamo un file `api.ts` e gestiamo le richieste `GET` in arrivo come mostrato di seguito:

```js
// 📂 pages/products/api
import type { APIRoute } from "astro";

export const get: APIRoute = (ctx) => {
  return {
    body: JSON.stringify({
      message: "Ciao mondo",
    }),
  };
};
```

- Nota il tipo `APIRoute` utilizzato sulla funzione `get`. Questo rappresenta la definizione del tipo di funzione della rotta API.
- Ogni funzione di rotta API riceve un oggetto contesto, ad esempio, rappresentato da `ctx`. L'[oggetto contesto](https://docs.astro.build/en/reference/api-reference/#endpoint-context) contiene proprietà rilevanti che esamineremo a breve.
- Come mostrato sopra, una funzione di rotta API può restituire una risposta con un `body`. La forma completa della risposta è mostrata di seguito:

  ```js
  {
     body: string
     encoding?: 'ascii' | 'utf8' | 'utf-8' | 'utf16le' |
  		 'ucs2' | 'ucs-2' | 'base64' | 'base64url' |
  		  'latin1' | 'binary' | 'hex'
  }
  ```

  Possiamo anche restituire una risposta standard tramite l'oggetto Response come mostrato di seguito:

  ```js
  import type { APIRoute } from "astro";

  export const get: APIRoute = (ctx) => {
    return new Response(
      JSON.stringify({
        message: "Ciao mondo",
      }),
      {
        status: 200,
      }
    );
  };
  ```

### Dettagli della richiesta

Accedere ai dettagli dell'oggetto richiesta è un gioco da ragazzi con le rotte API. Ad esempio, possiamo accedere all'oggetto richiesta sull'oggetto contesto per controllare le sue intestazioni, come mostrato di seguito:

```js
import type { APIRoute } from "astro";

export const get: APIRoute = (ctx) => {
  // controlla un'intestazione Authorization sulla richiesta
  const auth = ctx.request.headers.get("Authorization");

  // L'utente non è autorizzato a ottenere questa risorsa
  if (!auth) {
    return new Response(JSON.stringify({ message: "Non autorizzato" }), {
      status: 401,
    });
  }

  return new Response(JSON.stringify({ message: "Ciao mondo" }), {
    status: 200,
  });
};
```

Potremmo anche destrutturare le proprietà dell'oggetto contesto, ad esempio, l'oggetto richiesta, come mostrato di seguito:

```js
export const get: APIRoute = ({ request }) => {
  // ...
};
```

Mentre ottenere l'oggetto `request` è fantastico, considera l'elenco completo delle proprietà disponibili sull'oggetto contesto dell'endpoint:

```js
export const get: APIRoute = ({
  url,
  site,
  params,
  request,
  cookies,
  generator,
  redirect,
  clientAddress,
}) => {
  return new Response(JSON.stringify({ message: "Ciao mondo" }), {
    status: 200,
  });
};
```

Alcuni di questi dovrebbero essere familiari dalla discussione sugli oggetti richiesta e risposta sul globale `Astro`; tuttavia, ecco una rapida panoramica:

<br />

| Proprietà     | Cosa?                                                                                                       |
| ------------- | ----------------------------------------------------------------------------------------------------------- |
| url           | Un'interfaccia standard [URL](https://developer.mozilla.org/en-US/docs/Web/API/URL).                        |
| site          | La proprietà site dalla configurazione di astro.                                                            |
| params        | Un oggetto contenente i valori dei segmenti di percorso dinamici abbinati dalla richiesta.                  |
| request       | Un'interfaccia standard [Request](https://developer.mozilla.org/en-US/docs/Web/API/Request) dell'API Fetch. |
| cookies       | Simile a Astro.cookies. Contiene utilità per leggere e manipolare i cookie.                                 |
| generator     | Indica la versione di Astro che il nostro progetto sta eseguendo.                                           |
| redirect      | Simile a Astro.redirect.                                                                                    |
| clientAddress | Specifica l'indirizzo IP della richiesta. Simile a Astro.clientAddress                                      |

Le proprietà aliene qui sono `generator`, `url` e `params`.

`generator` è facile da ragionare, mentre `url` rappresenta un oggetto [URL](https://developer.mozilla.org/en-US/docs/Web/API/URL) costruito da `request.url` cioè identico a `new URL(request.url)`. Vale la pena menzionare che un oggetto simile può essere accesso sul globale `Astro` tramite `Astro.url`. Questo potrebbe tornare utile nelle pagine statiche.

Che dire di `params`? Bene, questo richiede una sezione separata quando discutiamo delle rotte dinamiche.

### Rotte API dinamiche

Il tessuto delle rotte dinamiche sulle pagine funziona la stessa magia sugli endpoint API.

Ad esempio, il nostro endpoint API è nel file `pages/products/api`. Cosa succederebbe se volessimo che le richieste del client fossero fatte nel formato: `GET /api/products/${id}`?

Hai notato la variabile `id`?

In questo caso, possiamo sfruttare le rotte dinamiche come mostrato di seguito:

```js
// 📂 pages/api/products/[id]

import type { APIRoute } from "astro";

export const get: APIRoute = async (ctx) => {
  // Ottieni l'ID del prodotto
  const productId = ctx.params.id;

  try {
    const response = await fetch("https://fakestoreapi.com/products/1");
    const data = await response.json();

    return new Response(
      JSON.stringify({
        ...data,
        // Aggiungi l'ID nel corpo della risposta
        id: productId,
      }),
      {
        status: 200,
      }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({
        message: "Si è verificato un errore.",
      }),
      {
        status: 500,
      }
    );
  }
};
```

Potrei averti sorpreso nel blocco di codice sopra! Tuttavia, la principale differenza qui è che stiamo raggiungendo un'API esterna (pensa al recupero dei dati da un database) e inviando la risposta al client.

Un altro punto critico è notare come l'ID specifico venga recuperato da `ctx.params.id`, dove `ctx` rappresenta l'oggetto contesto.

Se facciamo una richiesta GET a `api/products/astro-book-001`, dovremmo avere alcuni dati restituiti al client.

<figure>
    <img src="images/ch6/CleanShot%202023-04-25%20at%2008.57.00@2x.png" width="70%" alt="Testare l'API del prodotto su hopscotch.io" align="center">
    <figcaption><em>Impostare un'intestazione personalizzata sulla risposta del server.</em></figcaption>
    <br><br><br>
</figure>

Nota come qualsiasi "id" venga passato nel percorso della richiesta venga recuperato correttamente, ad esempio, `astro-book-001`.

<figure>
    <img src="images/ch6/CleanShot%202023-04-25%20at%2008.49.31@2x.png" width="70%" alt="L'ID del prodotto restituito nella risposta JSON." align="center">
    <figcaption><em>L'ID del prodotto restituito nella risposta JSON.</em></figcaption>
    <br><br><br>
</figure>

Per ribadire, possiamo ottenere i segmenti di percorso nel pattern della rotta dinamica tramite `context.params` e voilà! Abbiamo risolto il nostro caso d'uso.

Passare parametri di query alle richieste `GET` non è raro nel mondo reale. Accidenti, è un caso d'uso abbastanza comune!

Supponendo la seguente richiesta del client `GET api/products/astro-book-001?version=2&publishedDate=2023-06-12`, come gestiremmo questo?

È importante notare che `version` e `publishedDate` non saranno presenti in `context.params`. Tuttavia, possiamo ottenere questi parametri dall'oggetto `URL` come mostrato di seguito:

```js
// 📂 pages/api/products/[id]
export const get: APIRoute = async (ctx) => {
  const productId = ctx.params.id;

  // recupera i parametri di ricerca rilevanti, alias parametri di query URL
  const searchParams = ctx.url.searchParams;
  const version = searchParams.get("version");
  const publishedDate = searchParams.get("publishedDate");

  try {
    const response = await fetch("https://fakestoreapi.com/products/1");
    const data = await response.json();

    // Restituisci una nuova risposta con i parametri
    // "version" e "publishedDate" recuperati
    return new Response(
      JSON.stringify({
        ...data,
        version,
        publishedDate,
        id: productId,
      }),
      {
        status: 200,
      }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({
        message: "Si è verificato un errore",
      }),
      {
        status: 500,
      }
    );
  }
};
```

Il fulcro della soluzione è il seguente:

```js
// recupera i parametri di ricerca rilevanti, alias parametri di query URL
const searchParams = ctx.url.searchParams;
const version = searchParams.get("version");
const publishedDate = searchParams.get("publishedDate");
```

<figure>
    <img src="images/ch6/CleanShot%202023-04-25%20at%2009.13.04@2x.png" width="70%" alt="Recupero dei parametri di query in un endpoint del server." align="center">
    <figcaption><em>Recupero dei parametri di query in un endpoint del server.</em></figcaption>
    <br><br><br>
</figure>

### Directory API dedicata

Al momento della scrittura, le rotte API devono risiedere nella directory `pages` con le appropriate estensioni di file, ad esempio, `.ts` o `.js`.

Ad esempio, puoi avere `pages/anyFileName.js` che funge da endpoint del server.

Tuttavia, trovo più facile (e meglio) avere le mie rotte API del server in una directory `pages/api` dedicata invece di mescolarle in altre rotte di pagina.

Un vantaggio di questo è potenzialmente rendere più facile reindirizzare un sottodominio a un singolo percorso per tutte le rotte API, ad esempio, reindirizzare `api.my-website.com/...` a `my-website.com/api/...`.

D'altra parte, uno svantaggio discutibile è che rompiamo la collocazione di altre rotte, ad esempio, le pagine standard come `pages/products/...` avranno la loro rotta API associata in `api/products/...`. Questo è uno svantaggio e un compromesso che accetto felicemente nelle applicazioni di produzione.

### Supporto per altri metodi HTTP

Tutti i nostri esempi finora hanno utilizzato il metodo `get` all'interno delle nostre rotte API. Tuttavia, Astro supporta tutti gli altri metodi HTTP, come `post` o `delete`.

Considera il seguente esempio che estende il nostro endpoint `api/products/${id}` per includere più metodi:

```js
import type { APIRoute } from "astro";

// Gestisci le richieste GET del client
export const get: APIRoute = async (ctx) => {
  const productId = ctx.params.id;
  try {
    // recupera la risorsa remota
    const response = await fetch("https://fakestoreapi.com/products/1");
    const data = await response.json();

    // restituisci i dati e l'id param
    return new Response(
      JSON.stringify({
        ...data,
        id: productId,
      }),
      {
        status: 200,
      }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({
        message: "Si è verificato un errore",
      }),
      {
        status: 500,
      }
    );
  }
};

/**
 * Gestisci le richieste "DELETE"
 * "delete" è una parola riservata in Javascript. Quindi, il nome della funzione "del"
 */
export const del: APIRoute = async (ctx) => {
  const productId = ctx.params.id;
  try {
    const response = await fetch("https://fakestoreapi.com/products/1", {
      method: "DELETE",
    });
    const data = await response.json();

    return new Response(
      JSON.stringify({
        id: productId,
        message: "eliminato",
        title: data.title,
      }),
      {
        status: 202,
      }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({
        message: "Si è verificato un errore",
      }),
      {
        status: 500,
      }
    );
  }
};

/**
 * Gestisci le richieste "POST"
 */
export const post: APIRoute = async (ctx) => {
  // Ottieni i dati del corpo POST
  const data = await ctx.request.json();

  return new Response(
    JSON.stringify({
      message: "Creato",
      data,
    })
  );
};
```

Vai avanti e prova questi!

<figure>
    <img src="images/ch6/CleanShot%202023-04-25%20at%2008.53.33@2x.png" width="70%" alt="Effettuare una richiesta POST al nostro endpoint del server." align="center">
    <figcaption><em>Effettuare una richiesta POST al nostro endpoint del server.</em></figcaption>
    <br><br><br>
</figure>

Come fallback per gestire altri metodi HTTP, possiamo fornire una funzione `all` per abbinare i metodi che non hanno una funzione esportata corrispondente. Considera l'esempio di seguito:

```js
...
export const all: APIRoute = async (ctx) => {
  // Ottieni il metodo della richiesta
  const method = ctx.request.method;

  // Restituisci una risposta
  return new Response(
    JSON.stringify({
      method,
      message: "Metodo HTTP non supportato",
    }),
    {
      status: 501, // non supportato
    }
  );
};
```

Questo abbinerà i metodi non gestiti nella nostra implementazione, come le richieste `PATCH`.

<figure>
    <img src="images/ch6/CleanShot%202023-04-25%20at%2008.56.25@2x.png" width="70%" alt="Gestire i metodi non supportati in un endpoint del server." align="center">
    <figcaption><em>Gestire i metodi non supportati in un endpoint del server.</em></figcaption>
    <br><br><br>
</figure>

## Stream, oh stream

Ho scelto un titolo giocoso per questa sezione poiché coinvolge una funzionalità relativamente meno conosciuta di Astro: lo streaming del server.

### Cos'è lo streaming del server?

In generale, l'SSR si riferisce alla generazione di HTML sul server e all'invio di questo a un browser in risposta a una richiesta.

In teoria, possiamo suddividere questo in passaggi distinti:

- Il browser richiede una pagina
- Il server renderizza la pagina (e tutti i dati associati)
- Il server restituisce la **pagina completamente formata** al browser
- Il browser renderizza la pagina

<figure>
    <img src="images/ch6/send_full_page.png" width="70%" alt="Il server invia una pagina completamente formata al client." align="center">
    <figcaption><em>Il server invia una pagina completamente formata al client.</em></figcaption>
    <br><br><br>
</figure>

Ciò che è importante notare qui è che il server genera l'intero HTML della pagina e solo allora invia l'HTML al browser.

Ora, considera un approccio diverso.

Nella maggior parte dei casi, alcune parti della pagina HTML sono statiche e potrebbero essere inviate dal server immediatamente, cioè senza fare affidamento sul recupero di tutti i dati rilevanti.

Cosa succederebbe se il server potesse trasmettere l'`HTML` al browser mentre crea la pagina lato server?

<figure>
    <img src="images/ch6/server_send_chunks.png" width="70%" alt="Il server invia blocchi parziali al browser." align="center">
    <figcaption><em>Il server invia blocchi parziali al browser.</em></figcaption>
    <br><br><br>
</figure>

Questo è il fulcro dello streaming: trasmettere HTML a un browser mentre il server genera l'HTML.

### Perché dovremmo preoccuparci?

In teoria, i browser possono renderizzare HTML parziale[^1] e supportare la ricezione e la renderizzazione dei dati HTML in blocchi. Gli utenti possono visualizzare e interagire con una pagina mentre viene trasmessa piuttosto che aspettare che l'intera pagina venga inviata come un unico grande blocco.

Diverse applicazioni avranno bisogno di vari workaround. Tuttavia, lo streaming migliora il sovraccarico del server. Il server non ha bisogno di tanta memoria per bufferizzare intere pagine. Invierà incrementi di dati della pagina al browser rilasciando memoria per gestire più richieste e di conseguenza risparmiare sui costi di sovraccarico. Questo è un ottimo argomento per convincere il tuo capo che lo streaming è buono per i portafogli dell'azienda (a meno che la tua azienda non giochi al gioco sciocco di _bruciare quanti più soldi possibile_).

### Lo streaming è facile ma difficile

Ho cantato le lodi dello streaming. È concettualmente facile da ragionare. Tuttavia, nella pratica non è improbabile sperimentare alcuni casi d'uso difficili.

Un ottimo esempio è considerare il `<title>` di una pagina che va nel nostro `<head>` HTML. Tipicamente, il `<head>` è uno dei primi elementi che trasmettiamo al browser. Tuttavia, alcuni elementi all'interno del `<head>` potrebbero essere dinamici, ad esempio, potremmo avere un `<title>` nella forma `<title>{nome del prodotto} recuperato dal server<title>`.

Ciò che è probabile che accada è che trasmettiamo un `<title>` obsoleto prima di ottenere il nome del prodotto dal database (supponendo che il database sia la fonte esterna di dati qui).

Questo streaming fuori ordine rappresenta alcuni dei problemi più comuni che potremmo affrontare nella pratica. In questo esempio, possiamo fornire un segnaposto `<title>` generico e continuare a trasmettere.

Una volta che i dati diventano disponibili lato server, possiamo trasmettere un piccolo `<script>` che aggiorna il titolo della pagina al valore desiderato.

Ok, questo è abbastanza retroscena! Successivamente, esploriamo lo streaming in Astro!

### Streaming del server in Astro

Ora che sei convinto (non confuso) dell'importanza dello streaming del server, esploriamo come funziona lo streaming in Astro.

Forse la cosa più importante da sapere è che Astro supporta lo streaming per impostazione predefinita. Sì, hai sentito bene. I browser supportano anche nativamente lo streaming HTML.

Essenzialmente, all'interno del template Astro, Astro trasmetterà l'HTML che si verifica prima di raggiungere un confine asincrono.

Ad esempio, considera la pagina di base con un componente `<LoadPets/>` responsabile del recupero e della renderizzazione di alcuni dati sugli animali domestici da un database.

```js
---
import LoadPets from '../components/LoadPets.astro'
---

<html>
 <head>
   <title> Petsssss! </title>
 </head>
 <body>
   <h1>Questo è un sito sugli animali domestici</h1>
   <p> Considera quanto sono fantastici gli animali domestici ... </p>
   <LoadPets />
 </body>
</html>
```

In questo esempio artificiale, Astro trasmetterà le sezioni `<head>`, `<h1>` e `<p>` al browser prima di fermarsi per recuperare i dati in `<LoadPets />` e quindi trasmettere il suo risultato al browser quando pronto.

Esploriamo un esempio visivo.

Aggiorna il progetto `ssr` per avere una nuova pagina `streaming.astro` con il seguente contenuto:

```js
---
import Block from "../components/Block.astro";
---

<html>
  <head>
    <title>Streaming</title>
  </head>
  <body>
    <Block text="Block #1" delay={1000} />
    <Block text="Block #2" delay={2000} />
    <Block text="Block #3" delay={3000} />
    <Block text="Block #4" delay={4000} />
    <Block text="Block #5" delay={5000} />
  </body>
</html>

```

Il componente `<Block/>` riceve un `text` e un `delay` prop. `delay` rappresenta quanto tempo aspettare prima di renderizzare il suo template, cioè simulando una chiamata di richiesta di rete.

Ecco il componente `<Block/>`:

```js
{/** 📂 src/components/Block.astro **/}
---
import { sleep } from "../sleep";

interface Props {
  text: string;
  delay: number;
}

const { text, delay } = Astro.props;

await sleep(delay);
---

<div>
  {text}
</div>

<style>
  div {
    margin: 1rem 0;
    padding: 2rem 6rem;
    border-radius: 10px;
    background-color: blanchedalmond;
  }
</style>
```

Dove `sleep` è un'utilità come segue:

```js
// 📂 src/sleep.ts
export const sleep = (delay: number) =>
  new Promise((r) => setTimeout(r, delay));
```

Ora, vai al browser Chrome e visita la rotta `/streaming` per vedere le meraviglie dello streaming.

<figure>
    <img src="images/ch6/CleanShot%202023-04-26%20at%2011.47.56.png" width="70%" alt="Blocco iniziale trasmesso mentre si attende il Blocco #2." align="center">
    <figcaption><em>Blocco iniziale trasmesso mentre si attende il Blocco #2.</em></figcaption>
    <br><br><br>
</figure>

Ogni blocco di contenuto arriva uno alla volta!

È importante notare che non dobbiamo astrarre i bit asincroni nei componenti. Lo streaming funziona ugualmente con le promesse standard all'interno del template Astro:

```js
---
import Block from "../components/Block.astro";
import { sleep } from "../sleep";

const block5Promise = async () => {
  await sleep(1000);
  return "Block #5";
};
---

<html>
  <head>
    <title>Streaming</title>
  </head>
  <body>
    <Block text="Block #1" delay={1000} />
    <Block text="Block #2" delay={2000} />
    <Block text="Block #3" delay={3000} />
    <Block text="Block #4" delay={4000} />
    <p>{block5Promise}</p>
  </body>
</html>
```

Un fatto importante da notare qui è che Astro avvia i recuperi asincroni in parallelo quando i componenti asincroni fratelli sono nell'albero dei componenti.

Quindi nel nostro esempio, `Block #1` fino a `Block #5` iniziano a recuperare i dati in parallelo e non si bloccano a vicenda.

Quando `Block #4` viene renderizzato, `block5Promise` è già recuperato poiché impiega un secondo rispetto ai quattro secondi di `Block #4`. Quindi, il risultato di `block5` viene trasmesso insieme a `Block #4`.

Questo può essere difficile da comprendere tramite descrizioni testuali.

<figure>
    <img src="images/ch6/CleanShot%202023-05-25%20at%2013.44.47@2x.png" width="70%" alt="Descrivere il rendering parallelizzato di ogni blocco." align="center">
    <figcaption><em>Descrivere il rendering parallelizzato di ogni blocco.</em></figcaption>
    <br><br><br>
</figure>

Dai un'occhiata a questo nel tuo browser Chrome.

### Sfruttare lo streaming

Poiché Astro supporta lo streaming per impostazione predefinita, comprendere e applicarlo è il primo passo per sfruttare lo streaming.

Considera il seguente esempio:

```js
---
import { sleep } from "../sleep";

const getSomeData = async () => {
  await sleep(1000);
  return "some data ";
};

const getSomeOtherData = async () => {
  await sleep(200);
  return "another data";
};

const data = await getSomeData();
const otherData = await getSomeOtherData();
---

<html>
  <head>
    <title>Product</title>
  </head>
  <body>
    <h2>Un nome</h2>
    <p>{data}</p>
    <h2>Un fatto</h2>
    <p>{otherData}</p>
  </body>
</html>
```

Nell'esempio sopra, presumibilmente dobbiamo recuperare due risorse, `data` e `otherData`. Tuttavia, la nostra soluzione blocca lo streaming. Aspettiamo `await getSomeData()` e `await getSomeOtherData()` prima di inviare l'intera pagina al browser.

Se volessimo sfruttare lo streaming del server, potremmo renderizzare direttamente le promesse all'interno del markup:

```js
---
import { sleep } from "../sleep";

const getSomeData = async () => {
  await sleep(1000);
  return "some data ";
};

const getSomeOtherData = async () => {
  await sleep(200);
  return "another data";
};
---

<html>
  <head>
    <title>Product</title>
  </head>
  <body>
    <h2>Un nome</h2>
    <p>{getSomeData}</p>
    <h2>Un fatto</h2>
    <p>{getSomeOtherData}</p>
  </body>
</html>
```

Oppure estrarre il recupero dei dati nei componenti figli:

```js
---
import Data from '../components/Data.astro'
import OtherData from '../components/OtherData.astro'
---

<html>
  <head>
    <title>Product</title>
  </head>
  <body>
    <h2>Un nome</h2>
    <!-- Gestisci il recupero dei dati in <Data /> -->
    <Data />
    <h2>Un fatto</h2>
    <!-- Gestisci il recupero degli altri dati in <OtherData /> -->
    <OtherData />
  </body>
</html>
```

Eccellente!

## Conclusione

Il rendering lato server è potente e apre molte opportunità nella nostra applicazione. Tuttavia, con grande potere viene grande responsabilità. Quindi, prima di considerare di rendere ogni pagina della tua applicazione renderizzata lato server, considera i PRO e i CONTRO (ad esempio, come discusso nel Capitolo 3). Quindi, prendi la decisione giusta per la tua applicazione — è lì che risiede la vera responsabilità. E non dimenticare di sfruttare il rendering ibrido dove possibile.

[^1]: [https://en.wikipedia.org/wiki/Incremental_rendering](https://en.wikipedia.org/wiki/Incremental_rendering)
