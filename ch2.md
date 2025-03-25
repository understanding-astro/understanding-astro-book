# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Capitolo 2: Componenti Astro Approfonditi

Vai oltre le basi e padroneggia l'entità essenziale di Astro.

## Cosa imparerai

- Cosa significa "zero Javascript" in termini pratici.
- Perché dovremmo considerare di eliminare il sovraccarico del runtime Javascript.
- Comprendere veramente cosa sia un componente Astro.
- Capire il comportamento del markup, degli stili e degli script dei componenti Astro.
- Imparare la potente sintassi dei template di Astro e come differisce da `JSX.`

## Introduzione

Considera il principio di Pareto:

> Il principio di Pareto, noto anche come regola dell'80/20, afferma che il 20% dell'input può influenzare significativamente l'80% del risultato in una determinata situazione o sistema.

<figure>
    <img src="images/ch2/pareto.png" width="50%" alt="Il principio di Pareto illustrato" align="center">
    <figcaption>
      <em>Il principio di Pareto illustrato</em>
    </figcaption>
    <br><br><br>
</figure>

Ora, presta attenzione perché è qui che le cose si fanno interessanti. Quando si lavora con Astro, ho il sospetto che i componenti Astro siano quel magico 20% che produce un enorme 80% di produttività.

Quindi, iniziamo e padroneggiamo questi componenti Astro, che ne dici?

## La spina dorsale di Astro

Al momento della scrittura, considera la definizione di componenti Astro dai documenti ufficiali:

> I componenti Astro sono i blocchi di base di qualsiasi progetto Astro. Sono componenti di templating solo HTML senza runtime lato client.

La prima parte della frase è chiara come la luce del giorno: _I componenti Astro sono i blocchi di base di qualsiasi progetto Astro._

<figure>
    <img src="images/ch2/building-blocks.png" width="70%" alt="Blocchi di Tetris" align="center">
    <figcaption><em>Come un divertente gioco di Tetris, i componenti Astro sono come costruiamo applicazioni Astro.</em></figcaption>
    <br><br><br>
</figure>

La seconda parte della frase lascia spazio all'interpretazione o all'ambiguità: _sono componenti di templating solo HTML senza runtime lato client._

Tuttavia, in questa frase risiede il cuore pulsante dei componenti Astro.

Esploriamo questo in termini pratici.

### La fatica del runtime Javascript

Per apprezzare veramente i componenti Astro, dobbiamo rivolgerci ai nostri componenti del framework dell'interfaccia utente "standard", ad esempio quelli forniti da `React` o `Vue`.

La tua familiarità con questi framework non importa. Spiegherò i seguenti passaggi nel modo più chiaro possibile. Quindi fidati di me e segui.

Innanzitutto, crea un nuovo progetto React chiamato `test-react-app` con il seguente comando terminale:

```bash
npx create-react-app test-react-app
```

Questo utilizza l'utilità [create-react-app](https://create-react-app.dev/).

<figure>
    <img src="images/ch2/CleanShot%202023-04-28%20at%2012.28.51@2x.png" width="70%" alt="Creazione di un nuovo progetto React dal terminale." align="center">
    <figcaption><em>Creazione di un nuovo progetto React dal terminale.</em></figcaption>
    <br><br><br>
</figure>

Questo creerà una nuova app React nella directory `test-react-app`.

Ora cambia la directory corrente, installa le dipendenze e avvia l'applicazione React con il seguente comando:

```bash
cd test-react-app && npm install && npm run start
```

<figure>
    <img src="images/ch2/CleanShot%202023-04-28%20at%2012.30.17@2x.png" width="70%" alt="Avvio dell'applicazione di test React." align="center">
    <figcaption><em>Avvio dell'applicazione di test React.</em></figcaption>
    <br><br><br>
</figure>

Questo avvierà un'applicazione React banale su `http://localhost:3000/` o qualsiasi altra porta locale disponibile.

<figure>
    <img src="images/ch2/CleanShot%202023-04-28%20at%2012.31.38@2x.png" width="70%" alt="L'applicazione di test React in esecuzione nel browser." align="center">
    <figcaption><em>L'applicazione di test React in esecuzione nel browser.</em></figcaption>
    <br><br><br>
</figure>

Questa è un'applicazione React artificiosa. Rende paragrafi di testo, il logo React e l'applicazione non ha cambiamenti significativi dello stato dell'interfaccia utente o logica complessa.

Ora, impacchettiamo questa applicazione per la produzione.

Ferma il server locale in esecuzione e costruisci l'applicazione con il seguente comando:

```js
npm run build
```

<figure>
    <img src="images/ch2/CleanShot%202023-04-28%20at%2012.34.26@2x.png" width="70%" alt="Costruzione dell'applicazione di test React per la produzione." align="center">
    <figcaption><em>Costruzione dell'applicazione di test React per la produzione.</em></figcaption>
    <br><br><br>
</figure>

Diamo un'occhiata all'output della build.

Apri la directory `test-react-app` nel tuo editor di codice preferito e osserva il file `build/index.html`. Questo file radice verrà servito al browser quando l'applicazione React verrà visitata.

Srotola il file minificato:

```html
<!-- 📂 build/index.html -->

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="/favicon.ico" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Sito web creato utilizzando create-react-app"
    />
    <link rel="apple-touch-icon" href="/logo192.png" />
    <link rel="manifest" href="/manifest.json" />
    <title>React App</title>
    <script defer="defer" src="/static/js/main.3b5961bb.js"></script>
    <link href="/static/css/main.073c9b0a.css" rel="stylesheet" />
  </head>
  <body>
    <noscript>Devi abilitare JavaScript per eseguire questa app.</noscript>
    <div id="root"></div>
  </body>
</html>
```

Questo è un file HTML standard. Tuttavia, ciò che è degno di nota nel suo contenuto è il seguente:

```html
<!-- 📂 build/index.html -->
...
<script defer="defer" src="/static/js/main.3b5961bb.js"></script>
<link href="/static/css/main.073c9b0a.css" rel="stylesheet" />
...

<div id="root"></div>
...
```

Il documento rende un nodo `<div id="root"></div>` e gli asset `JS` e `CSS` impacchettati sono collegati nell'`<head>`.

Vedi l'attributo `defer` sul `<script>`?

Con l'attributo `defer`, lo script verrà scaricato in parallelo mentre la pagina viene analizzata e verrà eseguito dopo che la pagina è stata analizzata.

Per implicazione, questa pagina rende un `<div>` vuoto all'inizio fino a quando il Javascript non viene analizzato.

Bene, non facciamoci prendere dal panico. Invece, esploriamo il Javascript a cui si fa riferimento qui. Innanzitutto, guarda l'asset Javascript impacchettato in `build/static/js/main...js`.

Se srotoliamo il file minificato, dovremmo avere un file che è poco meno di `9500` righe di Javascript!

<figure>
    <img src="images/ch2/CleanShot%202023-04-28%20at%2012.46.05@2x.png" width="70%" alt="Srotolamento dell'asset Javascript minificato per l'applicazione React banale." align="center">
    <figcaption><em>Srotolamento dell'asset Javascript minificato per l'applicazione React banale.</em></figcaption>
    <br><br><br>
</figure>

Aspetta... cosa?! Per un'applicazione così banale?! 😱

Oh sì!

Ho considerato di aggiungere un meme divertente qui, ma non allontaniamoci dall'importanza del punto.

Spiegare cosa succede all'interno di queste `9000+` righe di Javascript è al di là dello scopo di questo libro. Tuttavia, ciò che abbiamo nel file è una funzione immediatamente invocata (IIFE) con tutto il suo contenuto eseguito.

```js
// 📂 build/static/js/main...js
!(function () {
  // ... righe di codice qui
})();
```

Certamente non abbiamo scritto le `9000+` righe di codice nel bundle `main`. No! La maggior parte di ciò è il runtime React necessario per far funzionare la nostra applicazione React nel modo in cui React è costruito: stato, props, hooks, virtual DOM e tutte le belle astrazioni che React fornisce.

### Eliminare il runtime

A differenza della maggior parte dei framework Javascript, Astro promuove zero Javascript per impostazione predefinita. Ciò significa nessun sovraccarico del runtime Javascript, ad esempio, come nell'applicazione React precedente.

Quindi, ho fatto ciò che farebbe qualsiasi investigatore competente: ho ricostruito la scena del crimine.

Per fare ciò, ho costruito la stessa applicazione starter React utilizzando Astro.

Usa il seguente comando per creare il progetto:

```js
npm create astro@latest -- --template ohansemmanuel/astrojs-ditch-the-runtime-react --yes
```

Utilizziamo lo stesso comando `create astro` per creare un nuovo progetto. La differenza qui è l'argomento `--template` che punta a `ohansemmanuel/astrojs-ditch-the-runtime-react` e l'argomento `--yes` per saltare tutti i prompt e accettare i valori predefiniti.

<figure>
    <img src="images/ch2/CleanShot%202023-05-09%20at%2007.40.44.png" width="70%" alt="Creazione di un nuovo progetto Astro con un template." align="center">
    <figcaption><em>Creazione di un nuovo progetto Astro con un template.</em></figcaption>
    <br><br><br>
</figure>

Scegli la directory del progetto, quindi avvia l'applicazione tramite:

```js
npm run start
```

<figure>
    <img src="images/ch2/CleanShot%202023-01-14%20at%2009.31.23@2x.png" width="70%" alt="Il nuovo progetto Astro in esecuzione su localhost." align="center">
    <figcaption><em>Il nuovo progetto Astro in esecuzione su localhost.</em></figcaption>
    <br><br><br>
</figure>

Nota che l'applicazione è simile all'applicazione starter React che abbiamo esplorato in precedenza.

Ora andiamo avanti e costruiamo questa applicazione per la produzione con il seguente comando:

```js
npm run build
```

Questo costruirà l'applicazione Astro e genererà statici nella directory `dist/`.

Esplora l'output della build e trova i file principali `HTML`, `CSS` e Immagine in `dist/assets`.

<figure>
    <img src="images/ch2/CleanShot%202023-04-28%20at%2013.04.29@2x.png" width="70%" alt="L'output della build del progetto Astro." align="center">
    <figcaption><em>L'output della build del progetto Astro.</em></figcaption>
    <br><br><br>
</figure>

Guarda da vicino e ti renderai conto che non c'è nessun output di build Javascript!! Invece, abbiamo il file `index.html`, associando asset `CSS` e immagine.

Per lo stesso risultato, abbiamo eliminato le 9000+ righe di Javascript richieste dall'esempio React.

Questo è ciò che si intende per **zero Javascript per impostazione predefinita.** Questo è il presupposto di Astro!

Non sto sostenendo che tu non debba usare React o il tuo framework preferito. Tuttavia, questo esempio ti aiuta a capire il presupposto di Astro, cioè eliminare la necessità di avere un runtime lato client **se non ne hai bisogno.**

La verità entusiasmante è che non abbiamo bisogno del sovraccarico del runtime Javascript per molte applicazioni, come i siti web basati sui contenuti! Quindi eliminalo a favore di Astro.

## Cos'è un componente Astro?

Prima di definire i componenti Astro, consideriamo una domanda più generica. In termini semplici, cos'è un sito web?

La mia risposta semplice sarebbe: un sito web è un insieme di pagine `HTML` correlate sotto un unico dominio.

<figure>
    <img src="images/ch2/2.png" width="70%" alt="Un sito web multi pagina." align="center">
    <figcaption><em>Un sito web multi pagina.</em></figcaption>
    <br><br><br>
</figure>

Ora, con un'applicazione a pagina singola, la mia definizione dovrebbe essere aggiornata. Questo perché un sito web a pagina singola ora consiste in una singola pagina `HTML` con il routing gestito tramite Javascript lato client.

Indipendentemente dal tipo di sito web, c'è un denominatore comune: il browser rende una o più pagine `HTML`.

Quindi, inizieremo la nostra discussione esplorando la pagina `HTML` di base mostrata di seguito:

```js
<!DOCTYPE html>
<html lang="en-GB">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width" />
    <title>HTML 101</title>

    <style>
      p {
        color: red;
      }
    </style>

    <script>
      console.log('Hello world');
    </script>
  </head>
  <body>
    <p>Hello World</p>
  </body>
</html>
```

Non vinceremo premi di design con questa pagina, ma è sufficiente per i nostri scopi di apprendimento.

Nell'`HTML` sopra, nota come abbiamo prodotto un paragrafo con il testo `Hello world`, lo abbiamo stilizzato con del `CSS` e abbiamo registrato un messaggio nella console utilizzando `Javascript`.

<figure>
    <img src="images/ch2/CleanShot%202023-02-02%20at%2006.19.40.png" width="70%" alt="La pagina HTML di base." align="center">
    <figcaption><em>La pagina HTML di base.</em></figcaption>
    <br><br><br>
</figure>

In questo file apparentemente semplice, abbiamo combinato `style`, `script` e `markup` - i tre componenti principali di qualsiasi applicazione web.

I componenti Astro sono identici ai file HTML, portandoci alla nostra prima definizione di un componente Astro.

### Un componente astro è un file .astro in grado di rendere qualsiasi HTML valido

Un componente astro è un documento con un'estensione di file `.astro`, ad esempio `file.astro` o `anotherFile.astro`, in grado di rendere contenuti HTML validi.

Iniziamo un progetto `hello-astro` essenziale per esplorare questa affermazione. Questa volta, non utilizzeremo l'utilità `create astro`. Invece, installeremo manualmente Astro.

Crea una directory vuota e naviga al suo interno:

```bash
mkdir hello-astro
cd hello-astro
```

Esegui il seguente comando per avviare il nuovo progetto:

```js
npm init --yes
```

Il flag `--yes` utilizzerà tutti i valori predefiniti, saltando i prompt.

Ora installa `astro`:

```js
npm install astro
```

Crea una pagina astro vuota nel progetto in `src/pages/index.astro`.

Questo file deve trovarsi nella directory `src/pages` poiché le pagine sono il punto di ingresso per un progetto Astro.

Ora dovremmo avere una struttura del progetto simile alla seguente:

<figure>
    <img src="images/ch2/CleanShot%202023-02-02%20at%2007.30.52.png" width="70%" alt="La struttura del progetto hello-astro." align="center">
    <figcaption><em>La struttura del progetto hello-astro.</em></figcaption>
    <br><br><br>
</figure>

A questo punto, vai avanti e incolla il frammento di `HTML` iniziale nel componente `index.astro` come segue:

```html
<!-- 📂 src/pages/index.astro -->
<!DOCTYPE html>
<html lang="en-GB">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width" />
    <title>HTML 101</title>

    <style>
      p {
        color: red;
      }
    </style>

    <script>
      console.log("Hello world");
    </script>
  </head>
  <body>
    <p>Hello World</p>
  </body>
</html>
```

Quindi avvia l'applicazione con il comando:

```html
npx astro dev
```

<figure>
    <img src="images/ch2/CleanShot%202023-02-04%20at%2007.09.03.png" width="70%" alt="L'applicazione hello astro." align="center">
    <figcaption><em>L'applicazione hello astro.</em></figcaption>
    <br><br><br>
</figure>

Abbiamo ottenuto `Hello World` in rosso! `index.astro` rende con successo il contenuto `HTML` alla pagina `index` della nostra applicazione web.

L'HTML valido è quindi astro valido.

Se conosci HTML, conosci già un po' di Astro.

La familiarità con HTML rende Astro accessibile. Tuttavia, i componenti Astro sarebbero inutili se fossero equivalenti alle pagine HTML. Costruire una nuova libreria (Astro) identica a HTML sarebbe uno spreco di risorse. Beh, a parte il logo Astro elegante, che è una vittoria.

Fortunatamente, la sintassi dei componenti Astro fornisce funzionalità attese da una libreria frontend moderna, rendendola **un superset di HTML**.

Questo ci porta alla nostra seconda definizione.

### I componenti Astro possono essere composti per creare pagine complesse

I file HTML standard non possono essere composti. Non possiamo importare file HTML in un altro file HTML. Sarebbe invalido. [^1]

Tuttavia, la composibilità è fondamentale per strutturare interfacce utente complesse.

I componenti Astro sono componibili, il che li rende altamente flessibili e riutilizzabili.

<figure>
    <img src="images/ch2/c.png" width="70%" alt="La relazione tra componenti genitore e figlio." align="center">
    <figcaption><em>La relazione tra componenti genitore e figlio.</em></figcaption>
    <br><br><br>
</figure>

Il seguente pseudocodice sarebbe una rappresentazione valida dei componenti genitore-figlio:

```html
<AstroComponent>
  <!-- rendi i componenti figli qui -->
  <ChildAstroComponent />
  <ChildAstroComponent />
  <ChildAstroComponent />
</AstroComponent>
```

Il modello mentale semplificato per costruire siti web classici implica mettere insieme un gruppo di pagine HTML per creare un sito web.

Astro si basa sullo stesso modello mentale.

Quindi, essenzialmente, un sito web Astro è composto da pagine che alla fine vengono compilate in `HTML`.

<figure>
    <img src="images/ch2/c-1.png" width="70%" alt="Un sito web composto da pagine Astro." align="center">
    <figcaption><em>Un sito web composto da pagine Astro.</em></figcaption>
    <br><br><br>
</figure>

Poiché le pagine Astro sono solo componenti Astro trovati nella directory `src/pages` del nostro progetto Astro, possono anche comporre altri componenti Astro.

Proviamo.

Considera la pagina iniziale `index.astro` mostrata di seguito:

```html
<!-- 📂src/pages/index.astro -->

<!DOCTYPE html>
<html lang="en-GB">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width" />
    <title>HTML 101</title>

    <style>
      p {
        color: red;
      }
    </style>

    <script>
      console.log("Hello world");
    </script>
  </head>
  <body>
    <p>Hello World</p>
  </body>
</html>
```

Concettualmente, potremmo comporre il componente `index.astro` da due componenti più piccoli: `Head` e `Body`.

<figure>
    <img src="images/ch2/c-2.png" width="70%" alt="Composizione della pagina index dai componenti Head e Body." align="center">
    <figcaption><em>Composizione della pagina index dai componenti Head e Body.</em></figcaption>
    <br><br><br>
</figure>

Ecco come:

```js
<!-- 📂 src/pages/index.astro -->
---
import Body from "../components/Body.astro";
import Head from "../components/Head.astro";
---

<!DOCTYPE html>
<html lang="en-GB">
  <Head />
  <Body />
</html>

```

- I componenti figli sono importati all'interno di una recinzione di codice `---`
- I componenti figli sono resi all'interno del template del componente, cioè `<Head />` e `<Body />` - simile ai tag `HTML` autochiudenti.

Dove `Body` e `Head` sono i seguenti:

```js
// 📂 src/components/Body.astro
<body>
  <p>Hello World</p>
</body>
```

```js
// 📂 src/components/Head.astro
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width" />
  <title>HTML 101</title>

  <style>
    p {
      color: red;
    }
  </style>

  <script>
    console.log("Hello world");
  </script>
</head>
```

Nota come `Head` e `Body` rappresentano blocchi di costruzione `HTML` "parziali".

Il livello di composizione da cui costruiamo le nostre pagine dipende interamente da noi. Ad esempio, potremmo ulteriormente suddividere il componente `Head` in parti più piccole.

Consideriamo l'introduzione di componenti isolati per gli elementi `meta`, `title`, `style` e script.

<figure>
    <img src="images/ch2/c-3.png" width="70%" alt="Composizione del componente Head da altri componenti più piccoli." align="center">
    <figcaption><em>Composizione del componente Head da altri componenti più piccoli.</em></figcaption>
    <br><br><br>
</figure>

```js
// 📂 src/components/Head.astro
---
import Meta from "./Meta.astro";
import Title from "./Title.astro";
import Style from "./Style.astro";
import Script from "./Script.astro";
---

<head>
  <Meta />
  <Title />
  <Style />
  <Script />
</head>
```

La pagina `index` compone ancora gli stessi componenti di alto livello, cioè `Head` e `Body`. Tuttavia, `Head` ora contiene ancora più componenti.

Questo è il livello di composizione disponibile per noi con molte librerie frontend moderne. Tuttavia, per prevenire bug indesiderati, ci sono alcuni comportamenti essenziali da conoscere quando si compongono componenti in Astro.

#### 1. Gli stili sono locali per impostazione predefinita

È fondamentale distinguere come si comporta Astro quando si compongono componenti con stili.

Ad esempio, avevamo un paragrafo rosso quando abbiamo iniziato con tutto il contenuto `HTML` in `index.astro`.

Ora abbiamo perso lo stile del paragrafo dopo la nostra composizione.

<figure>
    <img src="images/ch2/CleanShot%202023-02-04%20at%2013.04.36.png" width="70%" alt="Lo stile del paragrafo rosso perso dopo la composizione." align="center">
    <figcaption><em>Lo stile del paragrafo rosso perso dopo la composizione.</em></figcaption>
    <br><br><br>
</figure>

Cosa è andato storto?

Per capire questo, dobbiamo determinare dove si trova lo stile nella composizione del componente.

<figure>
    <img src="images/ch2/c-4.png" width="70%" alt="Gli stili nei componenti Astro sono locali per impostazione predefinita e non si propagano." align="center">
    <figcaption><em>Gli stili nei componenti Astro sono locali per impostazione predefinita e non si propagano.</em></figcaption>
    <br><br><br>
</figure>

Abbiamo lo stile definito nel componente `Head.astro` e ci aspettiamo che influenzi il `<p>` nel componente `Body.astro`.

Questo non funziona.

Questo perché, con i componenti Astro, gli stili sono locali per impostazione predefinita. Ciò significa che lo `<style>` in `Head.astro` influisce solo sugli elementi definiti nel componente `Head.astro`.

Poiché il `<p>Hello world</p>` vive in un componente separato, gli stili non si propagano mai.

#### 2. L'elemento HTML sarà sempre presente

L'elemento `<html>` rappresenta l'elemento di livello superiore di un documento HTML. È spesso chiamato l'elemento radice; altri elementi devono essere discendenti.

La nostra attuale composizione della pagina `index.astro` sembra così:

```js
// 📂 src/components/index.astro
---
import Body from "../components/Body.astro";
import Head from "../components/Head.astro";
---

<!DOCTYPE html>
<html lang="en-GB">
  <Head />
  <Body />
</html>
```

Ogni componente figlio è ospitato in `Head` e `Body` e reso all'interno dell'elemento radice `html`.

Tuttavia, cosa succede se rimuoviamo questo elemento (e il `DOCTYPE` associato come visto di seguito:

```js
// src/components/index.astro
---
import Body from "../components/Body.astro";
import Head from "../components/Head.astro";
---

<Head />
<Body />
```

La pagina `HTML` verrà resa con un valore predefinito ragionevole:

```html
<!-- Wrapper HTML predefinito fornito -->
<!DOCTYPE html>
<html>
  <!-- Ogni altro componente reso qui -->
</html>
```

<figure>
    <img src="images/ch2/CleanShot%202023-01-17%20at%2006.40.58@2x.png" width="70%" alt="La pagina resa con un valore predefinito ragionevole." align="center">
    <figcaption><em>La pagina resa con un valore predefinito ragionevole.</em></figcaption>
    <br><br><br>
</figure>

Sapevi che secondo gli standard HTML, l'uso di `<html>` è facoltativo? Ciò significa che anche senza di esso, il browser può ancora rendere la pagina con un valore predefinito adatto. I browser possono persino rendere pagine HTML non valide! Detto questo, l'impostazione predefinita di Astro ti consente di creare template anche per HTML non valido. Quindi, fai attenzione.

Per motivi di accessibilità, includi un elemento `<html>`. Questo è rilevante per fornire l'attributo `lang` per la pagina web. Ancora una volta, questo è utile per le tecnologie di lettura dello schermo.

#### 3. Gli stili e gli script vengono sollevati

Gli elementi `<script>` e `<style>` della nostra pagina esistono nei componenti `Script` e `Style` associati.

<figure>
    <img src="images/ch2/c-5.png" width="70%" alt="I componenti figli Style e Script." align="center">
    <figcaption><em>I componenti figli Style e Script.</em></figcaption>
    <br><br><br>
</figure>

Questi componenti figli sono anche resi esattamente all'interno del componente `Head`, e alla fine, abbiamo un markup con `<style>` e `<script>` in `<head>`.

```html
<head>
  <style> ... </style>
  <script> ... </script>
</head/>
```

Come accennato in precedenza, l'`HTML` è piuttosto indulgente e tenterà persino di rendere il markup HTML non valido. Tuttavia, l'elemento `<style>` deve essere incluso nell'`<head>` di un documento `HTML`.

Proviamo a infrangere questa regola.

Cambia `index.astro` per avere `Style` e `Script` come componenti fratelli adiacenti a `Head`:

```js
---
import Body from "../components/Body.astro";
import Head from "../components/Head.astro";
import Style from "../components/Style.astro";
import Script from "../components/Script.astro";
---

<Head />
<Body />
<Style />
<Script />
```

Invece di rendere `Style` e `Script` all'interno dell'`<head>` del documento, li abbiamo posizionati adiacenti agli elementi `<head>` e `<body>`.

Dalla composizione sopra, potresti aspettarti un markup di rendering simile al seguente:

```js
<head> ... <head>
<body> .... </body>
<style> ... </style>
<script> ... </script>
```

Tuttavia, ispeziona la pagina Astro resa e troverai gli elementi `style` e `script` ancora posizionati all'interno dell'`<head>` del documento.

<figure>
    <img src="images/ch2/CleanShot%202023-02-04%20at%2013.50.39.png" width="70%" alt="Gli elementi script e style sollevati." align="center">
    <figcaption><em>Gli elementi script e style sollevati.</em></figcaption>
    <br><br><br>
</figure>

Questo perché in Astro, possiamo liberamente utilizzare gli elementi `<style>` e `<script>` all'interno dei nostri componenti, e verranno sollevati all'`<head>` del documento reso. Questo indipendentemente dalla composizione del componente.

<figure>
    <img src="images/ch2/c-6.png" width="70%" alt="<style> e <script> vengono sollevati all'head della nostra pagina." align="center">
    <figcaption><em>style e script vengono sollevati all'head della nostra pagina.</em></figcaption>
    <br><br><br>
</figure>

Come impareremo più avanti, c'è un'eccezione a questo comportamento con gli script inline.

#### 4. L'elemento \<head\> e i suoi figli non verranno sollevati

Vedendo come gli elementi `<style>` e `<script>` vengono sollevati, potresti essere tentato di utilizzare un elemento `<head>` in modo errato nella composizione del tuo componente.

Tuttavia, nota che l'elemento `<head>` e i suoi figli non verranno sollevati, cioè non verrà spostato in cima alla pagina o unito a un `<head>` esistente.

Aggiungiamo un nuovo elemento `<head>` adiacente:

```js
// 📂 src/components/index.astro
---
import Body from "../components/Body.astro";
import Head from "../components/Head.astro";
import Style from "../components/Style.astro";
import Script from "../components/Script.astro";
---

<Head />
<Body />
<Style />
<Script />
<head>
  <meta property="og:type" content="article" />
</head>
```

Aggiungere un nuovo elemento `<head>` in fondo alla pagina è una composizione sciocca. Tuttavia, i browser sono indulgenti con il markup `HTML` errato, quindi in questo caso, l'elemento `<head>` extra viene ignorato e il suo contenuto viene reso all'interno dell'elemento `<body>` della pagina.

<figure>
    <img src="images/ch2/CleanShot%202023-01-17%20at%2007.50.01@2x.png" width="70%" alt="Il browser cerca di dare un senso alla composizione errata." align="center">
    <figcaption><em>Il browser cerca di dare un senso alla composizione errata.</em></figcaption>
    <br><br><br>
</figure>

Tieni sempre gli elementi della pagina `<head>` in un componente layout per prevenire comportamenti indesiderati. Questo è una pratica consigliata.

### I componenti Astro possono sfruttare una potente sintassi di templating

Il templating[^2] è al cuore della maggior parte delle librerie frontend amate. Pensa a React e JSX o Vue e i template di Vue.

Astro non è diverso.

Astro fornisce un potente templating dividendo un componente in due parti principali: lo script del componente e le sezioni del template del componente.

![La composizione di un componente Astro](images/ch2/c-7.png width=230)

È importante notare che tecnicamente, un componente Astro è ancora valido con una o nessuna delle sezioni presenti, cioè un componente Astro vuoto (ma valido) non avrà nessuna di queste sezioni.

#### Script del componente

La sezione dello script del componente è identificata con una recinzione di codice `(---)`.

```js
---
  // Questa è la sezione dello script del componente
---
```

Tipicamente, la sezione dello script del componente è dove scriviamo il codice Javascript che dobbiamo fare riferimento all'interno del nostro template.

<figure>
    <img src="images/ch2/c-8.png" width="70%" alt="Sfruttare i valori dalla sezione dello script del componente nel template del componente." align="center">
    <figcaption><em>Sfruttare i valori dalla sezione dello script del componente nel template del componente.</em></figcaption>
    <br><br><br>
</figure>

Ricorda che quando il nostro componente Astro viene eventualmente compilato, le espressioni Javascript nella sezione dello script vengono valutate al momento della build. Pertanto, i valori Javascript vengono utilizzati per generare le pagine `HTML` finali una volta.

La sezione dello script del componente non è il posto per il codice Javascript dinamico e interattivo.

Detto questo, ci sono tre azioni principali che eseguiremo nella sezione dello script del componente.

Diamo un'occhiata a queste.

##### 1. Creare o fare riferimento a variabili

Potremmo dover creare variabili per vari motivi, ad esempio, per mantenere il nostro markup DRY (don't repeat yourself). Inoltre, la sezione dello script del componente supporta il codice Javascript e Typescript standard. Pertanto, creare o fare riferimento a variabili funziona come ci aspetteremmo.

```js
---
// Javascript
const newVariable = "Questa è una nuova variabile"
// Typescript
let newVar: string = "Questa è una nuova var";
newVar = 9;
---
```

Se l'IDE è configurato per Typescript, otterremo un avviso all'interno dell'editor quando proviamo a riassegnare la variabile `newVar` a un numero:

```js
Type 'number' is not assignable to type 'string'.
```

Typescript è supportato nella sezione dello script del componente per impostazione predefinita.

I componenti sono anche in grado di ricevere props. I props sono attributi simili a HTML passati quando rendiamo un componente; ad esempio, ecco un prop name passato a un componente `MyAstroComponent`:

```js
<MyAstroComponent name="Emmanuel" />
```

All'interno della sezione dello script del componente, i props passati a un componente possono essere referenziati sul globale `Astro.props` come mostrato di seguito:

```js
<!-- 📂 MyAstroComponent.astro -->
---
const { name } = Astro.props
---
```

Poiché Typescript è valido all'interno della sezione dello script del componente, possiamo anche digitare un prop del componente.

Per fornire i tipi di prop, vai avanti e definisci un'interfaccia `Props` o un alias di tipo nella sezione dello script del componente:

```js
---
// ✅ Questo è valido
type Props = {
  name: string
}
---
```

```js
---
// ✅ Questo è altrettanto valido
interface Props {
  name: string
}
---
```

Astro rileverà automaticamente il tipo `Props` definito e fornirà avvisi/errori di tipo relativi all'uso errato dei props del componente.

##### 2. Gestire le importazioni

All'inizio della maggior parte dei moduli Javascript ci sono le importazioni. I componenti Astro non sono diversi.

Comporre più componenti Astro per costruire pagine complesse significa tipicamente importare altri componenti o sfruttare i moduli necessari per far funzionare la nostra pagina come previsto.

Out of the box, Astro supporta una vasta gamma di tipi di file, ovvero:

- Componenti Astro (`.astro`)
- Markdown (`.md`, `.markdown`, ecc.)
- JavaScript (`.js`, `.mjs`)
- TypeScript (`.ts`, `.tsx`)
- Pacchetti NPM
- JSON (`.json`)
- JSX (`.jsx`, `.tsx`)
- CSS (`.css`)
- Moduli CSS (`.module.css`)
- Immagini e asset (`.svg`, `.jpg`, `.png`, ecc.)

Sono molti i tipi di file supportati nativamente! Ecco alcuni esempi di dichiarazioni di importazione:

```js
// Astro
import Book from "./book.astro";

// Javascript
import { getUnderstandingAstro } from "./book.js";

// Typescript
import { getUser } from "./book";
import type { UserType } from "./book";

// Pacchetto NPM
import { v4 as uuidv4 } from "uuid";

// carica JSON tramite esportazione predefinita
import json from "./data.json";

// carica e inietta lo stile nella pagina
import "./style.css";

// moduli css
import styles from "./style.module.css";

// altri asset
import imgReference from "./image.png";
import svgReference from "./image.svg";
import txtReference from "./words.txt";
```

Il punto importante da notare qui è che, a parte i file Typescript e i pacchetti NPM, dobbiamo tipicamente aggiungere l'estensione del file alla dichiarazione di importazione Astro, ad esempio:

```js
// ✅ fai così
import Book from "./book.astro";

// ❌ non così
import Book from "./book";
```

Astro supporta anche l'importazione di componenti da altri framework UI come React, Vue, Svelte, ecc. Un esempio di importazione per un componente React sarebbe simile a questo:

```js
import { Header } from "./Header.jsx";
// se l'estensione del file è .tsx
import { Header } from "./Header";
```

Esploreremo questi in un capitolo successivo.

È altrettanto importante notare che possiamo importare qualsiasi asset dalla directory `public`. Tuttavia, nota che gli asset nella directory `public` rimarranno intatti da Astro, cioè verranno copiati così come sono nella build finale senza elaborazione, ad esempio, minificazione.

```js
// immagine in public/img-public.png
import imageRef from "/img-public.png";
```

Come pratica migliore, preferisci posizionare le immagini all'interno della directory `src` in modo che Astro possa trasformarle, ottimizzarle e impacchettarle dove possibile. L'eccezione sono le immagini nei file markdown (`.md`).

Le immagini all'interno di `src` non funzioneranno nei file markdown, quindi usa la directory `public` o un URL `src` remoto come mostrato di seguito:

```md
// my-nice-blog.md

![Una meravigliosa foto di un gatto](/photo-in-public-dir.png)
![Un'altra foto di un gatto](https://www.photos.com/this-is-a-cat.png)
```

##### 3. Recuperare dati

I componenti Astro possono utilizzare la funzione globale `fetch` per stabilire richieste HTTP a API remote dalla sezione dello script del componente. I dati recuperati possono successivamente essere accessibili all'interno del template del componente.

```js
---
{/** Generatore di utenti casuali **/}
const URL = "https://random-data-api.com/api/users/random_user?size=1"
const response = await fetch(URL)
const data = await response.json()
---

// Usa i dati nel template
<pre>{JSON.stringify(data, null, 2)}</pre>

```

La chiamata API verrà effettuata solo una volta per i siti Astro generati staticamente per costruire la pagina `HTML`.

Tuttavia, durante lo sviluppo locale, le richieste API nella sezione dello script del componente vengono recuperate ogni volta che si aggiorna la pagina. Questo è solo un comportamento di sviluppo. Nel nostro esempio, otterremo un nuovo utente casuale a ogni aggiornamento della pagina.

Esegui la build di produzione con `npm run build` e visualizza in anteprima l'applicazione di produzione con `npm run preview` per vedere il comportamento standard in azione. Avremo un singolo utente a ogni aggiornamento della pagina, cioè l'utente recuperato al momento della build.

#### Template del componente

Le variabili create, le importazioni effettuate e i dati recuperati nella sezione dello script del componente esistono principalmente per un motivo: essere consumati nel template del componente[^3].

![Consumare variabili nella sezione del template del componente](images/ch2/d.png width=300)

Se i componenti Astro vengono eventualmente costruiti in `HTML`, la sezione del template definisce il markup della pagina `HTML` detta. Tuttavia, la sezione del template del componente ci consente di farlo in modo dinamico, cioè sfruttando la potenza delle espressioni Javascript.

Esploriamo alcune delle azioni che probabilmente eseguiremo all'interno del template del componente di un componente Astro.

##### Consumare variabili

Per consumare una variabile, avvolgi il nome della variabile tra parentesi graffe come mostrato di seguito:

```js
---
const book = "Understanding AstroJS";
---

<h1>{book}</h1> // Rende <h1>Understanding AstroJS</h1>
```

##### Creare attributi dinamici

Creare un attributo dinamico è simile a consumare una variabile. Usa la variabile tra parentesi graffe per passare attributi sia agli elementi HTML che ai componenti:

```js
---
const { author } = Astro.props;
const book = "Understanding AstroJS";
---

<h1 data-name={book}>Un nuovo libro</h1>
// Rende <h1 data-name="Understanding AstroJS">Un nuovo libro</h1>
```

##### HTML dinamico

L'HTML dinamico è piuttosto utile poiché occasionalmente non vorremo ripeterci. Ad esempio, considera come potremmo creare elenchi dinamici come mostrato di seguito:

```js
---
const technologies = ['Javascript', 'Typescript', 'NodeJS']
---
// Crea dinamicamente un elenco di elementi da technologies
<ul>
  {items.map((item) => <li>{item}</li>)}
</ul>
```

Oppure potremmo trovarci nella necessità di rendering condizionale. Per farlo, sfrutta gli operatori logici e le espressioni ternarie come mostrato di seguito:

```js
---
const showCallToAction = true;
---

// Questo renderà <button>Buy now</button>
{showCallToAction && <button>Buy now</button>}

// In alternativa, rappresenta questo con un ternario per fornire un fallback
{showCallToAction ?  <button>Buy now</button> : <p>Continue
 shopping</p>}
```

Questo renderà `<button>Buy now</button>` quando `showCallToAction` è vero e `<p>Continue shopping</p>` altrimenti.

##### Tag dinamici

Meno comunemente usati, i tag dinamici possono comunque essere utili in determinate situazioni, come la costruzione di componenti polimorfici. A seconda dell'input del prop del consumatore, questi componenti possono rendere vari nodi di elementi. Un esempio è il componente `Text.astro` che può rendere qualsiasi elemento passato ad esso:

```js
// utilizzo
<Text as="h1" />
<Text as="div" />
```

In entrambi i casi, vogliamo rendere lo stesso componente con diversi nodi di elementi HTML sottostanti, cioè `h1` e `div`.

Possiamo gestirlo in modo dinamico, come mostrato di seguito:

```js
<!-- 📂 Text.astro -->
---
const { as: As = "h1" } = Astro.props;
---

<As>Contenuto del testo</As>
```

All'interno della sezione dello script del componente, deconstruiamo il prop `as` e lo rinominiamo in una variabile con la prima lettera maiuscola `As`. Questo è importante poiché i nomi delle variabili per un componente reso dinamicamente devono essere con la prima lettera maiuscola, cioè:

```js
// ✅ Fai così
<As>Contenuto del testo</As>

// ❌ non così
<as>Contenuto del testo</as>
```

Se passiamo una variabile con la prima lettera minuscola, Astro tenterà di rendere il nome della variabile come un tag `HTML` letterale. Nel nostro esempio, `<as>Contenuto del testo</as>` e non l'elemento dinamico `<h1>Contenuto del testo</h1>` o `<div>Contenuto del testo</div>`.

##### Rivisitare gli Slot

Se vuoi aggiungere facilmente contenuti HTML esterni al tuo template del componente, l'elemento `<slot />` è il tuo amico! Qualsiasi elemento figlio che includi verrà automaticamente reso in uno `<slot />` del componente.

<figure>
    <img src="images/ch2/slot.png" width="70%" alt="Spazi bianchi extra negli sfondi di testo colorati." align="center">
    <figcaption><em>Utilizzo dell'elemento <slot/>.</em></figcaption>
    <br><br><br>
</figure>

Se avessimo un componente `Main` di base con uno slot come mostrato di seguito:

```js
// 📂 src/components/main.astro
---
---

<main>
  <slot />
</main>
```

Gli elementi figli di `Main` verranno resi nello `<slot />` come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
---
<Main>
  <p>Questo verrà reso nello slot </p>
</Main>
```

Possiamo anche fornire contenuti di fallback per lo `<slot>` quando non vengono passati elementi figli al componente. Per farlo, fornisci allo `<slot />` i suoi figli come mostrato di seguito:

```js
// 📂 src/components/main.astro
---
---

<main>
  <slot>
    <p>Questo paragrafo verrà reso se non vengono passati elementi figli a Main</p>
  </slot>
</main>
```

È possibile fornire più di uno slot tramite slot nominati! Considera il seguente esempio:

```js
// 📂 src/components/main.astro
---
---

<main>
  <h1> Questo è l'intestazione </h1>
  <slot />
  <p>Questo è un paragrafo INTRO </p>
  <slot name="after-intro" />
  <footer> &copy; 2023 </footer>
  <slot name="after-footer" />
</main>
```

In questo caso, possiamo rendere specifici elementi figli agli slot specifici `after-intro` e `after-footer` come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
---
<Main>
  <p slot="after-intro">Ciao dopo l'introduzione</p>
  <p>Questo verrà reso nello slot predefinito (senza nome) </p>
  {/** Questo verrà reso nello slot after-footer **/}
  <p slot="after-footer">Scarica il mio nuovo libro </>
</Main>
```

##### Non proprio JSX

La sintassi di Astro sarà molto familiare agli sviluppatori React perché è progettata per sembrare simile a HTML e JSX. Tuttavia, ci sono differenze significative da conoscere per non spararci sui piedi.

Tutti gli attributi `HTML` in `JSX` utilizzano formati `camelCase`. In Astro, attenersi al formato standard `kebab-case`:

```js

<!-- JSX -->
<div className="foo" dataValue="bar" />

<!-- Astro -->
<div class="foo" data-value="bar" />
```

A differenza di `JSX`, usa `class`, non `className`.

In Astro, possiamo anche utilizzare commenti standard Javascript o HTML:

```js
---
//Questo è un commento
---
<!-- Commento in stile HTML -->
{/* Commento in stile JS anche valido */}
```

Entrambi sono validi nei componenti Astro. Tuttavia, in JSX, sono supportati solo i commenti in stile Javascript.

Con Astro, è importante notare che i commenti in stile HTML verranno inclusi nel DOM del browser al momento della build della pagina. Tuttavia, i commenti in stile Javascript verranno saltati. Pertanto, per i commenti solo per lo sviluppo, preferisci l'uso dei commenti in stile Javascript.

La mia differenza preferita è che possiamo utilizzare la scorciatoia degli attributi per variabili con lo stesso nome in Astro, ad esempio:

```js
---
const name = "Understanding astro"
---

<MyComponent {name} />

// Questo è identico a scrivere <MyComponent name={name}>
```

Questa scorciatoia non è supportata in JSX.

Astro e JSX differiscono anche nel modo in cui vengono trattati gli spazi bianchi. Astro segue le regole HTML il più fedelmente possibile. Tuttavia, a differenza di JSX, gli spazi bianchi non vengono sfuggiti.

```js
// ❌ renderà span (stringa) con spazi bianchi extra
<span>
  <slot />
</span>

// ✅ non aggiungerà caratteri di spazio extra
<span><slot /></span>
```

Nella maggior parte dei casi, questo non è molto importante tranne quando non vuoi che quello spazio sia lì! ad esempio, con sfondi di testo colorati.

Considera il componente `Code.astro` mostrato di seguito:

```js
// 📂 src/components/Code.astro
---
---

<code>
  <slot />
</code>

<style>
  code {
    background-color: red;
    color: wheat;
  }
</style>
```

Includere il componente `Code` all'interno di un paragrafo risulterà in spazi bianchi evidenziati.

<figure>
    <img src="images/ch2/white-space.png" width="70%" alt="Spazi bianchi extra negli sfondi di testo colorati." align="center">
    <figcaption><em>Spazi bianchi extra negli sfondi di testo colorati.</em></figcaption>
    <br><br><br>
</figure>

```js
// 📂 src/pages/index.astro
---
import Code from "../components/Code.astro";
---

<p>Usa un <Code>if</Code> statement. Visualizzare un elenco? Prova array <Code>map()</Code>.</p>
```

Per prevenire questo, cambia il render del componente `Code` per ignorare gli spazi bianchi:

```js
// ✅ non aggiungerà caratteri di spazio extra
<span>
  <slot />
</span>
```

E questo è tutto!

## Conclusione

Metti insieme tutto questo e ora abbiamo una solida definizione per un componente Astro: un documento con un'estensione di file .`astro` che rappresenta un superset di HTML componibile. Fornisce anche una potente sintassi di templating e rende in HTML senza sovraccarico del runtime Javascript.

Wow, se dovessi chiedere a un candidato una definizione di componente Astro in un'intervista e mi dessero questa risposta, li nominerei cavaliere sul posto! Il lavoro è loro.

[^1]: Gli import HTML sono deprecati. Vedi [https://web.dev/imports/](https://web.dev/imports/)
[^2]: Templating Javascript: [https://en.wikipedia.org/wiki/JavaScript_templating](https://en.wikipedia.org/wiki/JavaScript_templating "Templating Javascript")
[^3]: Come vedremo nelle applicazioni renderizzate lato server, è anche possibile parlare con un servizio backend qui.
