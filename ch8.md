# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Capitolo 8: Crea le tue integrazioni Astro

Alla fine di questo capitolo, entrerai nell'ordine dei maghi che possiedono un grande potere per piegare Astro alla loro volontà con nuove funzionalità e comportamenti.

## Cosa imparerai

- La relazione tra Astro e il bundler di moduli Vite
- I diversi tipi di integrazioni disponibili in Astro
- Costruire la tua prima integrazione Astro
- Comprendere il ciclo di vita degli hook di Astro
- Approfondire la conoscenza della creazione di integrazioni di funzionalità personalizzate in Astro

## Astro e Vite

Prima di immergerci nel meraviglioso mondo delle integrazioni Astro, dobbiamo sapere chi alimenta la nave di costruzione di Astro - ed è [Vite](https://vitejs.dev/), lo strumento di build tutto incentrato su velocità, efficienza e flessibilità. Pensa a Vite come al nostro fidato co-pilota, che ci aiuta a impacchettare le nostre pagine web e a creare un ambiente di sviluppo fulmineo.

<figure>
    <img src="images/ch8/astro-vite-relationship.png" width="70%" alt="La relazione Astro Vite" align="center">
    <figcaption><em>La relazione Astro Vite.</em></figcaption>
    <br><br><br>
</figure>

Per costruire le integrazioni personalizzate che sogniamo, potremmo dover andare oltre Astro e avventurarci nel territorio di Vite, ad esempio personalizzando la fase di build con i plugin di Vite.

Ora, so che questo potrebbe non essere molto chiaro, soprattutto quando inizieremo a parlare di Vite nelle sezioni successive di questo capitolo. Ma non temere - ora sai perché Vite è essenziale per il processo di build, e te lo spiegherò con esempi nelle prossime sezioni di questo capitolo.

## Cosa sono le integrazioni Astro

Per definizione, le integrazioni Astro estendono Astro con nuove funzionalità e comportamenti all'interno del tuo progetto.

Ci troveremo a costruire tre tipi di integrazioni Astro, ovvero:

1. **Renderers**: queste integrazioni abilitano il rendering dei componenti di un framework (tipicamente rendering lato server e idratazione lato client). Esempi di questo includono le integrazioni ufficiali di React, Preact e Vue per Astro.
2. **Librerie**: queste integrazioni abilitano il supporto di librerie esterne all'interno di Astro. Esempi di questo includono le integrazioni ufficiali di Tailwind e Partytown.
3. **Funzionalità**: queste sono integrazioni che estendono il comportamento di Astro in un modo specifico, di solito per supportare un set di funzionalità definito dall'utente. Esempi includono l'integrazione ufficiale [sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/) che genera una sitemap[^1] quando costruisci il tuo progetto Astro.

Per la maggior parte delle persone, la maggior parte delle integrazioni che costruirai sarà per supportare una particolare funzionalità, cioè integrazioni di funzionalità. Questo sarà l'unico focus di questo capitolo. Una volta che avrai una conoscenza sufficiente della costruzione di integrazioni di funzionalità, potrai trasferire la conoscenza alle integrazioni di librerie o renderers.

Iniziamo con una integrazione Astro fittizia.

## Ciao mondo. Scusa, Ciao, Integrazione

<br /> 
<br />

[![](/images/ch7/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)
<br />
<br />

[![](/images/ch7/view-project.png)](https://github.com/understanding-astro/hello-astro-integration)

Facciamo in modo che tu ti familiarizzi con una semplice integrazione Astro di ciao mondo. Anche se presto brandiremo spade e uccideremo draghi, prima di tutto, devi essere introdotto agli strumenti del mestiere.

### Obiettivo del progetto

L'obiettivo della nostra prima integrazione Astro è probabilmente semplice: scriveremo una integrazione Astro personalizzata che registra automaticamente un messaggio di ciao mondo nella console del browser su ogni pagina dell'applicazione.

Hai capito?

Ho sentito un sì!

### La tua prima integrazione personalizzata

Affronteremo questa soluzione iniettando uno script su ogni pagina dell'applicazione.

Come?

Dove?

Quando?

Tieni i cavalli, amico!

Inizia avviando un nuovo progetto Astro con il comando familiare:

```js
npm create astro@latest hello-astro-integration
```

Ora che sei un professionista in questo, dai al progetto il nome che preferisci, ad esempio `hello-astro-integration` e usa un modello minimale (vuoto).

Apri la directory dell'applicazione nel tuo editor preferito e vai al file `astro.config.mjs`.

Il file `astro.config.mjs` include le opzioni di configurazione per il nostro progetto Astro. Qui è dove definiamo le integrazioni per il nostro progetto, cioè qui è dove avviene la magia.

Al momento, il nostro file `astro.config.mjs` dovrebbe essere nello stato vuoto predefinito, come mostrato di seguito:

```js
// 📂 astro.config.mjs
import { defineConfig } from "astro/config";

export default defineConfig({});
```

Cambiamolo aggiungendo un elenco vuoto di `integrations` alla configurazione:

```js
// 📂 astro.config.mjs
import { defineConfig } from "astro/config";

export default defineConfig({
  integrations: [], // 👀 guarda qui
});
```

In poche parole, una integrazione Astro è rappresentata da un oggetto con le proprietà `name` e `hooks`, come mostrato di seguito:

```js
// 📂 astro.config.mjs
import { defineConfig } from "astro/config";

// https://astro.build/config
export default defineConfig({
  // 👀 guarda qui
  integrations: [
    {
      name: "astro-hello",
      hooks: {},
    },
  ],
});
```

Nel blocco di codice sopra, abbiamo delineato l'oggetto nell'array `integrations`.

Il nome dell'integrazione è `astro-hello`. Discuteremo degli hook nella sezione successiva, ma rappresenta punti di "hook" estendibili all'interno del processo di ciclo di vita della build di Astro.

Ad esempio, sfruttiamo il primo hook nel processo di ciclo di vita chiamato `astro:config:setup`.

Questo hook è il punto di partenza per l'intero ciclo di vita della build. Viene attivato all'inizializzazione prima che Astro abbia risolto la configurazione del progetto. È il luogo perfetto per iniettare script su una nuova pagina o estendere la configurazione del progetto prima che venga risolta.

Approfittiamone passando l'hook nell'oggetto hooks e puntandolo a una funzione invocata quando l'hook viene attivato.

```js
// 📂 astro.config.mjs
import { defineConfig } from "astro/config";

export default defineConfig({
  integrations: [
    {
      name: "astro-hello",
      hooks: {
        // 👀 hook: callbackFn
        "astro:config:setup": (options) => {},
      },
    },
  ],
});
```

Nota il parametro `options` nel callback dell'hook. È un oggetto con la seguente definizione di tipo:

```js
{
  config: AstroConfig;
  command: 'dev' | 'build';
  isRestart: boolean;
  updateConfig: (newConfig: Record<string, any>) => void;
  addRenderer: (renderer: AstroRenderer) => void;
  addWatchFile: (path: URL | string) => void;
  injectScript: (stage: InjectedScriptStage, content: string) => void;
  injectRoute: ({ pattern: string, entryPoint: string }) => void;
}
```

Fortunatamente contiene il metodo `injectScript` che ci interessa:

```js
  injectScript: (stage: InjectedScriptStage, content: string) => void;
```

`stage` indica come il contenuto dello script `content` dovrebbe essere iniettato nella pagina, e ci sono quattro possibili valori [^2]: `head-inline`, `before-hydration`, `page`, e `page-ssr`.

L'opzione `page` impacchetterà e inietterà lo script con altri tag `<script>` definiti in qualsiasi componente Astro sulla pagina. L'output finale caricherà eventualmente questo con un `<script type="module>`.

Quando ho iniziato a sperimentare con l'API delle integrazioni, ho provato cose sciocche per far funzionare `injectScript`. Posso dirti con sicurezza che queste non funzioneranno:

```js
// 👀 Errore: Impossibile analizzare la sorgente per l'analisi dell'importazione
// perché il contenuto contiene una sintassi JS non valida.
injectScript("page", "console.log('Hello World')");

const log = () => console.log("me");
// 👀 Uncaught ReferenceError: log is not defined
options.injectScript("page", "log()");
```

Questo ti risparmia l'inutilità che ho sperimentato fino a quando non ho guardato nel codice sorgente di Astro.

Il parametro `content` stringa in `injectScript` si riferisce a un percorso di importazione. Questo è mostrato di seguito:

```js
import { defineConfig } from "astro/config";

// https://astro.build/config
export default defineConfig({
  integrations: [
    {
      name: "astro-hello",
      hooks: {
        "astro:config:setup": (options) => {
          //  👀 opzione "page" con un percorso di importazione
          options.injectScript(
            "page",
            `import '/src/scripts/
  globalLog.js'`
          );
        },
      },
    },
  ],
});
```

Poiché stiamo passando un percorso di importazione allo script, assicuriamoci che lo script esista.

Crea un nuovo script con il seguente contenuto in `src/scripts/globalLog.js`:

```js
// 📂 src/scripts/globalLog.js
const logger = () => {
  const msg = "Hello Integrations";
  console.log(`%c ${msg}`, "background: black;  color: yellow");
};

logger();
```

Il metodo `logger` chiama il metodo `console.log` con una stringa `Hello integrations` aggiungendo un po' di colore[^3] al messaggio.

E voilà!

Abbiamo la nostra prima integrazione che funziona come previsto.

<figure>
    <img src="images/ch8/CleanShot%202023-04-06%20at%2005.29.53.png" width="70%" alt="Log di integrazione funzionante stampato nella console del browser" align="center">
    <figcaption><em>Log di integrazione funzionante stampato nella console del browser.</em></figcaption>
    <br><br><br>
</figure>

Possiamo creare più pagine e il messaggio della console verrà registrato su ogni pagina dell'applicazione.

### Stampa di un messaggio nella console del server

Poiché abbiamo punti di hook nel processo di build di Astro, è anche possibile stampare log nella console del server.

Questo può essere utile per l'usabilità o per accertarsi che la nostra integrazione personalizzata funzioni come previsto.

Al momento, ecco come appare il disordine dei miei log del server:

<figure>
    <img src="images/ch8/CleanShot%202023-04-06%20at%2005.33.46.png" width="70%" alt="I (disordinati) log del server Astro" align="center">
    <figcaption><em>I (disordinati) log del server Astro.</em></figcaption>
    <br><br><br>
</figure>

I tuoi dovrebbero sembrare familiari. Questo è il risultato del processo incrementale di costruzione della nostra prima integrazione.

Andiamo avanti e stampiamo qualcosa nei log una volta che abbiamo iniettato con successo il nostro script nella pagina.

```js
// ...

hooks: {
    "astro:config:setup": (options) => {
      options.injectScript("page", `import '/src/scripts/
    globalLog.js'`);

     // 👀 aggiungi un nuovo log
     console.log("Injected hello integration script");
    },
},
```

Riavvia il server per una lavagna pulita e dovremmo avere il log stampato come mostrato di seguito:

<figure>
    <img src="images/ch8/CleanShot%202023-04-06%20at%2005.38.59.png" width="70%" alt="Il log del server dalla nostra integrazione ciao mondo" align="center">
    <figcaption><em>Il log del server dalla nostra integrazione ciao mondo.</em></figcaption>
    <br><br><br>
</figure>

Poiché siamo sviluppatori eleganti che si preoccupano dell'usabilità, andiamo avanti e facciamo in modo che il log sembri nativo rispetto agli altri log di Astro aggiungendo un po' di formattazione del testo e colore tramite `kleur`.

Installa il pacchetto `kelur`:

```js
npm install kleur
```

Una volta completata l'installazione, dovremmo avere un nuovo log nel server di sviluppo che legge:

```js
05:41:02 AM [astro] update /package-lock.json
```

<figure>
    <img src="images/ch8/CleanShot%202023-04-06%20at%2005.41.12.png" width="70%" alt="Esempio di log del server astro nativo" align="center">
    <figcaption><em>Esempio di log del server astro nativo.</em></figcaption>
    <br><br><br>
</figure>

`05:41:02` rappresenta l'ora corrente.

Per favore, non chiedermi perché sto scrivendo questo capitolo così presto al mattino.

Andiamo avanti e facciamo in modo che il nostro log sembri simile. Invece di usare solo `console.log`, introduciamo un `logServerMessage` che fa il nostro bel lavoro come mostrato di seguito:

```js
// 📂 astro.config.mjs

import kleur from "kleur";
import { defineConfig } from "astro/config";

// 👀 L'oggetto Intl.DateTimeFormat consente la formattazione
// sensibile alla lingua di data e ora.
const dateTimeFormat = new Intl.DateTimeFormat([], {
  hour: "2-digit",
  minute: "2-digit",
  second: "2-digit",
});

const logServerMessage = (message) => {
  // 👀 Ottieni una nuova stringa di data utilizzando l'oggetto dateTimeFormat
  const date = dateTimeFormat.format(new Date());

  // log nella console con colori e formattazione del testo di kleur
  console.log(`${kleur.gray(date)} ${kleur
    .bold()
    .cyan("[astro-hello-integration]")} ${message}
  `);
};

export default defineConfig({
  // ... stesso contenuto di prima
});
```

Ora dovremmo avere un bel messaggio di log che sembra nativo per Astro, cioè come gli altri log della console del server.

<figure>
    <img src="images/ch8/CleanShot%202023-04-06%20at%2005.47.14.png" width="70%" alt="Il log del server di integrazione personalizzata 'sensazione nativa'" align="center">
    <figcaption><em>Il log del server di integrazione personalizzata 'sensazione nativa'.</em></figcaption>
    <br><br><br>
</figure>

### Integrazioni personalizzate come funzioni di fabbrica

La nostra implementazione attuale sta iniziando a intasare il file di configurazione di Astro.

In pratica, invece di inserire la nostra integrazione Astro personalizzata, è probabile che viva in un file separato come funzione di fabbrica, cioè una funzione che crea e restituisce l'oggetto di integrazione Astro.

Facciamolo, cioè qualcosa di un refactoring.

Sposta l'intero contenuto dell'integrazione in un nuovo file `src/integrations/astro-hello.ts`.

```js
// 📂 src/integrations/astro-hello.ts
import kleur from "kleur";

const dateTimeFormat = new Intl.DateTimeFormat([], {
  hour: "2-digit",
  minute: "2-digit",
  second: "2-digit",
});

const logServerMessage = (message) => {
  const date = dateTimeFormat.format(new Date());
  console.log(`${kleur.gray(date)} ${kleur
    .bold()
    .cyan("[astro-hello-integration]")} ${message}
    `);
};

// 👀 Introduci una funzione di esportazione predefinita che restituisce l'oggetto di integrazione Astro.
export default function helloIntegration() {
  return {
    name: "astro-hello",
    hooks: {
      "astro:config:setup": (options) => {
        options.injectScript(
          "page",
          `import '/src/scripts/
    globalLog.js'`
        );

        logServerMessage("Injected script");
      },
    },
  };
}
```

Ora, aggiungi i tipi di Typescript:

```js
// 📂 src/integrations/astro-hello.ts

import type { AstroIntegration } from "astro";

const logServerMessage = (message: string) => {
  // ...
};

export default function helloIntegration(): AstroIntegration {
  // ...
}
```

Oh sì!

La nostra implementazione sta venendo bene.

Ora, puliamo `astro.config.mjs` importando la nostra integrazione come mostrato di seguito:

```js
// 📂 astro.config.mjs
import { defineConfig } from "astro/config";
import astroHello from "./src/integrations/astro-hello";

export default defineConfig({
  // 👀 invoca la funzione astroHello importata nell'elenco
  integrations: [astroHello()],
});
```

Ecco fatto! Una pulita e scintillante integrazione Astro personalizzata.

## Il ciclo di vita degli hook di Astro

Per definizione, il ciclo di vita si riferisce alla serie di cambiamenti nella vita di un organismo. Ad esempio, una farfalla inizia come un uovo, larva, pupa e poi un adulto completo.

Fino a quando la clonazione umana non sarà disponibile, c'è una buona probabilità che anche tu sia iniziato come un neonato, un bambino, la pubertà e poi l'età adulta. Almeno, lo spero!

Nel software, il termine ciclo di vita rappresenta le diverse fasi di un processo.

Con gli hook di Astro, ci riferiamo esplicitamente alle fasi che Astro attraversa durante la costruzione delle tue pagine dell'applicazione. Questo è il processo dalla risoluzione della configurazione di Astro alla configurazione di un server locale alla creazione delle tue pagine in modo statico o renderizzato lato server in produzione.

L'intero processo è ciò che chiamo il ciclo di vita degli hook di Astro.

Per essere produttivi nello sviluppo di integrazioni personalizzate, dobbiamo sapere dove nel ciclo di vita dobbiamo apportare una modifica o reagire.

Gli hook sono funzioni che vengono chiamate in varie fasi della build e per interagire con il processo di build, sfruttiamo i seguenti dieci hook:

- `astro:config:setup`
- `astro:config:done`
- `astro:server:setup`
- `astro:server:start`
- `astro:server:done`
- `astro:build:start`
- `astro:build:setup`
- `astro:build:generated`
- `astro:build:ssr`
- `astro:build:done`

Dieci sembrano molti da ricordare. Buona cosa che non siano una dozzina di hook (dodici). E non devi memorizzarli. Invece, capisci come funzionano; puoi sempre fare riferimento alla documentazione ufficiale[^4] quando necessario.

### Il quando e il perché degli hook

Una delle prime domande che mi sono posto quando ho iniziato a sperimentare con le integrazioni di astro è stata quando esattamente vengono attivati e c'è un ordine di esecuzione per loro?

Bene, la risposta a queste domande si trova di seguito, ma prima considera il seguente diagramma che rappresenta l'ordine in cui gli hook vengono eseguiti:

<figure>
    <img src="images/ch8/hooks-lifecycle.png" width="70%" alt="Ordine di esecuzione degli hook di Astro " align="center">
    <figcaption><em>Ordine di esecuzione degli hook di Astro .</em></figcaption>
    <br><br><br>
</figure>

A dare il via al processo ci sono due hook:

1.  `astro:config:setup`
2.  `astro:config:done`

Questi hook vengono sempre eseguiti indipendentemente dal processo di build di Astro.

Ecco una panoramica di quando vengono eseguiti e come potremmo sfruttarli nelle nostre integrazioni personalizzate:

<br />

<br />

| Hook                  | Eseguito quando …                                                                                                                               | Perché usare questo …                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `astro:config: setup` | Astro è inizializzato. Questo avviene prima che la configurazione del progetto Astro (o la configurazione di Vite) sia risolta.                 | Considera di essere il primo al pub prima che apra. Puoi causare un trambusto prima che qualcun altro si presenti! Allo stesso modo, questo è il punto in cui puoi intervenire per estendere la configurazione del progetto, ad esempio aggiornando la configurazione di Astro, applicando i plugin di Vite, aggiungendo renderer di componenti e iniettando script prima che Astro sappia cosa lo ha colpito. |
| `astro:config:done`   | La configurazione di Astro è stata risolta. A questo punto, ogni hook `astro:config:setup` è stato invocato per ogni integrazione nel progetto. | Come una perfetta pinta di birra, aspettiamo pazientemente di prendere il bicchiere solo dopo che è stato versato. Allo stesso modo, dopo che la configurazione di Astro si è finalmente messa in ordine e tutte le altre integrazioni hanno fatto il loro lavoro, questo è il punto in cui recuperiamo la configurazione finale per utilizzarla nella nostra integrazione.                                    |

Una volta che `astro:config:done` è stato attivato, ci sono due rami da considerare: modalità di sviluppo e modalità di produzione.

Quando sviluppi le tue app localmente, senza avviare una build di produzione tipicamente tramite `npm run build` o `astro build`, il lato sinistro del grafico rappresenta l'ordine di esecuzione degli hook in modalità sviluppatore, cioè vengono invocati i seguenti hook:

3. `astro:server:setup`
4. `astro:server:start`
5. `astro:server:done`

Questi hook vengono eseguiti quando costruisci la tua app per lo sviluppo locale.

Ecco una panoramica di quando vengono eseguiti e come potremmo sfruttarli nelle nostre integrazioni personalizzate:

<br />

| Hook                  | Eseguito quando …                                                                                                                                                   | Perché usare questo …                                                                                                                                                                                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `astro:server: setup` | Il server Vite è appena stato creato in modalità sviluppo. Questo avviene prima che l'evento `listen()` del server venga attivato, cioè prima di avviare il server. | Questo è il punto in cui potremmo aggiornare le opzioni del server Vite e il middleware. L'oggetto del server di sviluppo Vite viene passato come argomento al nostro hook.                                                                                                                                                                               |
| `astro:server:start`  | Il metodo `listen()` di Vite è appena stato attivato, cioè il server è in esecuzione.                                                                               | Come supereroi esperti di tecnologia, possiamo intervenire qui per salvare la situazione all'ultimo minuto - beh, se ciò comporta l'intercettazione delle richieste di rete. Questo è il punto in cui possiamo intervenire per intercettare le richieste di rete all'indirizzo specificato del server di sviluppo (passato come argomento al nostro hook) |
| `astro:server:done`   | Il server di sviluppo è appena stato chiuso.                                                                                                                        | Come i pulitori che arrivano dopo la festa per spazzare via il disordine, questo è il punto in cui eseguiamo le pulizie. Se desideri pulire eventuali effetti collaterali attivati durante `astro:server:setup` o `astro:server:start`, ecco dove farlo!                                                                                                  |

Quando eseguiamo una build di produzione, due hook verranno sempre attivati. Questi sono

6. `astro:build:start`
7. `astro:build:setup`

Ecco una panoramica di quando vengono eseguiti e come potremmo sfruttarli nelle nostre integrazioni personalizzate:

| Hook                 | Eseguito quando …                                                                                   | Perché usare questo …                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `astro:build: start` | La configurazione di Astro è completamente risolta ma prima che inizi la build di produzione.       | La build di produzione sta per iniziare, ma forse vuoi configurare alcuni oggetti globali o client necessari durante la build? Ecco dove farlo.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `astro:build:setup`  | La build sta per iniziare. A questo punto, la configurazione della build è completamente costruita. | Per rubare la frase perfetta dalla documentazione ufficiale di Astro: questa è la nostra ultima possibilità di modificare la build. È come prepararsi per una serata fuori - abbiamo indossato il nostro miglior abito e sembriamo eleganti, ma dobbiamo solo aggiungere quell'ultimo accessorio per completare il look. Questa è la nostra occasione per farlo - per sovrascrivere alcuni valori predefiniti e assicurarci che tutto sia al top. Devo menzionare che se non sei sicuro se utilizzare questo hook o `astro:build:start`, opta per `astro:build:start`. |

Ora, a seconda che la pagina in fase di costruzione sia generata staticamente o debba essere renderizzata lato server, verrà invocato `astro:build:generated` o `astro:build:ssr`, e infine `astro:build:done`.

Sì, hai indovinato. Ecco l'ultima panoramica di quando vengono eseguiti e come potremmo sfruttarli nelle nostre integrazioni personalizzate:

| Hook                     | Eseguito quando …                                                               | Perché usare questo …                                                                                                                                                                                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `astro:build: generated` | La build di produzione statica ha generato completamente le route e le risorse. | Accedi alle route e alle risorse generate prima che gli artefatti della build vengano puliti. Secondo la documentazione ufficiale, questo è un caso raro e potremmo essere meglio serviti utilizzando `astro:build:done` in molti casi, tranne quando abbiamo davvero bisogno di accedere a questi file prima della pulizia. |
| `astro:build:ssr`        | Una build SSR di produzione è completata.                                       | Per accedere al manifesto SSR. Questo è utile quando si creano build SSR personalizzate.                                                                                                                                                                                                                                     |
| `astro:build:done`       | La build di produzione è completa!                                              | Questo è il punto in cui possiamo accedere alle route e alle risorse generate, ad esempio per copiarle da qualche parte. Per trasformare le risorse generate, considera l'utilizzo di un plugin Vite e la configurazione di `astro:config:setup`.                                                                            |

### Esaminare l'ordine di valutazione degli hook

Anche se abbiamo dedicato del tempo a esplorare quando vengono invocati gli hook di Astro, non c'è miglior insegnante della pratica.

Andiamo avanti e scriviamo una semplice integrazione che sputa un log nella console del server quando viene invocata. Poi, puoi sperimentare costruendo diverse pagine per la produzione e ispezionando i log.

Il nostro obiettivo finale è avere una integrazione personalizzata che assomigli a qualcosa del genere:

```js
{
  name: "some-identifier",
  hooks: {
   "hook-name": () => {
     // log hook name so we know it's been invoked
   }
  }
}
```

Ha senso?

Andiamo avanti e costruiamo questo.

Se stai costruendo insieme, estendi l'applicazione ciao mondo o crea una nuova applicazione Astro con la seguente integrazione personalizzata:

```js
// 📂 src/integrations/lifecycle-logs.ts

import kleur from "kleur";
import type { AstroIntegration } from "astro";

//Crea un nuovo oggetto dateTimeFormat
const dateTimeFormat = new Intl.DateTimeFormat([], {
  hour: "2-digit",
  minute: "2-digit",
  second: "2-digit",
});

export const lifecycleLogs = () => {
  const hooks = [
    `astro:config:setup`,
    `astro:config:done`,
    `astro:server:setup`,
    `astro:server:start`,
    `astro:server:done`,
    `astro:build:start`,
    `astro:build:setup`,
    `astro:build:generated`,
    `astro:build:ssr`,
    `astro:build:done`,
  ] as const;

  // struttura di base dell'integrazione. "hooks" verrà aggiornato
  let integration: AstroIntegration = {
    name: "astro-lifecycle-logs",
    hooks: {},
  };

  // ciclo sull'elenco degli hook e aggiungi il nome e il log
  for (const hook of hooks) {
    integration.hooks[hook] = () => {
      // 👀 Ottieni una nuova stringa di data
      const date = dateTimeFormat.format(new Date());

      // log con colori e formattazione del testo di kleur
      console.log(`${kleur.gray(date)} ${kleur
        .bold()
        .yellow("[lifecycle-log]")} ${kleur.green(hook)}
        `);
    };
  }

  return integration;
};

export default lifecycleLogs;
```

Importa `lifecycleLogs` e aggiungilo all'elenco delle integrazioni del tuo progetto, quindi (ri)avvia la tua applicazione per vedere i log nella console come mostrato di seguito:

<figure>
    <img src="images/ch8/CleanShot%202023-04-08%20at%2017.13.02.png" width="70%" alt="Gli hook del ciclo di vita dello sviluppo" align="center">
    <figcaption><em>Gli hook del ciclo di vita dello sviluppo.</em></figcaption>
    <br><br><br>
</figure>

Come esercizio, ti suggerisco di aggiungere una nuova pagina SSR e di eseguire una build di produzione per vedere l'ordine di esecuzione degli hook registrato.

Ecco un esempio con due pagine:

- una pagina statica `index.astro`
- una pagina renderizzata lato server `ssr.astro`

<figure>
    <img src="images/ch8/CleanShot%202023-04-08%20at%2018.16.15.png" width="70%" alt="L'intero ciclo di vita degli hook registrato" align="center">
    <figcaption><em>L'intero ciclo di vita degli hook registrato.</em></figcaption>
    <br><br><br>
</figure>

## Costruire una integrazione di prerender predefinita

<br /> 
<br />

[![](/images/ch7/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)

<br /> 
<br />

[![](/images/ch7/view-project.png)](https://github.com/understanding-astro/astro-integration-prerender-by-default)
<br />
<br />

Quando abilitiamo SSR nel nostro progetto, possiamo anche optare per il prerendering, cioè per il rendering statico di alcuni file al momento della build.

Il modo per farlo è aggiungere un `export const prerender = true` alle pagine statiche desiderate.

C'era un tempo in cui Astro non supportava il rendering ibrido, quindi questa è una caratteristica eccellente.

Tuttavia, in pratica, potremmo avere più pagine statiche e solo poche renderizzate lato server; aggiungere `export const prerender = true` a tutte le pagine statiche diventa fastidiosamente noioso.

L'altro giorno ho iniziato a costruire un'applicazione Astro prevalentemente renderizzata staticamente, e poi mi sono reso conto che avevo bisogno di una route renderizzata lato server. A questo punto, ho cambiato il mio file `astro.config.mjs` per includere `output: server`. Di conseguenza, ho dovuto andare su tutte le pagine statiche esistenti per aggiungere `export const prerender = true`. Questo non è stato piacevole.

### Obiettivo del progetto

L'obiettivo della nostra integrazione personalizzata è invertire il comportamento predefinito del rendering ibrido di Astro.

Per impostazione predefinita, con un `output: server` nella nostra configurazione, tutte le pagine sono considerate renderizzate lato server e dobbiamo esplicitamente aggiungere `export const prerender = true` alle nostre pagine statiche.

Vogliamo ottenere un comportamento diverso per i casi in cui abbiamo più pagine statiche, cioè

- Per impostazione predefinita, con `output: server` nella nostra configurazione, rendere tutte le pagine staticamente al momento della build, cioè prerender per impostazione predefinita.
- Aggiungi `export const prerender = false` per rendere esplicitamente una pagina lato server.

Vedi cosa abbiamo fatto lì?

Ora, per favore, pensaci. Come possiamo ottenere questo?

> Al momento della scrittura, c'è una roadmap pubblica per Astro per [supportare il prerendering predefinito](https://github.com/withastro/roadmap/issues/539) internamente. Fino ad allora, pieghiamo Astro alla nostra volontà.

### API di integrazione

Progetteremo la nostra integrazione come una funzione di fabbrica chiamata `prerenderByDefault`.

I nostri utenti andranno avanti e invocheranno questa funzione all'interno del loro elenco di `integrations`, come mostrato di seguito:

```js
export default defineConfig({
  integrations: [prerenderByDefault()],
});
```

Per impostazione predefinita, registreremo messaggi nella console del server ma esporremo un parametro `silent` per evitare i log della console del server.

Le integrazioni Astro di solito supportano le configurazioni passando argomenti alla funzione di fabbrica. Di seguito è riportata la nostra API proposta:

```js
export default defineConfig({
  integrations: [
    prerenderByDefault({
      silent: true, // o false (booleano)
    }),
  ],
});
```

Infine, aggiungeremo una semplice convalida all'interno della nostra integrazione. Se l'utente non ha un `output: server` o un'opzione `adapter` nella loro configurazione, salteremo il prerendering per impostazione predefinita. Questo perché vogliamo che la nostra integrazione abbia effetto solo durante il rendering ibrido, che viene attivato solo con `output: server` nella configurazione del progetto dell'utente.

### Panoramica della soluzione tecnica

Al suo core, la nostra integrazione sfrutterà due hook del ciclo di vita: `astro:config:setup` e `astro:config:done` come mostrato di seguito:

```js
export default function prerenderByDefault() {
  return {
    name: "astro-prerender-by-default",
    hooks: {
      "astro:config:setup"() {},
      "astro:config:done"(options) {},
    },
  };
}
```

In `astro:config:done`, recupereremo la configurazione risolta del progetto e eseguiremo la nostra convalida.

```js
"astro:config:done"(options) {

   // 1. Ottieni la configurazione risolta dalle opzioni.config
   // 2. Valida che l'oggetto config abbia i valori corretti
    //   output e adapter

}
```

In `astro:config:setup`, interverremo e estenderemo la configurazione del progetto dell'utente applicando un plugin Vite personalizzato.

```js
"astro:config:setup"(options) {
    // Applica un plugin Vite personalizzato qui
}
```

Quando Astro costruisce il nostro progetto, lo fa utilizzando Vite. Le integrazioni sono per Astro ciò che i plugin sono per Vite. Per estendere Vite, utilizziamo i plugin.

Possiamo sfruttare il ciclo di vita della build di Vite per accedere al codice Astro dell'utente (in particolare alle loro `pages`) durante il processo di build.

Ora, arriva la parte divertente.

Per prima cosa, analizzeremo il codice Astro in alberi di sintassi astratta (AST).

Essenzialmente, un AST serve come mezzo per rappresentare la struttura del codice in un linguaggio di programmazione. Proprio come una frase può essere suddivisa in sostantivi, verbi e aggettivi, un AST scompone il codice nei suoi componenti essenziali - variabili, funzioni e operazioni - e riflette le loro relazioni in una struttura ad albero.

Un componente Astro valido può assumere diverse forme; tuttavia, il `frontmatter` deve sempre essere il primo nodo figlio del nodo radice.

Ad esempio, il seguente è corretto:

```js
// frontmatter

// il markup va qui
<h1> Hello world </h1>
```

Il seguente è non valido:

```js
<h1> Hello world </h1>

// frontmatter
```

Con questa euristica, possiamo prendere il primo nodo figlio nella radice del nostro AST analizzato e prendere alcune decisioni:

- Se il file ha già un `prerender` export, non fare nulla, cioè lasciare il file così com'è.
- Altrimenti, aggiornare il codice per includere `export const prerender = true`, cioè aggiorneremo il codice all'interno della nostra integrazione. È importante notare che questo trasforma solo il codice della pagina da costruire. Non aggiorna il file locale.
- Infine, se una pagina non ha frontmatter, ne creeremo uno e includeremo il frammento di codice `export const prerender = true`.

### Inizializzare i progetti tramite flag CLI

Il comando `create astro` è robusto. Tuttavia, a volte non hai la pazienza di selezionare ogni opzione tramite prompt.

In questi casi, utilizza i flag CLI come mostrato di seguito.

Inizializza un nuovo progetto con il seguente comando:

```bash
npm create astro@latest -- --template=minimal
--typescript=strictest --git --install
astro-integration-prerender-by-default
```

Questo configurerà un nuovo progetto Astro nella directory `prerenderbyDefault` con i flag CLI passati invece che tramite prompt, cioè `--template=minimal` utilizzerà il modello minimale, `--template=strictest` utilizzerà la configurazione typescript `strictest`, `--git` inizializzerà un repository git e `--install` installerà le dipendenze.

Ecco una tabella rapida dei flag CLI disponibili:

<br />

| Nome                         | Descrizione                                                                                                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--template <name>`          | Specifica il modello. Dove `name` potrebbe essere una delle directory in [https://github.com/withastro/astro/tree/main/examples/](https://github.com/withastro/astro/tree/main/examples/). |
| `--install` / `--no-install` | Installa le dipendenze (o no).                                                                                                                                                             |
| `--git` / `--no-git`         | Inizializza il repository git (o no).                                                                                                                                                      |
| `--yes` (`-y`)               | Salta tutti i prompt e accetta i valori predefiniti.                                                                                                                                       |
| `--no` (`-n`)                | Salta tutti i prompt e rifiuta i valori predefiniti.                                                                                                                                       |
| `--dry-run`                  | Passa attraverso i passaggi di creazione del progetto senza alcuna esecuzione effettiva. Utile per una "prova generale"                                                                    |
| `--skip-houston`             | Salta l'animazione di Houston. Se hai fretta, questo ti fa risparmiare tempo e avvia direttamente il prompt.                                                                               |
| `--typescript <option>`      | Dove `option` è `strict` , `strictest` o`relaxed`                                                                                                                                          |

Ora, cambia la directory ed esegui la nuova applicazione Astro:

```bash
cd ./astro-integration-prerender-by-default && npm run start
```

Per impostazione predefinita, questo dovrebbe avviare l'applicazione su una porta disponibile, ad esempio `localhost:3000`.

### Configurare l'integrazione

Crea un nuovo file `index` in `integrations/prerenderByDefault` e crea la funzione di fabbrica dell'integrazione come mostrato di seguito:

```bash
export default function prerenderByDefault() {
  return {
    name: "astro-prerender-by-default",
    hooks: {
      "astro:config:setup"() {},
      "astro:config:done"() {},
    },
  };
}

```

Aggiungiamo il supporto per la configurazione dell'integrazione accettando un oggetto di configurazione.

Vai avanti e crea un file `types.ts` in `integrations/prerenderByDefault` come mostrato di seguito:

```js
export type Config =
  | {
      silent?: boolean,
    }
  | undefined;
```

Ora, aggiungiamo un parametro `config` alla funzione di fabbrica `prerenderByDefault` e tipizziamo il suo valore di ritorno come mostrato di seguito:

```js
import type { AstroIntegration } from "astro";
import type { Config } from "./types";

export default function prerenderByDefault(config: Config): AstroIntegration {
  // ...
}
```

Ora vai avanti e aggiungi l'integrazione nel file di configurazione del progetto:

```js
import { defineConfig } from "astro/config";
import prerenderByDefault from "./integrations/prerenderByDefault";

export default defineConfig({
  integrations: [prerenderByDefault()],
});
```

### Validare una configurazione Astro risolta

Andiamo avanti per gestire la nostra convalida dell'integrazione. Per prima cosa, creeremo un metodo `isValidAstroConfig` per ricevere una configurazione Astro e un risultato di convalida.

Ecco l'implementazione di seguito:

```js
// 📂 prerenderByDefault/isValidAstroConfig.ts

import type { AstroConfig } from "astro";

/**
 * @param config: la configurazione del progetto astro completamente risolta
 * @returns risultato della convalida
 */
export const isValidAstroConfig = (config: AstroConfig) => {
  if (config.output !== "server") {
    return { type: "invalid_output_config", value: false } as const;
  }

  if (!config.adapter) {
    return { type: "invalid_adapter_config", value: false } as const;
  }

  /**
   * la configurazione è valida
   */
  return { type: "success", value: true } as const;
};
```

Ho deciso di restituire un oggetto invece di semplici valori booleani per sfruttare il [controllo di esaustività](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking) di typescript.

Ora, sfruttiamo `isValidAstroConfig` nell'hook `astro:config:done` facendo quanto segue:

- Recupera la configurazione finale del progetto Astro
- Valida la configurazione
- Registra i messaggi nella console del server in base al risultato della convalida

Ecco come:

```js
export default function prerenderByDefault(config: Config): AstroIntegration {
  return {
    name: "astro-prerender-by-default",
    hooks: {
      "astro:config:setup"() {},
      // 👀 guarda di seguito
      "astro:config:done"(options) {
        // ottieni la proprietà di configurazione dell'integrazione 'silent', predefinita a false.
        const silent = config?.silent ?? false;

        // valida la configurazione risolta del progetto
        const validationResult = isValidAstroConfig(options.config);

        /**
         * Sfrutta il controllo di esaustività di Typescript per gestire tutti
         * i tipi di convalida e registrare i messaggi dove appropriato
         */
        switch (validationResult.type) {
          case "invalid_adapter_config":
            log({
              silent,
              message: `Adapter non impostato per il rendering ibrido. Saltando`,
            });
            return;

          case "invalid_output_config":
            log({
              silent,
              message: `Config output non impostato su "server". Saltando`,
            });
            return;

          case "success":
            return;

          default:
            const _exhaustiveCheck: never = validationResult;
            return _exhaustiveCheck;
        }
      },
    },
  };
}
```

Stiamo chiamando una funzione `log` per scrivere messaggi nella console del server in base al risultato della convalida, ma questa funzione non esiste.

Abbiamo scritto funzioni di log simili, quindi ecco il codice per questa:

```js
// 📂 prerenderByDefault/log.ts

import kleur from "kleur";

type LogOptions = {
  silent: boolean,
  message: string,
};

const dateTimeFormat = new Intl.DateTimeFormat([], {
  hour: "2-digit",
  minute: "2-digit",
  second: "2-digit",
});

export const log = (options: LogOptions) => {
  // non registrare se viene passato l'argomento "silent"
  if (options.silent) {
    return;
  }

  // ottieni nuova data
  const date = dateTimeFormat.format(new Date());

  // log nella console con colori e formattazione del testo
  console.log(`${kleur.gray(date)} ${kleur
    .bold()
    .magenta("[astro-prerender-by-default]")} ${options.message}
  `);
};
```

Ora assicurati di importare la funzione `log` in `prerenderByDefault/index.ts`:

```js
import { log } from "./log";
...
```

Ora, se andiamo avanti e costruiamo il progetto con `npm run build`, dovremmo avere il nostro log di convalida dell'integrazione visualizzato come mostrato di seguito:

<figure>
    <img src="images/ch8/CleanShot%202023-04-12%20at%2007.01.41.png" width="70%" alt="Log di convalida del server" align="center">
    <figcaption><em>Log di convalida del server.</em></figcaption>
    <br><br><br>
</figure>

Questo è previsto perché il progetto non ha una configurazione `server` output configurata. In questo caso, il rendering ibrido non può essere utilizzato.

### Applicare i plugin Vite nelle integrazioni personalizzate

Astro utilizza Vite sotto il cofano; pertanto, è possibile passare configurazioni aggiuntive[^5] a Vite nel file `astro.config.mjs`, ad esempio,

```js
{
  vite: {
    //Questo aggiunge un plugin personalizzato direttamente alla configurazione di Astro
    plugins: [myPlugin()];
  }
}
```

Di conseguenza, possiamo sfruttare questo nelle nostre integrazioni.

Ricorda dalla sezione degli hook del ciclo di vita che `astro:config:setup` è il punto in cui possiamo intervenire per estendere la configurazione del progetto. Facciamolo ora:

```js
import { injectVitePlugin } from "./injectVitePlugin";
// ...

  return {
    name: "astro-prerender-by-default",
    hooks: {
      // 👀 guarda qui
      "astro:config:setup"(options) {
        options.updateConfig({
          vite: {
            plugins: [injectVitePlugin()],
          },
        });
      },
}
// ...
```

Nell'array dei plugin, stiamo invocando `injectVitePlugin()`, che dovrebbe restituire un plugin Vite valido.

Oh, ma cos'è un plugin Vite valido, potresti chiedere?

Simile alle integrazioni Astro, un plugin Vite è rappresentato da un oggetto con una proprietà name e hook specifici, che sono metodi sull'oggetto, ad esempio,

```js
{
  name: "vite-plugin-${name},
  configResolved() {
   // Chiamato dopo che la configurazione di Vite è stata risolta
  }
}
```

Andiamo avanti e scriviamo una versione di base di `injectVitePlugin`:

```js
import type { Plugin } from "vite";

export const injectVitePlugin = (): Plugin => {
  //Il nostro plugin di prerender da completare
  const prerenderByDefaultPlugin = { name: "" };

  return {
    // il nome segue il pattern vite-plugin-${framework}-${feature}
    name: "vite-plugin-astro-inject-default-prerender",
    configResolved: (options) => {
      //Prendi i plugin Vite nella configurazione risolta
	 // e aggiungi il nostro plugin come primo nell'elenco
      (options.plugins as Plugin[]).unshift(prerenderByDefaultPlugin);
    },
  };
};
```

Dobbiamo completare questa struttura di base, ma prima considera che nel ciclo di vita degli hook di astro, `astro:config:setup` viene eseguito prima di `astro:config:done`.

Stiamo aggiornando i plugin Vite in `astro:config:setup`. Tuttavia, stiamo convalidando la configurazione del progetto in `astro:config:done`.

Probabilmente ci imbatteremo in una condizione di gara qui, cioè aggiornando l'elenco dei plugin Vite in `astro:config:setup` prima che `astro:config:done` abbia completamente convalidato la configurazione del progetto.

Come possiamo risolvere questo?

Sfruttiamo una promessa.

Inizializzeremo una promessa che verrà risolta solo dopo che la convalida sarà completata, e attenderemo la risoluzione della promessa in `injectVitePlugin`. Fortunatamente, `astro:config:setup` può accettare funzioni asincrone. In particolare nei metodi del plugin vite.

Esaminiamo le modifiche necessarie per ottenere questo.

Per prima cosa, introduciamo un tipo `ValidationResult` nel nostro file `types.ts`:

```js
// 📂 prerenderByDefault/types.ts

import type { isValidAstroConfig } from "./isValidAstroConfig";

export type ValidationResult = ReturnType<typeof isValidAstroConfig>;

// ...
```

Ora, creiamo una nuova promessa nel file principale `index`:

```js
// ...
import type { Config, ValidationResult } from "./types";

let resolveValidationResult: (value: ValidationResult) => void;

let validationResultPromise =
  new Promise() <
  ValidationResult >
  ((resolve) => {
    resolveValidationResult = resolve;
  });

// ...
```

Subito dopo che la convalida è completata in `astro:config:done`, andiamo avanti e risolviamo la promessa con il risultato della convalida:

```js
// ...
"astro:config:done"(options) {
   const silent = config?.silent ?? false;
   const validationResult = isValidAstroConfig(options.config);

   // risolvi la promessa di convalida
   resolveValidationResult(validationResult);

   // ...
}
```

Quindi passa sia la configurazione dell'integrazione che la promessa del risultato della convalida a `injectVitePlugin`:

```js
// ...
plugins: [injectVitePlugin(config, validationResultPromise)],
```

Dobbiamo ora aggiornare `injectVitePlugin` per attendere la promessa del risultato della convalida come mostrato di seguito:

```js
import type { Plugin } from "vite";
import type { Config, ValidationResult } from "./types";

export const injectVitePlugin = async (
  config: Config,
  validationResultPromise: Promise<ValidationResult>
): Promise<Plugin | null> => {

  // attendi la promessa del risultato della convalida prima di continuare
  const validationResult = await validationResultPromise;

  // esci se il valore del risultato della convalida è false
  if (!validationResult.value) {
    return null;
  }

  // TBD ..
  const prerenderByDefaultPlugin = { name: "" };

  return {
    name: "vite-plugin-astro-inject-default-prerender",
    configResolved: (options) => {
      (options.plugins as Plugin[]).unshift(prerenderByDefaultPlugin);
    },
  };
};
```

Phew! Abbiamo eliminato la fastidiosa condizione di gara. Quindi la nostra soluzione sta prendendo forma, eh?

### Scrivere plugin Vite per Astro

Ora sappiamo come appare un plugin Vite. Tuttavia, la funzionalità core della nostra integrazione non è ancora stata scritta. Questo è attualmente rappresentato dalla variabile `prerenderByDefaultPlugin`, cioè,

```js
// TBD...
const prerenderByDefaultPlugin = { name: "" };
```

Cambiamolo per essere restituito da una funzione `getVitePlugin` separata:

```js
// ...
import { getVitePlugin } from "./getVitePlugin";

export const injectVitePlugin = async (
  config: Config,
  validationResultPromise: Promise<ValidationResult>
): Promise<Plugin | null> => {
  // ...

  const prerenderByDefaultPlugin = getVitePlugin(config);

  // ...
};
```

Dove `getVitePlugin` è il seguente:

```js
import type { Config } from "./types";

export const getVitePlugin = (config: Config) => ({
  name: "vite-plugin-astro-prerender-by-default",
});
```

### Analizzare e trasformare gli AST

Vogliamo trasformare il codice Astro di un utente e apportare aggiornamenti prima che venga eventualmente costruito.

Fortunatamente, Vite ha un hook `transform` [^6] che possiamo sfruttare proprio per questo. Giochiamo un po' con questo nella nostra funzione `getVitePlugin`:

```js
import type { Plugin } from "vite";
import type { Config } from "./types";
import { log } from "./log";

export const getVitePlugin = (config: Config): Plugin => {
  const silent = config?.silent ?? false;

  return {
    name: "vite-plugin-astro-prerender-by-default",
    async transform(code, id) {
      // 👀 registra il valore dell'id
      log({
        silent,
        message: id,
      });
    },
  };
};
```

L'hook `transform` è ideale per trasformare i singoli moduli nel processo di build e riceviamo il `code` nel file come `string` e un `id` che rappresenta il `string` percorso al nome del file.

Per testare come funziona, aggiorna la configurazione del progetto Astro per includere un `server` output.

```js
export default defineConfig({
  output: "server",
  integrations: [prerenderByDefault()],
});
```

Quindi aggiungi un adapter per gestire il rendering lato server con:

```bash
npx astro add netlify
```

Ora possiamo esplorare il log da `getVitePlugin` eseguendo `npm run build` dal terminale.

Nota quanti più file vengono trasformati rispetto alle sole pagine `.astro` dell'utente.

<figure>
    <img src="images/ch8/CleanShot%202023-04-12%20at%2009.18.14.png" width="70%" alt="Esplorare l'elenco dei file trasformati" align="center">
    <figcaption><em>Esplorare l'elenco dei file trasformati.</em></figcaption>
    <br><br><br>
</figure>

La maggior parte dei file qui sono relativi agli interni di Astro. Pertanto, dobbiamo preoccuparci solo delle pagine `.astro` dell'utente. Vogliamo trasformare quei file lasciando tutto il resto così com'è.

Aggiungiamo una semplice condizionale:

```js
// ...
return {
  name: "vite-plugin-astro-prerender-by-default",
  async transform(code, id) {
    // 👀 filtra altri tipi di file
    if (!id.endsWith(".astro")) {
      return;
    }

    // registra il valore dell'id
    log({
      silent,
      message: id,
    });
  },
};
```

Ora, riesegui la build e dovremmo avere solo i file delle pagine `.astro` dell'utente.

<figure>
    <img src="images/ch8/CleanShot%202023-04-12%20at%2009.22.30.png" width="70%" alt="Registrare i file delle pagine del progetto" align="center">
    <figcaption><em>Registrare i file delle pagine del progetto.</em></figcaption>
    <br><br><br>
</figure>

Questo è eccellente.

Subito dopo la condizionale, possiamo procedere con l'analisi del codice. Per fare questo, sfrutteremo l'utilità `parse` esportata dal compilatore di Astro come mostrato di seguito:

```js
    // ...
    async transform(code, id) {
      if (!id.endsWith(".astro")) {
        return;
      }

	  // 👀
      const { ast } = await parse(code);

      // 👀 log per il debug
      log({
        silent,
        message: "Parsed AST",
      });

      console.log(ast);
    }
```

Questo progetto ha solo una pagina in `src/index.astro`. Quindi, essenzialmente, solo quella pagina verrà trasformata.

Ecco il contenuto della pagina:

```js
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    <title>Astro</title>
  </head>
  <body>
    <h1>Astro</h1>
  </body>
</html>
```

Ecco l'AST corrispondente registrato nella console:

```js
{
  type: 'root',
  children: [
    { type: 'frontmatter', value: '\n', position: [Object] },
    {
      type: 'element',
      name: 'html',
      attributes: [Array],
      children: [Array]
    },
    { type: 'text', value: '\n', position: [Object] }
  ]
}
```

Ogni AST analizzato avrà un elemento `root`. Un file vuoto avrà la forma:

```js
{
  type: "root";
}
```

Sapendo questo, possiamo costruire la nostra logica di analisi. Tuttavia, abbiamo bisogno di un modo per attraversare l'intero AST. Potremmo scrivere una funzione sofisticata per ciclare su ogni elemento nell'albero. Tuttavia, possiamo sfruttare l'utilità `walk` dal compilatore di Astro, che attraverserà ogni nodo nell'albero e potremmo eseguire qualsiasi azione su un nodo specificato tramite un callback.

Proviamo questo aggiungendo quanto segue:

```js
const { ast } = await parse(code);

// 👀
walk(ast, (node) => {
  console.log("=========== \n", node);
});
```

Ispeziona i log e dovremmo avere i diversi nodi registrati nella console, ad esempio:

```js
===========
 {
  type: 'root',
  children: [
    { type: 'frontmatter', value: '\n', position: [Object] },
    {
      type: 'element',
      name: 'html',
      attributes: [Array],
      children: [Array]
    },
    { type: 'text', value: '\n', position: [Object] }
  ]
}
===========
 {
  type: 'frontmatter',
  value: '\n',
  position: {
    start: { line: 1, column: 1, offset: 0 },
    end: { line: 2, column: 4, offset: 7 }
  }
}
===========
// ... vedi log
```

È tempo di gioco. Andiamo avanti e scriviamo il codice completo, che coinvolge

- Attraversare l'AST
- Verificare se il file ha un frontmatter
- Verificare se il file ha già un `prerender` export nel suo frontmatter. Per questo, utilizzeremo [es-module-lexer](https://github.com/guybedford/es-module-lexer#readme), che restituisce l'elenco degli export degli specificatori di importazione
- Aggiungere `export const prerender = true` al codice dove necessario
- Dopo aver trasformato l'AST, cioè aggiungendo `export const prerender = true` dove necessario, restituiremo l'AST al codice tramite l'utilità `serialize` dal compilatore di Astro.

Ecco qui:

```js
import type { Plugin } from "vite";
import type { Config } from "./types";
import { parse } from "@astrojs/compiler";
import { walk, is, serialize } from "@astrojs/compiler/utils";
import { parse as parseESModuleLexer } from "es-module-lexer";

import { log } from "./log";

export const getVitePlugin = (config: Config): Plugin => {
  const silent = config?.silent ?? false;

  return {
    name: "vite-plugin-astro-prerender-by-default",
    async transform(code, id) {
      if (!id.endsWith(".astro")) {
        return;
      }

      const { ast } = await parse(code);

      walk(ast, (node) => {
        if (is.root(node)) {
          const firstChildNode = node.children?.[0];

          //Verifica che esista un frontmatter come primo nodo figlio
          if (firstChildNode?.type === "frontmatter") {
            //Utilizzando es-module-lexer, ottieni l'elenco degli export
            const [, exports] = parseESModuleLexer(firstChildNode.value);

            //Verifica se qualche export è denominato "prerender". "n" sta per "name".
            if (exports.some((e) => e.n === "prerender")) {
              log({
                silent,
                message: "'prerender' export trovato. Saltando",
              });

              // esci - lascia che qualsiasi valore di prerender esportato abbia effetto
              return;
            }

            // aggiungi export di prerender per la build statica, cioè "export const prerender = true."
            // nota che concatenamo questo a qualsiasi valore stringa corrente del nodo
            firstChildNode.value = `\nexport const prerender = true; \n ${firstChildNode.value}`;

            log({
              silent,
              message: "Aggiunto export 'prerender' al frontmatter",
            });
          } else {
            // Nessun frontmatter in questo componente astro. Aggiungi nodo frontmatter e export predefinito
            log({
              silent,
              message: "Nessun frontmatter, procedendo ad aggiungerne uno",
            });

            // "unshift" per aggiungerlo all'inizio dell'elenco, cioè il primo figlio
            node.children.unshift({
              type: "frontmatter",
              value: "\nexport const prerender = true\n",
            });
          }
        }
      });

      //serializza l'AST e restituisci il risultato
      const result = serialize(ast);

      // aggiunto per il debug del lettore
      console.log(result);
      return result;
    },
  };
};
```

Il blocco di codice sopra è annotato. Per favore, dai un'occhiata da vicino. Se qualcosa non è chiaro, aggiungi alcuni `console.log`. Insieme all'annotazione, sono sicuro che capirai ancora meglio le spiegazioni!

### Test manuale

Abbiamo completato la nostra soluzione. Ora, testiamola. Per prima cosa, costruisci il progetto con `npm run build`, e anche se abbiamo un `server` output nella configurazione di Astro, ora abbiamo la pagina `index.astro` costruita staticamente per impostazione predefinita!

<figure>
    <img src="images/ch8/CleanShot%202023-04-12%20at%2016.10.58@2x.png" width="70%" alt="Prerendering della route statica index.astro" align="center">
    <figcaption><em>Prerendering della route statica index.astro.</em></figcaption>
    <br><br><br>
</figure>

Per rendere una pagina lato server, dobbiamo aggiungere manualmente `export const prerender = false`.

Crea una nuova pagina con contenuto identico a `index.astro` e aggiungi l'export `prerender`.

```js
export const prerender = false;

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    <title>SSR</title>
  </head>
  <body>
    <h1>SSR</h1>
  </body>
</html>;
```

Ora riesegui la build e nota come solo la pagina `index.astro` viene prerenderizzata.

<figure>
    <img src="images/ch8/CleanShot%202023-04-12%20at%2016.17.15@2x.png" width="70%" alt="Saltare il prerender quando viene trovato l'export" align="center">
    <figcaption><em>Saltare il prerender quando viene trovato l'export.</em></figcaption>
    <br><br><br>
</figure>

## Costruire renderers e integrazioni di librerie

Come detto in precedenza nel capitolo, il focus qui è sulle integrazioni di funzionalità. Per costruire renderers e integrazioni di librerie, ti consiglio vivamente di dare un'occhiata al codice sorgente delle integrazioni popolari come:

- Le integrazioni di renderer [React](https://github.com/withastro/astro/tree/main/packages/integrations/react), [Preact](https://github.com/withastro/astro/tree/main/packages/integrations/preact) o [Vue](https://github.com/withastro/astro/tree/main/packages/integrations/vue).
- Le integrazioni di librerie [tailwind](https://github.com/withastro/astro/tree/main/packages/integrations/tailwind) o [partytown](https://github.com/withastro/astro/tree/main/packages/integrations/partytown).

La maggior parte di queste integrazioni sono appena 100 righe di codice nel core. Scava in esse!

## Conclusione

Costruire integrazioni personalizzate non è una pratica che dovremmo lasciare ai "più intelligenti" tra di noi. Accidenti! Scrivere compilatori non è un prerequisito! Basandoci sulle spiegazioni e sugli esempi discussi qui, abbiamo visto come i comuni mortali come noi possono raggiungere gli interni di Astro e piegarlo alla nostra volontà. Ora, metti in pratica questa conoscenza.

[^1]: Cos'è una sitemap? [https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
[^2]: L'opzione injectSctipt: [https://docs.astro.build/en/reference/integrations-reference/#injectscript-option](https://docs.astro.build/en/reference/integrations-reference/#injectscript-option)
[^3]: Colori nella console Javascript (SO) [https://stackoverflow.com/questions/7505623/colors-in-javascript-console](https://stackoverflow.com/questions/7505623/colors-in-javascript-console)
[^4]: API di integrazione Astro: [https://docs.astro.build/en/reference/integrations-reference/](https://docs.astro.build/en/reference/integrations-reference/)
[^5]: Le opzioni di configurazione di Vite [https://vitejs.dev/config/](https://vitejs.dev/config/)
[^6]:
    Trasformare tipi di file personalizzati in Vite : [https://vitejs.dev/guide/api-plugin.html#transforming-custom-file-types](https://vitejs.dev/guide/api-plugin.html#transforming-custom-file-types "Trasformare tipi di file personalizzati in Vite")

    L'hook transform: [https://rollupjs.org/plugin-development/#transform](https://rollupjs.org/plugin-development/#transform "L'hook transform")
