# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Capitolo 3: Costruisci la tua Component Island

> “Quello che non posso creare, non lo capisco” — Richard Feynman

La narrativa veloce di Astro si basa sulle component islands, che permettono di utilizzare componenti di altri framework come React, Vue o Svelte nelle nostre applicazioni Astro. Questo capitolo ci guiderà nella creazione della nostra component island da zero.

<br /> 
<br />

[![](/images/ch3/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)

<br /> 
<br />

[![](/images/ch3/view-project.png)](https://github.com/understanding-astro/build-your-own-component-island)

<br /> 
<br />

## Cosa imparerai

- Una panoramica delle diverse tecniche di rendering delle applicazioni web.
- Costruire la tua implementazione di component islands da zero.
- Comprendere l'architettura delle islands.

---

## Una breve storia di come siamo arrivati qui

Per garantire che la prossima implementazione tecnica sia costruita su una solida comprensione, diamo uno sguardo al passato ed esploriamo le diverse tecniche di rendering delle applicazioni che possiamo utilizzare in un'applicazione frontend.

È essenziale notare che questa non è una guida esaustiva al rendering delle applicazioni frontend. Tuttavia, impareremo abbastanza per comprendere e apprezzare l'architettura delle component islands.

### Dove tutto inizia

In termini semplici, ci sono due attori principali nel servire un'applicazione a un utente:

1. Il client utente, ad esempio, un browser web
2. Il server dell'applicazione

Per visualizzare un sito web, un utente richiede una risorsa da un server dell'applicazione.

<figure>
    <img src="images/ch3/a.png" width="70%" alt="Il browser web richiede article.html da un server dell'applicazione." align="center">
    <figcaption><em>Il browser web richiede article.html da un server dell'applicazione.</em></figcaption>
    <br><br><br>
</figure>

Con questi due attori in gioco, una decisione architettonica significativa che prenderai quando costruisci qualsiasi applicazione frontend decente è se renderizzare un'applicazione sul client o sul server[^1].

Esploriamo brevemente entrambe le opzioni.

---

### Rendering lato client (CSR)

<figure>
    <img src="images/ch3/1.png" width="80%" alt="Scegliere il rendering lato client." align="center">
    <figcaption><em>Scegliere il rendering lato client.</em></figcaption>
    <br><br><br>
</figure>

Per definizione, un'applicazione renderizzata lato client renderizza le pagine direttamente nel browser utilizzando Javascript. Tutta la logica, il recupero dei dati, il templating e il routing sono gestiti sul client (il browser dell'utente).

<figure>
    <img src="images/ch3/a-1.png" width="70%" alt="Una panoramica di un'applicazione renderizzata lato client." align="center">
    <figcaption><em>Una panoramica di un'applicazione renderizzata lato client.</em></figcaption>
    <br><br><br>
</figure>

Gli ultimi anni hanno visto l'ascesa del rendering lato client, in particolare tra le applicazioni a pagina singola. Probabilmente hai visto questo in azione se hai lavorato con librerie come React o Vue.

Per una panoramica pratica, considera la pagina web di un articolo di blog con un conteggio dei like e una sezione dei commenti sotto la visualizzazione iniziale.

<figure>
    <img src="images/ch3/a-2.png" width="70%" alt="Un articolo di blog con una barra laterale dinamica e una sezione dei commenti sotto l'articolo." align="center">
    <figcaption><em>Un articolo di blog con una barra laterale dinamica e una sezione dei commenti sotto l'articolo.</em></figcaption>
    <br><br><br>
</figure>

Se questa applicazione fosse interamente renderizzata lato client, il flusso di rendering semplificato sarebbe il seguente:

1. L'utente visita il tuo sito web.
2. Il tuo server statico restituisce una pagina `HTML` quasi vuota al browser.
3. Il browser recupera il file di script collegato nella pagina `HTML`.
4. Il Javascript viene caricato e analizzato.
5. I dati per l'articolo, il numero di commenti e i commenti vengono recuperati.
6. Una pagina completamente interattiva viene mostrata all'utente.

<figure>
    <img src="images/ch3/a-3.png" width="70%" alt="Visualizzare il processo di rendering dal punto di vista dell'utente." align="center">
    <figcaption><em>Visualizzare il processo di rendering dal punto di vista dell'utente.</em></figcaption>
    <br><br><br>
</figure>

#### I pro del rendering lato client (CSR)

- L'utente riceve rapidamente la risorsa dal server. Nel nostro caso, una pagina `HTML` quasi vuota, ma d'altra parte, l'utente la riceve rapidamente! In termini tecnici, il rendering lato client produce un alto tempo al primo byte (**TTFB**)[^2]
- Arguabilmente accessibile da ragionare. Tutta la logica, il recupero dei dati, il templating e il routing sono gestiti in un unico posto - il client.

#### I contro del rendering lato client

- Potenzialmente richiede molto tempo all'utente per vedere qualcosa di tangibile sulla nostra pagina, cioè inizialmente si trovano di fronte a uno schermo vuoto. Anche se cambiamo la pagina `HTML` iniziale inviata al browser per essere un guscio di applicazione vuoto, richiede comunque tempo per l'utente vedere i dati finali, cioè dopo che il Javascript è stato analizzato e i dati recuperati dal server.

- Man mano che l'applicazione cresce, la quantità di Javascript analizzata ed eseguita prima di visualizzare i dati aumenta. Questo può influire negativamente sulle prestazioni mobili.

- Il tempo di interattività della pagina (**TTI**)[^3] ne risente, ad esempio, richiede molto tempo prima che i nostri utenti possano interagire con i commenti. Tutto il Javascript deve essere analizzato e tutti i dati associati devono essere recuperati prima.

- SEO dannoso se non implementato correttamente.

---

### Rendering lato server

<figure>
    <img src="images/ch3/choosing-ssr.png" width="70%" alt="Scegliere il rendering lato server." align="center">
    <figcaption><em>Scegliere il rendering lato server.</em></figcaption>
    <br><br><br>
</figure>

Supponiamo di non essere soddisfatti del rendering lato client e decidiamo di fare il contrario.

All'estremità opposta del polo di rendering si trova il rendering lato server.

In un'applicazione renderizzata lato server, un utente naviga sul nostro sito e il server genera l'intera `HTML` per la pagina e la invia all'utente.

Nel nostro esempio, ecco come sarebbe un flusso semplificato:

1. L'utente visita il nostro sito web.
2. I dati per l'articolo, il profilo utente e i commenti vengono recuperati sul server.
3. Il server renderizza la pagina `HTML` con l'articolo, il numero di commenti e altre risorse necessarie.
4. Il server invia al client una pagina `HTML` completamente formata.

<figure>
    <img src="images/ch3/aa.png" width="70%" alt="Visualizzare il processo di rendering dal punto di vista dell'utente." align="center">
    <figcaption><em>Visualizzare il processo di rendering dal punto di vista dell'utente.</em></figcaption>
    <br><br><br>
</figure>

NB: si presume che il server invii una pagina `HTML` per lo più statica con Javascript minimo necessario per l'interattività.

#### I pro del rendering lato server

- Non appena il browser dell'utente riceve la nostra pagina `HTML` completamente formata, possono quasi immediatamente interagire con essa, ad esempio, i commenti renderizzati. Non c'è bisogno di aspettare che altro Javascript venga caricato e analizzato. In termini di prestazioni, il tempo di interattività (**TTI**) è uguale al primo paint contentful (**FCP**).[^4]
- Grandi benefici SEO poiché i motori di ricerca possono indicizzare le tue pagine e scansionarle senza problemi.

#### I contro del rendering lato server

- Generare pagine sul server richiede tempo. Nel nostro caso, dobbiamo aspettare che tutti i dati rilevanti vengano recuperati sul server. Di conseguenza, il tempo al primo byte (**TTFB**)[^5] è lento.
- Richiede molte risorse: il server si assume l'onere di renderizzare i contenuti per utenti e bot. Di conseguenza, i costi associati al server aumentano poiché il rendering deve essere fatto sul server.
- Ricaricamenti completi della pagina per ogni risorsa richiesta dal server.

---

### Rendering lato server con idratazione lato client

Abbiamo esplorato il rendering su entrambi i lati del polo di rendering dell'applicazione. Tuttavia, cosa succederebbe se ci fosse un modo per utilizzare il rendering lato server e lato client? Una strategia proprio nel mezzo del polo di rendering ipotetico?

<figure>
    <img src="images/ch3/ssr-with-client-rehydration.png" width="70%" alt="Scegliere SSR con idratazione lato client." align="center">
    <figcaption><em>Scegliere SSR con idratazione lato client.</em></figcaption>
    <br><br><br>
</figure>

Se stessimo costruendo un'applicazione interattiva e lavorando con un framework come React o Vue, un approccio ampiamente comune è renderizzare sul server e idratare sul client.

L'idratazione, in termini semplici, significa renderizzare nuovamente l'intera applicazione sul client per collegare i gestori di eventi al DOM e supportare l'interattività.

In teoria, questo dovrebbe darci i vantaggi del rendering lato server più l'interattività che otteniamo con applicazioni ricche di rendering lato client.

Nel nostro esempio, ecco come sarebbe un flusso semplificato:

1. L'utente visita il nostro sito web.
2. I dati per l'articolo, il profilo utente e i commenti vengono recuperati sul server.
3. Il server renderizza la pagina `HTML` con l'articolo, il numero di commenti e altre risorse necessarie.
4. Il server invia al client una pagina `HTML` completamente formata insieme al runtime Javascript del client.
5. Il client quindi "avvia" il Javascript per rendere la pagina interattiva.

Rendere interattiva una pagina altrimenti statica (ad esempio, collegare i listener degli eventi) è chiamato idratazione.

<figure>
    <img src="images/ch3/ssr-csr-hydrate-flow.png" width="70%" alt="Visualizzare il processo di rendering dal punto di vista dell'utente." align="center">
    <figcaption><em>Visualizzare il processo di rendering dal punto di vista dell'utente.</em></figcaption>
    <br><br><br>
</figure>

#### I pro del rendering lato server con idratazione lato client

- Benefici del SSR, ad esempio, FP e FMP rapidi
- Può alimentare applicazioni altamente interattive.
- Stile di rendering supportato nella maggior parte dei framework frontend come React e Vue.

#### I contro del rendering lato server con idratazione lato client

- Tempo al primo byte lento - simile al SSR standard.
- Può ritardare il tempo di interattività (TTI) facendo sembrare l'interfaccia utente pronta prima di completare l'elaborazione lato client. Il periodo in cui l'interfaccia utente sembra pronta ma non è reattiva (non idratata) è stato - piuttosto ironicamente - soprannominato la valle dell'inquietudine.

NB: questo presuppone che alcune parti della nostra applicazione, come i like e i commenti, possano essere interagite, ad esempio, cliccate per eseguire ulteriori azioni.

---

### Idratazione parziale per la vittoria

Combinare il rendering lato server con l'idratazione lato client ha il potenziale per offrire il meglio di entrambi i mondi. Tuttavia, non è privo di demeriti.

Un modo per affrontare il pesante ritardo nel tempo di interattività (TTI) sembra ovvio. Invece di idratare l'intera applicazione, perché non idratare solo le parti interattive?

<figure>
    <img src="images/ch3/p-hydration.png" width="70%" alt="Idratazione parziale vs idratazione dell'intera pagina." align="center">
    <figcaption><em>Idratazione parziale vs idratazione dell'intera pagina.</em></figcaption>
    <br><br><br>
</figure>

A differenza dell'idratazione dell'intera applicazione lato client, l'idratazione parziale si riferisce all'idratazione di parti specifiche di un'applicazione lasciando il resto statico.

Ad esempio, nella nostra applicazione, lasceremmo il resto della pagina statico mentre idratiamo solo il pulsante like e la sezione dei commenti.

Possiamo anche portare l'idratazione parziale oltre e implementare ciò che è noto come idratazione pigra. Ad esempio, la nostra applicazione ha una sezione dei commenti sotto la visualizzazione iniziale.

In questo caso, possiamo idratare il pulsante like quando la pagina viene caricata e idratare la sezione dei commenti solo quando l'utente scorre sotto la visualizzazione iniziale.

<figure>
    <img src="images/ch3/a-4.png" width="70%" alt="Idratare la sezione dei commenti in un secondo momento." align="center">
    <figcaption><em>Idratare la sezione dei commenti in un secondo momento.</em></figcaption>
    <br><br><br>
</figure>

Parliamo di flessibilità!

#### I pro dell'idratazione parziale

- Gli stessi benefici del rendering lato server con idratazione lato client.
- Tempo di interattività più rapido poiché l'intera applicazione non viene idratata.

#### I contro dell'idratazione parziale

- Se la maggior parte delle parti dell'applicazione sono interattive e hanno un'alta priorità, il vantaggio dell'idratazione parziale potrebbe essere discutibilmente minimo, cioè l'intera applicazione richiederebbe lo stesso tempo per essere idratata.

### Da dove proviene l'architettura delle islands?

L'architettura delle islands si basa sulla fondazione dell'idratazione parziale. Essenzialmente, l'architettura delle islands si riferisce all'avere "isole di interattività" su una pagina `HTML` altrimenti statica.

<figure>
    <img src="images/ch3/independent-islands.png" width="70%" alt="Isole di interattività su una pagina web altrimenti statica." align="center">
    <figcaption><em>Isole di interattività su una pagina web altrimenti statica.</em></figcaption>
    <br><br><br>
</figure>

Per dare un senso a questo, pensa a queste islands come a componenti parzialmente idratati. Quindi, l'intera pagina non viene idratata, ma piuttosto queste islands.

---

## Un'implementazione dell'architettura delle islands con idratazione parziale

È il momento del gioco, amico.

Questa sezione potrebbe sembrare impegnativa, ma ti suggerisco di prenderti il tuo tempo e di codificare insieme se possibile. Ma, naturalmente, probabilmente andrà bene se sei un ingegnere più esperto!

Inizieremo a costruire la nostra implementazione dell'architettura delle islands da zero. In termini più tecnici, implementeremo un'implementazione dell'architettura delle islands con idratazione parziale indipendente dal framework.

Phew! È un boccone.

Scomponiamolo.

### Obiettivi

L'obiettivo di questo esercizio non è costruire una libreria completa o creare un clone esatto dell'implementazione di Astro Island. No!

Il nostro obiettivo è svelare lo strato percepito di complessità e ridurre le component islands a un'unità fondamentale digeribile.

Ecco i requisiti funzionali per la nostra implementazione delle islands:

1. Indipendente dal framework: la nostra soluzione deve funzionare su più framework, ad esempio, `Preact`, `Vue`, `Petite-Vue` e `React`.
2. Un'implementazione dell'architettura delle islands con idratazione parziale: rimuoveremo il Javascript per impostazione predefinita e idrateremo solo quando necessario.
3. Nessun passaggio di build frontend: per semplicità, la nostra implementazione non considererà un passaggio di build frontend, ad esempio, utilizzando `babel.`
4. Supportare l'idratazione pigra: questa è una forma di idratazione parziale in cui possiamo attivare l'idratazione in un secondo momento e non immediatamente dopo il caricamento del sito. Ad esempio, se un'island è fuori schermo (non nella viewport), non caricheremo il Javascript per l'island. Lo faremo solo quando l'island è in vista.

### Installazione

Chiamiamo il nostro modulo island `mini-island`.

Per installare `mini-island`, uno sviluppatore importerà il nostro modulo _presto da costruire_ come mostrato di seguito:

```js
<script type="module">
  {/** importa un modulo mini-island.js **/}
  import "/mini-island.js"
</script>
```

Per godere dei benefici dell'idratazione parziale, gli sviluppatori aggiungeranno `mini-island.js` alla loro pagina con la promessa di avere una piccola impronta JS - un piccolo prezzo da pagare per ottenere isole di interattività parzialmente idratate.

### Progettazione dell'API

Il nostro primo obiettivo è assicurarci che la nostra soluzione sia indipendente dal framework. Una soluzione nativa eccellente per implementazioni indipendenti dal framework sono i **web components**[^6].

Per definizione, i web components sono un insieme di tecnologie che ci permettono di creare elementi personalizzati riutilizzabili.

Se sei nuovo ai web components, invece di renderizzare un elemento HTML standard, ad esempio, un `div`, creeremo il nostro elemento HTML personalizzato, `mini-island`.

`mini-island.js` esporrà un elemento personalizzato con il seguente utilizzo di base:

```js
<mini-island>Questa è un'island</mini-island>
```

All'interno di `<mini-island>`, uno sviluppatore sarà in grado di sfruttare un'isola di interattività su una pagina altrimenti statica.

Supporteremo tre diversi attributi `<mini-island>` per gestire l'idratazione parziale e pigra: `client:idle`, `client:visible` e `client:media={QUERY}`.

Ecco un esempio di come verrebbero utilizzati su `<mini-island>`:

```js
<mini-island client:idle />
<mini-island client:visible />
<mini-island client:media="(max-width: 400px)" />
```

Questi attributi influenzeranno il modo in cui l'island viene idratata.

- `client:idle`: carica e idrata il javascript quando l'intera pagina è caricata[^7] e il browser è inattivo.[^8]
- `client:visible`: caricheremo e idrateremo il javascript dell'island una volta che l'island è visibile, ad esempio, è entrata nella viewport dell'utente.
- `client:media`: caricheremo e idrateremo l'island una volta che la query è soddisfatta, ad esempio, `client:media="(max-width: 400px)"`.

C'è un ultimo pezzo per la nostra progettazione dell'API. Come definiranno gli sviluppatori gli script o il markup da idratare?

Utilizzeremo l'elemento `<template>` ￼ HTML, l'elemento template di contenuto.

```html
<!-- ❌ utilizzo errato: -->
<mini-island client:idle>
  <script>
    console.log("questo dovrebbe essere parzialmente idratato");
  </script>
</mini-island>

<!-- ✅ utilizzo corretto: -->
<mini-island client:idle>
  <!-- utilizza l'elemento <template> -->
  <template>
    <script>
      console.log("questo dovrebbe essere parzialmente idratato");
    </script>
  </template>
</mini-island>
```

`<template>` è generalmente utilizzato per contenere `HTML` che non dovrebbe essere renderizzato immediatamente al caricamento della pagina. Tuttavia, l'`HTML` può essere istanziato tramite Javascript.

Ad esempio, supponendo che un utente volesse registrare un avviso nella console ma volesse utilizzare la nostra implementazione dell'island, farebbero quanto segue:

```js
<mini-island>
  <h2> Avviso, qualcosa potrebbe essere sbagliato </h2>
  <template data-island>
     <script type="module">
		console.error("qualcosa è andato storto")
     </script>
  </template>
<mini-island>
```

Quando quanto sopra viene renderizzato, il messaggio `<h2> Avviso, qualcosa potrebbe essere sbagliato </h2>` verrà visualizzato. Tuttavia, gli elementi figli del `template` non verranno renderizzati per impostazione predefinita, cioè lo `script` non verrà mai eseguito.

La nostra implementazione `mini-island` prenderà il contenuto del `template` e inizializzerà lo `<script>` quando desiderato.

Ad esempio, se l'utente passa un attributo `client:visible`, ci assicureremo che lo script venga eseguito solo quando l'island è visibile.

```js
<mini-island client:visible>
  <h2> Avviso, qualcosa potrebbe essere sbagliato </h2>
  <template data-island>
     <script type="module">
		console.error("qualcosa è andato storto")
     </script>
  </template>
<mini-island>
```

È importante notare che ci aspettiamo che lo sviluppatore passi un attributo `data-island` al `template`. Idrateremo solo i template con l'attributo `data-island` per evitare di interferire con altri potenziali template definiti dall'utente.

Non preoccuparti se questi concetti sembrano confusi in questo momento; li implementeremo e testeremo con esempi che solidificheranno la tua comprensione.

### Iniziare

Pronto?

Inizia creando un file `mini-island.js` in qualsiasi directory desideri.

In `mini-island`, crea un componente personalizzato di base come annotato di seguito:

```js
// 📂 mini-island.js

/**
 * Definisci una classe MiniIsland per incapsulare il comportamento del 
nostro elemento personalizzato, <mini-island>
 * Questa classe estende HTMLElement dove l'interfaccia HTMLElement 
rappresenta qualsiasi elemento HTML.
 */
class MiniIsland extends HTMLElement {
  /**
   * Definisci il nome per l'elemento personalizzato come proprietà di classe statica.
   * I nomi degli elementi personalizzati richiedono l'uso di un trattino (kebab-case).
   * Il nome non può essere una singola parola. ✅ mini-island ❌ 
miniIsland
   */
  static tagName = "mini-island";
  /**
   * Definisci gli attributi dell'elemento island
   *, ad esempio, <mini-island data-island>
   */
  static attributes = {
    dataIsland: "data-island",
  };
}

/**
 * La nostra soluzione si basa fortemente sui web components. Verifica che il
 * browser supporti i web components tramite la proprietà 'customElements'
 */

if ("customElements" in window) {
  /**
   * Registra il nostro elemento personalizzato sull'oggetto CustomElementRegistry utilizzando il metodo define.
   *
   * NB: L'interfaccia CustomElementRegistry fornisce metodi per registrare elementi personalizzati e interrogare elementi registrati.
   *
   * NB: Gli argomenti del metodo define sono il nome dell'elemento personalizzato (mini-island)
   * e la classe (MiniIsland) che definisce il comportamento dell'elemento personalizzato.
   *
   * NB: "MiniIsland.tagName" di seguito rappresenta la proprietà di classe statica, cioè "static tagName".
   */
  window.customElements.define(MiniIsland.tagName, MiniIsland);
} else {
  /**
   * elementi personalizzati non supportati, registra un errore nella console
   */
  console.error(
    "Island non può essere avviata perché Window.customElements non è disponibile."
  );
}
```

Facciamo alcuni test manuali di base per orientarci nella giusta direzione.

Crea un nuovo file `demos/initial.html` con il seguente contenuto:

```js
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Demo iniziale dell'island</title>

    <script type="module">
      import "../mini-island.js";
    </script>
  </head>
  <body>
    <h1>Demo iniziale dell'island</h1>
  </body>
</html>

```

Per visualizzare questo tramite un server web locale, esegui il seguente comando dalla directory del progetto:

```bash
 npx local-web-server
```

Per impostazione predefinita, questo dovrebbe avviare un server web statico locale sulla porta `8000`. Ora possiamo visualizzare la pagina demo iniziale su `http://localhost:8000/demos/initial.html`

<figure>
    <img src="images/ch3/CleanShot%202023-05-14%20at%2007.29.14.png" width="70%" alt="La pagina demo iniziale." align="center">
    <figcaption><em>La pagina demo iniziale.</em></figcaption>
    <br><br><br>
</figure>

Confermiamo che il nostro elemento personalizzato `mini-island` è registrato rendendo l'elemento personalizzato con un semplice elemento figlio paragrafo:

```html
<!-- 📂 demos/initial.html -->
...
<body>
  <h1>Demo iniziale dell'island</h1>
  <mini-island>
    <p>Ciao futura island</p>
  </mini-island>
</body>
```

Questo renderizzerà l'elemento personalizzato e il paragrafo `Ciao futura island` come previsto:

<figure>
    <img src="images/ch3/CleanShot%202023-05-14%20at%2007.27.26.png" width="70%" alt="Rendering dell'elemento personalizzato con un elemento figlio." align="center">
    <figcaption><em>Rendering dell'elemento personalizzato con un elemento figlio.</em></figcaption>
    <br><br><br>
</figure>

Ora, andiamo avanti e aggiungiamo del Javascript all'interno di `<mini-island>` come mostrato di seguito:

```html
<!-- 📂 demos/initial.html -->
...
<mini-island>
  <p>Ciao futura island</p>
  <script type="module">
    console.warn("QUESTO È UN AVVISO DA UN'ISLAND");
  </script>
</mini-island>
```

Se aggiorni la pagina e controlli la console del browser, dovremmo vedere l'avviso registrato.

<figure>
    <img src="images/ch3/CleanShot%202023-05-14%20at%2007.32.44.png" width="70%" alt="Avviso della console dall'island." align="center">
    <figcaption><em>Avviso della console dall'island.</em></figcaption>
    <br><br><br>
</figure>

Questo significa che lo script è stato eseguito quasi immediatamente. Non è la nostra soluzione ideale.

Mentre immagini e video rappresentano oltre il 70% dei byte scaricati per il sito web medio, byte per byte, JavaScript ha un impatto negativo più significativo sulle prestazioni.

Quindi, il nostro obiettivo è garantire che il Javascript non venga eseguito per impostazione predefinita. Renderizzeremo qualsiasi markup rilevante nell'island (HTML e CSS) ma differiremo il caricamento del Javascript.

### Sfruttare l'elemento template di contenuto

`<template>` è un elemento HTML nativo quasi perfetto per il nostro caso d'uso.

I contenuti all'interno di un elemento `<template>` vengono analizzati per correttezza dal browser ma non renderizzati.

Ad esempio, andiamo avanti e avvolgiamo lo script dell'esempio precedente in un elemento `<template>` come mostrato di seguito:

```html
<!-- 📂 demos/initial.html -->
...
<mini-island>
  <p>Ciao futura island</p>
  <template>
    <script type="module">
      console.warn("QUESTO È UN AVVISO DA UN'ISLAND");
    </script>
  </template>
</mini-island>
```

Se aggiorni la pagina, noterai che il paragrafo `Ciao futura island` viene renderizzato, ma lo `script` all'interno di `<template>` no, cioè nessun log nella console.

Questo è il primo passo: isolare il javascript dal caricamento immediato.

Tuttavia, l'obiettivo finale qui è garantire che lo sviluppatore possa decidere quando eseguire lo `script` all'interno del nostro template dell'island.

Come discusso nella proposta di implementazione dell'API, considera quanto segue:

```html
<mini-island client:visible>
  <p>Ciao futura island</p>
  <template>
    <script type="module">
      console.warn("QUESTO È UN AVVISO DA UN'ISLAND");
    </script>
  </template>
</mini-island>
```

Con l'attributo `client:visible`, inizializzeremo il script solo quando l'island è visibile (all'interno della viewport dell'utente).

Senza considerare gli attributi `client:`, andiamo avanti e inizializziamo qualsiasi contenuto del template non appena l'elemento `<mini-island>` è collegato al DOM.

Considera il codice annotato di seguito:

```js
// 📂 mini-island.js
class MiniIsland extends HTMLElement {
  // ...

  /**
   * Il connectedCallback fa parte del callback del ciclo di vita degli elementi personalizzati.
   * Viene invocato ogni volta che l'elemento personalizzato è collegato al DOM
   */
  async connectedCallback() {
    /**
     * Non appena l'island è collegata, andremo avanti e idrateremo l'island
     */
    await this.hydrate();
  }

  hydrate() {
    /**
     * Recupera gli elementi figlio <template> rilevanti dell'island
     */
    const relevantChildTemplates = this.getTemplates();
  }
}
```

Ora, ci concentreremo su `getTemplates()`.

Poiché `<mini-island>` è un elemento personalizzato che estende un `HTMLElement` standard, possiamo accedere ai metodi di interrogazione del DOM tradizionali come `querySelectorAll`[^9].

Quindi, utilizziamo `querySelectorAll` per recuperare un elenco di tutti gli elementi figlio template con un attributo `data-island`.

```js
// 📂 mini-island.js
// ...

getTemplates() {
  /**
   * querySelectorAll() restituisce un elenco degli elementi del documento che corrispondono al gruppo specificato di selettori.
   * Il selettore, in questo caso, è della forma "template[data-island]."
   *, cioè this.querySelectorAll("template[data-island]")
  */
  return this.querySelectorAll(
    `template[${MiniIsland.attributes.dataIsland}]`
  );
}
```

Nota che l'attributo `data-island` viene recuperato nel codice sopra tramite `MiniIsland.attributes.dataIsland`.

Inoltre, ricordi perché stiamo utilizzando l'attributo `data-island`?

Questo perché vogliamo dare agli sviluppatori la flessibilità di utilizzare elementi `<template>` standard all'interno della nostra island. Quindi, la nostra island si preoccuperà solo degli elementi `<template data-island>`.

Ora che abbiamo recuperato il nodo template tramite `getTemplates()`, prenderemo il suo contenuto e lo idrateremo.

Aggiorniamo il metodo `hydrate` come mostrato di seguito:

```js
// 📂 mini-island.js
// ...
hydrate() {
    /**
     * Recupera gli elementi figlio <template> rilevanti dell'island
     */
    const relevantChildTemplates = this.getTemplates();
    /**
     * Prendi il sottoalbero del DOM all'interno del template e sostituisci il template con il contenuto live
     */
    this.replaceTemplates(relevantChildTemplates);
}
```

Il metodo `replaceTemplates` è mostrato di seguito:

```js
// 📂 mini-island.js
// ...
 replaceTemplates(templates) {
    /**
     * Itera su tutti i nodi nell'elenco dei template.
     * templates si riferisce a un NodeList di template
     * node si riferisce a un singolo <template>
     */
    for (const node of templates) {
      /**
       * sostituisci il <template> con il suo contenuto HTML
       * ad esempio, <template><p>Ciao</p></template> diventa <p>Ciao</p>
       */
      node.replaceWith(node.content);
    }
  }
```

Vedi cosa stiamo facendo qui?

Stiamo prendendo il sottoalbero del DOM del template, accedendo al suo contenuto e rimuovendo l'elemento `<template>`.

```html
<!-- 👀 prima -->
<mini-island>
  <template>
    <p>Ciao</p>
  </template>
  <mini-island>
    <!-- ✅ dopo -->
    <mini-island>
      <p>Ciao</p>
      <mini-island></mini-island></mini-island></mini-island
></mini-island>
```

Questo allegherà il contenuto al DOM e avvierà il rendering e il caricamento dello script.

Con i template ora sostituiti, andiamo avanti e modifichiamo il file demo iniziale per contenere un esempio più tangibile, come mostrato di seguito:

```js
<!-- 📂 demos/initial.html -->
<mini-island>
  <p>Ciao futura island</p>
  <template data-island>
    <script type="module">
      console.warn("QUESTO È UN AVVISO DA UN'ISLAND");
    </script>
  </template>
</mini-island>
```

Nota che l'elemento `<template>` ha l'attributo `data-island`. Questo è il modo in cui segnaliamo all'island di idratare il contenuto del template.

Ora, aggiorna il browser e nota come viene attivato il `console.warn`.

<figure>
    <img src="images/ch3/CleanShot%202023-05-15%20at%2007.10.42.png" width="70%" alt="Script dell'island idratato." align="center">
    <figcaption><em>Script dell'island idratato.</em></figcaption>
    <br><br><br>
</figure>

Se ispezioni anche gli elementi, noterai che il `<template>` è stato sostituito con il suo contenuto live.

<figure>
    <img src="images/ch3/CleanShot%202023-05-15%20at%2007.11.54.png" width="70%" alt="Elemento template dell'island sostituito." align="center">
    <figcaption><em>Elemento template dell'island sostituito.</em></figcaption>
    <br><br><br>
</figure>

Stiamo ufficialmente idratando la nostra island!

### Gestire l'idratazione pigra tramite attributi "client:"

La nostra soluzione attuale non ci farà vincere premi. Non appena l'island è collegata al DOM, idratiamo l'island. Rendiamola migliore introducendo l'idratazione pigra.

L'idratazione pigra è una forma di idratazione parziale in cui idratiamo in un secondo momento - non immediatamente dopo il caricamento della pagina.

L'idratazione pigra è potente perché possiamo determinare cosa è essenziale o prioritario per il nostro sito, cioè possiamo scegliere di ritardare l'esecuzione del Javascript non importante.

Aggiorna il documento `initial.html` per considerare il nostro primo caso d'uso. Ecco il codice aggiornato:

```html
<!-- 📂 demos/initial.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Demo iniziale dell'island</title>

    <script type="module">
      import "../mini-island.js";
    </script>
  </head>
  <body>
    <h1>Demo iniziale dell'island</h1>
    <!-- 👀 guarda qui  -->
    <p style="padding-bottom: 100vh">Scorri verso il basso</p>
    <!-- 👀 guarda qui  -->
    <mini-island client:visible>
      <p>Ciao island</p>

      <template data-island>
        <script type="module">
          console.warn("QUESTO È UN AVVISO DA UN'ISLAND");
        </script>
      </template>
    </mini-island>
  </body>
</html>
```

<figure>
    <img src="images/ch3/CleanShot%202023-05-15%20at%2007.18.38.png" width="70%" alt="Il demo client:visible." align="center">
    <figcaption><em>Il demo client:visible.</em></figcaption>
    <br><br><br>
</figure>

Ora abbiamo un paragrafo che dice `scorri verso il basso`, che ha un padding inferiore sufficiente per spingere l'island fuori dalla viewport.

Con l'attributo `client:visible` su `<mini-island>`, non dovremmo idratare l'island tranne quando è visibile, cioè l'utente scorre per visualizzare l'island.

Tuttavia, prova questo nel tuo browser.

<figure>
    <img src="images/ch3/CleanShot%202023-05-15%20at%2007.20.43.png" width="70%" alt="L'island viene idratata prima di essere in vista" align="center">
    <figcaption><em>L'island viene idratata prima di essere in vista.</em></figcaption>
    <br><br><br>
</figure>

Lo script viene idratato prima che scorriamo (non appena la pagina viene caricata) e viene registrato il messaggio `QUESTO È UN AVVISO DA UN'ISLAND`.

Impediamo che ciò accada.

Per ottenere questo, dai un'occhiata al metodo hydrate dell'island:

```js
  hydrate() {
    const relevantChildTemplates = this.getTemplates();
    this.replaceTemplates(relevantChildTemplates);
  }
```

Concettualmente, miriamo ad aspettare che determinate condizioni di caricamento siano soddisfatte prima di sostituire i template dell'island. In questo caso, vogliamo aspettare fino a quando l'island è visibile.

In pseudo-codice:

```js
  hydrate() {
     // Ottieni le condizioni dell'island, ad esempio, client:visible, client:idle
    // Se queste esistono, aspetta che le condizioni siano soddisfatte prima dei passaggi successivi
    const relevantChildTemplates = this.getTemplates();
    this.replaceTemplates(relevantChildTemplates);
  }
```

Per gestire le condizioni di caricamento della nostra island, introduciamo una nuova classe `Conditions` come mostrato di seguito:

```js
// 📂 mini-island.js

// ...
class Conditions {}

// stesso codice esistente ...
if ("customElements" in window) {
  window.customElements.define(MiniIsland.tagName, MiniIsland);
} else {
  console.error(
    "Island non può essere avviata perché Window.customElements non è disponibile."
  );
}
```

All'interno di `Conditions`, introdurremo una proprietà statica che è una rappresentazione chiave-valore dell'attributo `client:` e dei metodi asincroni.

<figure>
    <img src="images/ch3/attr-promise.png" width="80%" alt="Un oggetto con chiave-valore corrispondente all'attributo e alla condizione della promessa." align="center">
    <figcaption><em>Un oggetto con chiave-valore corrispondente all'attributo e alla condizione della promessa.</em></figcaption>
    <br><br><br>
</figure>

Le nostre condizioni saranno soddisfatte in un momento successivo sconosciuto. Quindi, le rappresenteremo con funzioni asincrone. Queste funzioni asincrone restituiranno promesse che verranno risolte quando la condizione associata sarà soddisfatta.

Ecco la rappresentazione di questo in codice:

```js
// // 📂 mini-island.js
// ...
class Conditions {
  /**
   * Una mappa delle condizioni di caricamento e dei rispettivi metodi asincroni
   */
  static map = {
    idle: Conditions.waitForIdle,
    visible: Conditions.waitForVisible,
    media: Conditions.waitForMedia,
  };

  static waitForIdle() {
    return new Promise((resolve) => resolve());
  }

  static waitForVisible() {
    return new Promise((resolve) => resolve());
  }

  static waitForMedia() {
    return new Promise((resolve) => resolve());
  }
}
```

Al momento, le promesse si risolvono immediatamente. Tuttavia, andiamo avanti e sviluppiamo il nostro caso d'uso per `client:visible`.

Innanzitutto, esporremo un metodo `getConditions` sulla classe `Conditions`. Il metodo controllerà se un determinato nodo DOM (nel nostro caso, la nostra `mini-island`) ha un attributo nella forma di `client:${condition}`.

Ecco l'implementazione annotata:

```js
// 📂 mini-island.js

class Conditions {
  // ...
  static getConditions(node) {
    /**
     * La variabile result conterrà il
     * chiave:valore che rappresenta condition:attribute.
     * ad esempio, per <mini-island client:visible>
     * result dovrebbe essere { visible: "" }
     * e per <mini-island client:media="(max-width: 400px)" />
     * result dovrebbe essere { media: "(max-width: 400px)" }
     */
    let result = {};

    /**
     * Cicla su tutte le chiavi della mappa statica,
     *, cioè ["idle", "visible", "media"]
     */
    for (const condition of Object.keys(Conditions.map)) {
      /**
       * Controlla se il nodo ha l'attributo
       * della forma "client:${key}".
       */
      if (node.hasAttribute(`client:${condition}`)) {
        /**
         * Se il nodo ha l'attributo...
         * salva la condizione (chiave) - attributo (valore)
         * nell'oggetto result
         */
        result[condition] = node.getAttribute(`client:${condition}`);
      }
    }
    /** restituisci il result */
    return result;
  }
}
```

Successivamente, esporremo un metodo `hasConditions` responsabile di controllare se un'island ha una o più condizioni:

```js
// 📂 mini-island.js
// ...
class Conditions {
  // ...
  static hasConditions(node) {
    /**
     * Utilizzando il metodo di classe statica "getConditions", recupera
     * una mappa degli attributi delle condizioni
     */
    const conditionAttributesMap = Conditions.getConditions(node);

    /**
     * Controlla la lunghezza delle chiavi del result per determinare se ci sono
     * condizioni di caricamento sul nodo
     */
    return Object.keys(conditionAttributesMap).length > 0;
  }
}
```

Con `hasConditions` e `getConditions` pronti, andiamo avanti e utilizziamoli all'interno del metodo `hydrate` di `MiniIsland`.

Innanzitutto, ecco lo stato attuale del metodo `hydrate`.

```js
// 📂 mini-island.js

class MiniIsland extends HTMLElement {
  // ...
  hydrate() {
    const relevantChildTemplates = this.getTemplates();
    this.replaceTemplates(relevantChildTemplates);
  }
  // ...
}
```

Ora, aggiorna il metodo con quanto segue. Ho fornito annotazioni per renderlo più facile da capire.

```js
// 📂 mini-island.js

class MiniIsland extends HTMLElement {
  // ...
  async hydrate() {
    /**
     * conditions conterrà un array di potenziali
     * promesse da risolvere prima dell'idratazione
     */
    const conditions = [];

    /**
     * Ottieni la mappa delle condizioni - valore dell'attributo
     * NB: l'argomento passato a
     * `Conditions.getConditions` è il nodo dell'island
     */
    let conditionAttributesMap = Conditions.getConditions(this);

    /**
     * Cicla sulla variabile conditionAttributesMap
     */
    for (const condition in conditionAttributesMap) {
      /**
       * Prendi la funzione asincrona della condizione dalla mappa statica
       * Ricorda che la funzione restituisce una promessa quando invocata
       */
      const conditionFn = Conditions.map[condition];

      /**
       * Controlla se la funzione della condizione esiste
       */
      if (conditionFn) {
        /**
         * Invoca la funzione della condizione con due argomenti:
         * (1) Il valore dell'attributo della condizione impostato sul nodo
         * Ad esempio:
         * per <mini-island client:visible /> questo è una stringa vuota ""
         * per <mini-island client:media="(max-width: 400px)" />
         * Questa è la stringa "(max-width: 400px)"
         *
         * (2) Il nodo, cioè il nodo DOM dell'island
         */
        const conditionPromise = conditionFn(
          conditionAttributesMap[condition],
          this
        );

        /**
         * aggiungi la promessa all'array delle conditions
         */

        conditions.push(conditionPromise);
      }

      /**
       * Attendi che tutte le promesse delle condizioni siano
       * risolte prima di sostituire i nodi del template
       */
      await Promise.all(conditions);
      /**
       * Recupera gli elementi figlio <template> rilevanti dell'island
       */
      const relevantChildTemplates = this.getTemplates();
      /**
       * Prendi il sottoalbero del DOM nel template
       * e sostituisci il template con il contenuto live
       */
      this.replaceTemplates(relevantChildTemplates);
    }
  }
}
```

Al momento, ricorda che le nostre promesse delle condizioni in `Conditions` si risolvono immediatamente.

Prima di testare la nostra soluzione, dobbiamo soddisfare la condizione per l'attributo `client:visible`.

Come facciamo a garantire che l'island sia visibile?

La soluzione migliore qui è utilizzare l'API `IntersectionObserver`[^10]. Sfruttiamola come mostrato di seguito:

```js
// 📂 mini-island.js

class Conditions {
  // ...
  /**
   *
   * @param noop - il valore dell'attributo della condizione.
   * Questo è chiamato "noop" poiché non è rilevante in questa condizione, cioè,
   * come per la nostra API, client:visible ha sempre un valore di attributo falso, ad esempio,
   * ✅ <mini-island client:visible />
   * ❌ <mini-island client:visible={some-value} />
   * @param el - l'elemento nodo.
   * Questo rappresenta il nostro nodo DOM dell'island passato durante l'idratazione
   * @returns - una Promessa che si risolve quando "el" è visibile
   * NB: si basa sull'API Intersection Observer
   */
  static waitForVisible(noop, el) {
    /**
     * Se l'API Intersection Observer non è disponibile,
     * vai avanti ed esci immediatamente.
     */
    if (!("IntersectionObserver" in window)) {
      return;
    }

    /**
     * Altrimenti, imposta una nuova Promessa che si risolve quando il
     * parametro nodo (il nostro nodo DOM dell'island) è visibile
     */
    return new Promise((resolve) => {
      let observer = new IntersectionObserver((entries) => {
        let [entry] = entries;

        /**
         * è visibile?
         */
        if (entry.isIntersecting) {
          /**
           * rimuovi l'osservatore
           */
          observer.unobserve(entry.target);
          /**
           * risolvi la promessa
           */
          resolve();
        }
      });

      /**
       * imposta l'osservatore sull'argomento "el"
       */
      observer.observe(el);
    });
  }
}
```

Questo è un ottimo lavoro!

Torna all'applicazione demo `initial.html` in esecuzione nel tuo browser, aggiorna e nota come si comporta l'island.

L'island non viene più idratata fino a quando non scorriamo verso il basso e l'island è visibile 🎉

Ben fatto, amico! Datti una pacca sulla spalla e prenditi una tazza di tè. Abbiamo fatto un ottimo lavoro! Fai una pausa se ne hai bisogno e passiamo al prossimo set di requisiti quando sei pronto.

### Supportare le condizioni client:idle e client:media

Abbiamo una soluzione abbastanza robusta all'interno del metodo `hydrate`. Quindi, per supportare più condizioni di caricamento, dobbiamo sviluppare le altre promesse delle condizioni.

#### waitForIdle

Fai una pausa e considera come dovremmo fare questo. Ad esempio, su quale euristica ci basiamo per determinare quando il browser è "idle"?

Sorge la domanda, cos'è "idle" in questo caso?

Bene, per la nostra implementazione, la definizione di idle è quando il browser non sta caricando attivamente risorse e non sono in corso eventi critici per la latenza, come animazioni e risposte agli input.

Per ottenere questo, ci baseremo su due proprietà
(i) L'evento `document.readyState` [^11]

Se il valore di questo evento è `complete`, il documento e tutte le sotto-risorse hanno terminato il caricamento. Questo include tutte le risorse dipendenti come fogli di stile, script, iframe e immagini.

Ascoltare questo evento garantisce che idratiamo l'island quando tutte le altre risorse essenziali sono state scaricate.

(ii) Il metodo `window.requestIdleCallback()` [^12]

Per definizione, il metodo `window.requestIdleCallback()` metterà in coda una funzione da chiamare quando un browser è inattivo. Questo garantisce che la funzione venga eseguita solo quando il browser non gestisce eventi critici per la latenza.

Mettiamo insieme questi elementi e creiamo una promessa che si risolve quando l'evento `document.readyState` è `complete` e non sono in corso eventi critici per la latenza.

Ecco l'implementazione annotata:

```js
// 📂 mini-island.js
// ...
class Conditions {
  // ...
  static waitForIdle() {
    const onLoad = new Promise((resolve) => {
      /**
       * La proprietà document.readyState
       * descrive lo stato di caricamento del documento.
       */
      if (document.readyState !== "complete") {
        /**
         * Imposta un listener per l'evento "load".
         * L'evento load viene attivato quando l'intera pagina
         * è stata caricata, comprese tutte le risorse dipendenti
         * come fogli di stile, script, iframe e
         * immagini.
         */
        window.addEventListener(
          "load",
          () => {
            /**
             * risolvi questa promessa una volta che l'evento "load" è stato attivato.
             */
            resolve();
          },
          /**
           * Rimuovi il listener dopo la prima
           * invocazione dell'evento "load".
           */
          { once: true }
        );
      } else {
        resolve();
      }
    });

    /**
     * Il metodo window.requestIdleCallback() mette in coda una
     * funzione da chiamare durante i periodi di inattività di un browser.
     * Questo consente agli sviluppatori di eseguire lavori in background
     * e a bassa priorità sul ciclo principale degli eventi
     */

    const onIdle = new Promise((resolve) => {
      /**
       * Controlla il supporto per "requestIdleCallback"
       */
      if ("requestIdleCallback" in window) {
        requestIdleCallback(() => {
          /**
           * passa la funzione di risoluzione della promessa
           * come operazione da mettere in coda
           */
          resolve();
        });
      } else {
        /**
         * risolvi la promessa immediatamente
         * se requestIdleCallback non è supportato
         */
        resolve();
      }
    });

    /**
     * waitForIdle attenderà che entrambe le
     * promesse siano risolte, cioè onIdle e onLoad
     */
    return Promise.all([onIdle, onLoad]);
  }
}
```

Ora, vai al file demo `initial.html` e aggiorna il file come mostrato di seguito:

```html
<!-- 📂 demos/initial.html -->
<!DOCTYPE html>
<html lang="en">
  <!-- ... -->
  <!-- contenuto invariato -->
  <body>
    <h1>Demo iniziale dell'island</h1>
    <img
      src="https://raw.githubusercontent.com/ohansemmanuel/larder/main/large_image.jpeg"
      alt="Immagine satellitare grande da 34MB di Effigis."
    />

    <mini-island client:idle>
      <p>Ciao island</p>

      <template data-island>
        <script type="module">
          console.warn("QUESTO È UN AVVISO DA UN'ISLAND");
        </script>
      </template>
    </mini-island>
  </body>
</html>
```

Nota che abbiamo introdotto una grande immagine da `34MB` da [Effigis](https://effigis.com/en/solutions/satellite-images/satellite-image-samples/) e passato un attributo `client:idle` a `<mini-island>`.

> Considera di scaricare l'immagine grande e di farvi riferimento localmente invece di colpire ripetutamente i server di GitHub.

La grande immagine terrà occupato il browser per un po' di tempo. Prima di testare questo nel browser, ti suggerisco di disabilitare la cache del browser tramite gli strumenti per sviluppatori.

<figure>
    <img src="images/ch3/CleanShot%202023-05-15%20at%2011.43.31.png" width="70%" alt="La proprietà di disabilitazione della cache in Firefox." align="center">
    <figcaption><em>La proprietà di disabilitazione della cache in Firefox.</em></figcaption>
    <br><br><br>
</figure>

Apri la pagina nel browser e nota come lo script non viene inizializzato fino a quando il browser non ha terminato il caricamento della grande immagine ed è in uno stato di inattività.

Questo è fantastico!

Invece di potenzialmente consentire al codice Javascript non prioritario di competere per le risorse del browser, lo abbiamo messo da parte per essere inizializzato in seguito durante il periodo di inattività del browser.

#### waitForMedia

La condizione media è affascinante. L'island viene idratata solo quando una query media CSS è soddisfatta. Questo è utile per i toggle mobili o altri elementi visibili solo su dimensioni dello schermo specifiche.

Sfrutteremo `window.matchMedia()` per determinare se il documento corrisponde alla stringa della query media.

Ecco l'implementazione annotata:

```js
// 📂 mini-island.js
// ...
class Conditions {
  /**
   *
   * @param {*} query - la stringa della query
   * passata all'attributo client:media
   * @returns Promessa che si risolve quando
   * il documento corrisponde alla query media CSS passata
   */
  static waitForMedia(query) {
    /**
     * window.matchMedia(query) restituisce un oggetto MediaQueryList.
     * Questo oggetto memorizza informazioni su una query media
     * applicata a un documento e una delle proprietà
     * su questo oggetto è "matches" - un booleano per
     * se il documento corrisponde alla query media o meno.
     * Crea un nuovo oggetto semplice di forma simile, cioè,
     * con una proprietà "matches"
     */
    let queryList = {
      matches: true,
    };

    if (query && "matchMedia" in window) {
      /** 
       Sovrascrivi il nostro stub con l'elenco delle query effettive
     */
      queryList = window.matchMedia(query);
    }

    /**
     * Se matchMedia non è supportato o la
     * query è veritiera, restituisci immediatamente
     * ad esempio, veritiera se matchMedia non è nell'oggetto window
     */
    if (queryList.matches) {
      return;
    }

    return new Promise((resolve) => {
      /**
       * Imposta un nuovo listener sull'oggetto queryList
       * e risolvi la promessa quando c'è una corrispondenza
       */
      queryList.addListener((e) => {
        if (e.matches) {
          resolve();
        }
      });
    });
  }
}
```

Con questo in atto, possiamo aggiornare il file demo `initial.html` al seguente:

```html
<!DOCTYPE html>
<html lang="en">
  <!-- contenuto invariato -->
  <body>
    <h1>Demo iniziale dell'island</h1>

    <mini-island client:media="(max-width: 400px)">
      <p>Ciao island</p>

      <template data-island>
        <script type="module">
          console.warn("QUESTO È UN AVVISO DA UN'ISLAND");
        </script>
      </template>
    </mini-island>
  </body>
</html>
```

Ora aggiorna la pagina nel tuo browser e nota come lo script non viene mai inizializzato fino a quando non ridimensioni la finestra del browser per soddisfare la query CSS, cioè una larghezza massima di `400px`.

### Supportare i framework: Vue, Petite-vue e Preact

La nostra implementazione `<mini-island>` è semplice ma efficace. Tuttavia, potresti non apprezzarla fino a quando non l'hai vista utilizzata con altri framework. Coincidentalmente, questo è anche uno dei nostri obiettivi, cioè sviluppare una soluzione indipendente dal framework.

Le seguenti sezioni mostrano esempi di framework che utilizzano `<mini-island>`. Per fare questo, costruiremo la stessa interfaccia utente del framework sotto forma di un semplice contatore.

#### Vue

Vue è un framework Javascript per la costruzione di interfacce utente. Il modello mentale di Vue si basa su HTML, CSS e Javascript standard, rendendolo facile da capire per la maggior parte delle persone.

Come previsto da un moderno framework UI, Vue è dichiarativo e reattivo.

Andiamo avanti e costruiamo un'applicazione contatore sfruttando Vue e `<mini-island>` come mostrato di seguito:

```html
<!-- 📂 demos/vue.html -->

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Demo mini-island Vue</title>

    <script type="module">
      import "../mini-island.js";
    </script>
  </head>
  <body>
    <h1>Vue</h1>
    <mark>Questo è un contatore Vue </mark>

    <p>
      Per impostazione predefinita, questo pulsante non carica alcun Javascript
      e non è idratato.
    </p>

    <p>
      Ridimensiona il tuo browser per soddisfare la query media:
      <code>(max-width: 400px)</code> per idratare l'island
    </p>

    <mini-island client:media="(max-width: 400px)">
      <div id="vue-app">
        <button @click="count++">
          <span>⬆️</span>

          <div>
            <strong>Vue</strong>
            <div>
              <span v-html="count">0</span>
              <span>-</span>
              <span>clic</span>
            </div>
          </div>
        </button>
      </div>

      <template data-island>
        <script type="module">
          import { createApp } from "https://unpkg.com/vue@3.2.36/dist/vue.esm-browser.prod.js";

          createApp({
            data: () => ({ count: 0 }),
          }).mount("#vue-app");
        </script>
      </template>
    </mini-island>
  </body>
</html>
```

Va bene se non capisci i frammenti di codice Vue. Ciò che è importante è il seguente:

- Il markup HTML viene renderizzato non appena la pagina HTML viene caricata e analizzata.
- Questo include il markup del contatore statico all'interno di `mini-island`, cioè

  ```html
  <div id="vue-app">
    <button @click="count++">
      <span>⬆️</span>

      <div>
        <strong>Vue</strong>
        <div>
          <span v-html="count">0</span>
          <span>-</span>
          <span>clic</span>
        </div>
      </div>
    </button>
  </div>
  ```

- Tuttavia, il contatore non è idratato a questo punto. Quindi, cliccando sul contatore non aumenterà il conteggio. Questo perché Vue non è stato caricato e il pulsante del contatore non è ancora idratato.
- Considera la condizione di caricamento impostata sull'island, cioè `client:media="(max-width: 400px)"`
- Ora, ridimensiona il tuo browser (usa gli strumenti per sviluppatori) a una larghezza inferiore a `400px` per idratare l'island.
- Questo importerà Vue e idraterà il contatore. Ecco il codice responsabile all'interno del template dell'island:

  ```html
  <template data-island>
    <script type="module">
      import { createApp } from "https://unpkg.com/vue@3.2.36/dist/vue.esm-browser.prod.js";

      createApp({
        data: () => ({ count: 0 }),
      }).mount("#vue-app");
    </script>
  </template>
  ```

- Il contatore dovrebbe ora essere idratato; possiamo ora cliccare a nostro piacimento.

#### Petite-vue

Dalla documentazione ufficiale di Vue [documentazione](https://vuejs.org/guide/extras/ways-of-using-vue.html#standalone-script), Vue fornisce anche una distribuzione alternativa chiamata petite-vue che è ottimizzata per migliorare progressivamente l'HTML esistente.

Questo è perfetto per il nostro caso d'uso.

Andiamo avanti e creiamo una demo simile utilizzando `petite-vue` come mostrato di seguito:

```html
<!-- 📂 demos/petite-vue.html -->

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Demo mini-island Vue</title>

    <script type="module">
      import "../mini-island.js";
    </script>
  </head>
  <body>
    <h1>Petite-vue</h1>
    <mark>Questo è un contatore petite-vue </mark>

    <p>
      Per impostazione predefinita, questo pulsante non carica alcun Javascript
      e non è idratato.
    </p>

    <p>
      Ridimensiona il tuo browser per soddisfare la query media:
      <code>(max-width: 400px)</code> per idratare l'island
    </p>

    <mini-island client:media="(max-width: 400px)">
      <div id="vue-app" v-scope="{ count: 0 }">
        <button @click="count++">
          <span>⬆️</span>

          <div>
            <strong>Petite-vue</strong>
            <div>
              <span v-html="count">0</span>
              <span>-</span>
              <span>clic</span>
            </div>
          </div>
        </button>
      </div>

      <template data-island>
        <script type="module">
          import { createApp } from "https://unpkg.com/petite-vue@0.4.1/dist/petite-vue.es.js";

          createApp().mount("#vue-app");
        </script>
      </template>
    </mini-island>
  </body>
</html>
```

A parte alcune modifiche, il codice sopra è identico all'API Vue standard.
Ecco come funziona:

- Il markup HTML viene renderizzato non appena la pagina HTML viene caricata e analizzata.
- Questo include il markup del contatore statico all'interno di `mini-island`, cioè

  ```html
  <div id="vue-app" v-scope="{ count: 0 }">
    <button @click="count++">
      <span>⬆️</span>

      <div>
        <strong>Vue</strong>
        <div>
          <span v-html="count">0</span>
          <span>-</span>
          <span>clic</span>
        </div>
      </div>
    </button>
  </div>
  ```

- NB: la differenza significativa nel codice sopra è l'introduzione dell'attributo `v-scope` per contenere la nostra variabile di dati count.
- Tuttavia, il contatore non è idratato a questo punto. Quindi, cliccando sul contatore non aumenterà il conteggio. Questo perché petite-vue non è stato caricato e il pulsante del contatore non è ancora idratato.
- Considera la condizione di caricamento impostata sull'island, cioè `client:media="(max-width: 400px)"`
- Ora, ridimensiona il tuo browser (sfrutta gli strumenti per sviluppatori) a una larghezza inferiore a `400px` per idratare l'island.
- Questo importerà Petite-vue e idraterà il contatore. Ecco il codice responsabile all'interno del template dell'island:

  ```html
  <template data-island>
    <script type="module">
      import { createApp } from "https://unpkg.com/petite-vue@0.4.1/dist/petite-vue.es.js";

      createApp().mount("#vue-app");
    </script>
  </template>
  ```

- Il contatore dovrebbe ora essere idratato; possiamo ora cliccare a nostro piacimento.

#### Preact

Preact è un'alternativa veloce da 3kB a React con la stessa API moderna e può essere utilizzato nel browser senza passaggi di trascrizione.

Andiamo avanti e creiamo una demo simile utilizzando Preact, come mostrato di seguito:

```html
<!-- 📂 demos/preact.html -->

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Demo mini-island Preact</title>

    <script type="module">
      import "../mini-island.js";
    </script>
  </head>

  <body>
    <h1>Preact</h1>
    <p>Questo è un contatore preact</p>

    <p>
      Per impostazione predefinita, questo pulsante non viene renderizzato o
      idratato
    </p>

    <mini-island client:idle>
      <div id="preact-app">
        <mark
          >Il contatore island verrà renderizzato e idratato appena sopra questo
          mark quando il browser è inattivo</mark
        >
      </div>

      <template data-island>
        <script type="module">
          import { h, Component, render } from "https://esm.sh/preact";
          import { useState } from "https://esm.sh/preact/hooks";
          import htm from "https://esm.sh/htm";

          // Inizializza htm con Preact
          const html = htm.bind(h);

          function App(props) {
            const [count, setCount] = useState(0);

            const increment = () =>
              setCount((currentCount) => currentCount + 1);

            return html`<div>
              <button onClick=${() => increment()}>
                <span>⬆️ </span>

                <div>
                  <strong>Preact</strong>
                  <div>
                    <span>${count}</span>
                    <span>-</span>
                    <span>clic</span>
                  </div>
                </div>
              </button>
            </div>`;
          }

          render(html`<${App} />`, document.getElementById("preact-app"));
        </script>
      </template>
    </mini-island>

    <ul>
      <li>Il documento deve essere completamente caricato</li>
      <li>La grande immagine sottostante deve completare il caricamento</li>
    </ul>

    <img
      src="https://raw.githubusercontent.com/ohansemmanuel/larder/main/large_image.jpeg"
      alt="Immagine satellitare grande da 34MB di Effigis."
    />
  </body>
</html>
```

Il codice sopra si comporta diversamente dagli esempi di framework precedenti.

Ecco come funziona:

- Il markup HTML viene renderizzato dopo il caricamento e l'analisi dell'HTML.
- Tuttavia, il contatore non viene renderizzato o idratato. Questo perché `mini-island` ha una condizione di caricamento `client: idle`.
- Il contatore verrà renderizzato e idratato quando il browser è inattivo. Perché questo sia il caso, la grande immagine nel documento deve completare il caricamento.
- Una volta che questo è stato caricato (comprese altre risorse del documento associate), Preact renderizza e idrata il contatore quando il browser è inattivo.
- Il contatore dovrebbe ora essere idratato; possiamo ora cliccare a nostro piacimento.

### Conclusione

Quando si tratta di prestazioni e di decidere quale soluzione di rendering funziona per la tua applicazione, non esiste una soluzione unica per tutte le applicazioni. A seconda dell'applicazione, dobbiamo sempre fare compromessi. Tuttavia, l'architettura delle islands fornisce applicazioni client molto performanti senza sacrificare l'interattività ricca.

L'obiettivo principale di questo capitolo era svelare lo strato percepito di complessità e ridurre le component islands a un'unità fondamentale digeribile con `<mini-island>`.

Ora, porteremo questa conoscenza nell'esplorazione delle component islands in Astro, e (quasi) nulla ti sorprenderà. Questa è la definizione di una comprensione adeguata!

[^1]: Esistono altre tecniche di rendering tra il rendering sul client o sul server.
[^2]: Il tempo al primo byte si riferisce al tempo tra la navigazione al sito e quando vengono ricevuti i primi byte.
[^3]: Il TTI misura la durata necessaria affinché una pagina web raggiunga la completa interattività.
[^4]: Quando un browser visualizza il contenuto iniziale dal DOM, è noto come il primo paint contentful (FCP). Questo è il primo segnale per l'utente che la pagina si sta caricando.
[^5]: Tempo al primo byte (TTFB): il tempo dalla navigazione dell'utente alla pagina fino a quando arriva il primo bit di contenuto.
[^6]: Web components su MDN: [https://developer.mozilla.org/en-US/docs/Web/API/Web_components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)
[^7]: L'intera pagina è caricata quando le risorse dipendenti come fogli di stile, script, iframe e immagini sono state recuperate.
[^8]: Sfrutta window.requestIdleCallback per lo stato di inattività: [https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback)
[^9]: querySelectorAll su MDN: [https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)
[^10]: L'API IntersectionObserver su MDN [https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
[^11]: [https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState](https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState "readyState")
[^12]: [https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback "requestIdleCallback")
