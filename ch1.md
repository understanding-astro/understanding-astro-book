## Indice dei contenuti

# 🚀 Comprendere Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Capitolo 1: Costruisci la tua prima applicazione Astro

> Lunga è la strada dell'apprendimento attraverso i precetti, ma breve e di successo attraverso gli esempi - Seneca il Giovane.

Inizia con le basi di Astro costruendo un'applicazione pratica: un sito personale.

<br /> 
<br /> 
<br /> 
<br />

[![](images/ch1/view-project@3x.png)](https://astro-beginner-project.vercel.app/)

<br /> 
<br />

[![](images/ch1/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)

<br /> 
<br />

[![](images/ch1/view-project.png)](https://github.com/understanding-astro/astro-beginner-project)

<br /> 
<br />

## Cosa imparerai

- Costruire un sito web personale con Astro.
- Configurare un ambiente di sviluppo locale per Astro.
- Familiarità con componenti, layout e pagine di Astro.
- Conoscenza pratica di stili e script in Astro.
- Tematizzazione dei siti Astro tramite variabili CSS.
- Sfruttare le pagine markdown per facilità.
- Distribuzione di un'applicazione Astro statica.

## Panoramica del progetto

Ricordo il mio primo progetto di sviluppo web commerciale. A posteriori, è stato un disastro. Uno costruito da un ingegnere autodidatta appassionato, ma comunque un disastro.

Facciamo in modo che il tuo primo progetto Astro sia uno che ricorderemo per sempre.

## Iniziare

**Astro è un framework web progettato per la velocità**. Prima di arrivare alle cose interessanti, assicuriamoci di essere entrambi sulla stessa pagina.

### Installare Node.js

Innanzitutto, assicurati di avere nodejs installato.

Se non sei sicuro, esegui `node --version` nel tuo terminale. Otterrai una versione di node se hai nodejs installato.

<figure>
    <img src="images/ch1/CleanShot%202023-04-29%20at%2011.11.18@2x.png" width="70%" alt="Ottieni la versione di NodeJS dal CLI." align="center">
    <figcaption><em>Ottieni la versione di NodeJS dal CLI.</em></figcaption>
    <br><br><br>
</figure>

Non hai nodejs installato? Allora, visita la pagina ufficiale di [download](https://nodejs.org/en/download) e installa il pacchetto necessario per il tuo sistema operativo. È facile come installare qualsiasi altro programma per computer. Clic, clic, clic!

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2010.44.30@2x.png" width="70%" alt="La pagina di download di NodeJS." align="center">
    <figcaption><em>La pagina di download di NodeJS.</em></figcaption>
    <br><br><br>
</figure>

### Configurare il tuo editor di codice

Eviterò qualsiasi dibattito acceso su quale editor di codice dovresti usare per scrivere software. La verità è che non mi interessa. Francamente.

Tuttavia, io uso Visual Studio Code (VSCode).

Puoi sviluppare applicazioni Astro con qualsiasi editor di codice, ma VSCode è anche l'editor ufficialmente raccomandato per Astro.

Se stai costruendo con VSCode[^1], installa l'estensione ufficiale di [Astro](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode). Questo aiuta con l'evidenziazione della sintassi e semantica, messaggi diagnostici, IntelliSense e altro.

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2011.03.36@2x.png" width="70%" alt="L'estensione ufficiale di Astro per VSCode." align="center">
    <figcaption><em>L'estensione ufficiale di Astro per VSCode.</em></figcaption>
    <br><br><br>
</figure>

Iniziamo ora a configurare il nostro primo progetto Astro. Per fare questo, dobbiamo installare Astro, e il modo più veloce per farlo è usare il CLI automatico di Astro.

Per avviare il wizard di installazione, esegui il seguente comando:

```bash
npm create astro@latest
```

Se usi `pnpm` o `yarn`, il comando è il seguente:

```bash
# usando pnpm
pnpm create astro@latest


# usando yarn
yarn create astro
```

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2011.15.44@2x.png" width="70%" alt="Avviare un nuovo progetto con il wizard del CLI di Astro." align="center">
    <figcaption><em>Avviare un nuovo progetto con il wizard del CLI di Astro.</em></figcaption>
    <br><br><br>
</figure>

Questo avvierà il wizard, che ci guiderà attraverso prompt utili. È importante menzionare che possiamo eseguire questo comando da qualsiasi parte del nostro computer e successivamente scegliere dove esattamente vogliamo che il progetto venga creato.

Quando viene chiesto, "Dove dovremmo creare il tuo nuovo progetto?" vai avanti e passa un percorso di file. Nel mio caso, questo è `documents/dev/books/understanding-astro/astro-beginner-project`.

In alternativa, avremmo potuto eseguire il comando `npm create astro@latest` nella nostra directory desiderata e inserire un percorso di file più breve, ad esempio, `./astro-beginner-project`.

Quando viene chiesto, "Come vorresti iniziare il tuo nuovo progetto?" vai avanti e scegli "Vuoto".

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2011.20.54@2x.png" width="70%" alt="Rispondere al prompt del template del CLI." align="center">
    <figcaption><em>Rispondere al prompt del template del CLI.</em></figcaption>
    <br><br><br>
</figure>

Vogliamo un nuovo inizio per esplorare Astro dalle basi.

Ora, ci verrà chiesto se installare le dipendenze o meno. Seleziona sì e premi invio per continuare l'installazione.

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2011.22.21@2x.png" width="70%" alt="Installare le dipendenze nel prompt del CLI." align="center">
    <figcaption><em>Installare le dipendenze nel prompt del CLI.</em></figcaption>
    <br><br><br>
</figure>

Una volta installate le dipendenze, rispondi al prompt "Hai intenzione di scrivere in TypeScript?" con un sì e scegli l'opzione "più rigorosa".

Vogliamo una forte sicurezza dei tipi.

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2011.24.22@2x.png" width="70%" alt="Scegliere TypeScript nel prompt del CLI." align="center">
    <figcaption><em>Scegliere TypeScript nel prompt del CLI.</em></figcaption>
    <br><br><br>
</figure>

Successivamente, rispondi alla domanda "Inizializzare un nuovo repository git?" con quello che funziona per te. Io sceglierò sì e premerò invio.

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2011.25.33@2x.png" width="70%" alt="Inizializzare git nel prompt del CLI." align="center">
    <figcaption><em>Inizializzare git nel prompt del CLI.</em></figcaption>
    <br><br><br>
</figure>

E voilà! Che ci crediate o no, il nostro nuovo progetto è creato e pronto per partire!

Passa alla directory in cui hai configurato il progetto. Nel mio caso, questo sembra il seguente:

```html
cd ./documents/dev/books/understanding-astro/astro-beginner-project
```

E poi esegui l'applicazione tramite il seguente comando:

```html
npm run start
```

Questo avvierà l'applicazione live su una porta locale disponibile 🚀

<figure>
    <img src="images/ch1/CleanShot%202023-04-28%20at%2011.29.57@2x.png" width="70%" alt="Il progetto base di Astro in esecuzione su localhost:3000." align="center">
    <figcaption><em>Il progetto base di Astro in esecuzione su localhost:3000.</em></figcaption>
    <br><br><br>
</figure>

## Struttura del progetto

Apri il progetto appena creato nel tuo editor di codice e noterai che il wizard del CLI `create astro` ha incluso alcuni file e cartelle.

Astro ha una struttura di cartelle opinata. Possiamo vedere parte di questa nel nostro nuovo progetto. Per design, ogni progetto Astro includerà quanto segue nella directory principale:

| File / Directory |                                                                                                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| astro.config.mjs | Il file di configurazione di Astro. Qui forniamo le opzioni di configurazione per il nostro progetto Astro.                                                          |
| tsconfig.json    | Un file di configurazione di Typescript. Questo specifica i file principali e le opzioni del compilatore Typescript.                                                 |
| package.json     | Un file JSON che contiene i metadati del progetto. Questo è tipicamente trovato nella radice della maggior parte dei progetti Node.js.                               |
| public/\*        | Questa directory contiene file e risorse che verranno copiati nella directory di build di Astro senza modifiche, ad esempio, font, immagini e file come `robots.txt` |
| src/\*           | Il codice sorgente del nostro progetto risiede qui.                                                                                                                  |

Ora diamo un'occhiata ai file nel nostro progetto appena generato.

### tsconfig.json

Il contenuto del nostro file `tsconfig.json` è il seguente:

```js
{
  "extends": "astro/tsconfigs/strictest"
}
```

La proprietà `extends` punta al percorso del file di configurazione di base da ereditare, cioè ereditare la configurazione di typescript dal file in `astro/tsconfigs/strictest`.

Usando il tuo editor, possiamo navigare al percorso di riferimento, ad esempio, in `vscode` cliccando sul link mentre si tiene premuto `CMD`. Questo ci porterà a `node_modules/astro/tsconfigs/strictest.json`, dove troveremo un file ben annotato:

```js
{
  ...
  "compilerOptions": {
    // Segnala errori per i casi di fallthrough nelle dichiarazioni switch
    "noFallthroughCasesInSwitch": true,

    // Forza le funzioni progettate per sovrascrivere la loro classe genitore a essere specificate come `override`.
    "noImplicitOverride": true,

    // Forza le funzioni a specificare che possono restituire `undefined` se un possibile percorso di codice non restituisce un valore.
    "noImplicitReturns": true,
	 ...
  }
}
```

Questo è molto ben annotato, quindi non spenderemo tempo su questo. Tuttavia, le `compilerOptions` per Typescript sono impostate in questo file. Il punto da sottolineare qui è che Astro mantiene un elenco di configurazioni typescript (`base`, `strict` e `strictest`) che il nostro progetto sfrutta quando inizializziamo tramite il wizard del CLI.

In questo esempio, lasceremo il file `tsconfig.json` così com'è. Typescript (e di conseguenza il file `tsconfig.json`) è opzionale nei progetti Astro. Tuttavia, consiglio vivamente di sfruttare Typescript. Lo faremo per tutto il libro.

### package.json

Il file `package.json` è facile da capire. Contiene i metadati del nostro progetto e include script per gestire il nostro progetto Astro, ad esempio, `npm start`, `npm run build` e `npm preview`.

### package-lock.json

Il file `package-lock.json` è un file autogenerato che contiene informazioni sulle dipendenze/pacchetti per il nostro progetto. Non toccheremo manualmente questo file. Invece, viene generato (e aggiornato) automaticamente da npm.

> Il file di lock di un progetto può differire a seconda del gestore di pacchetti, ad esempio yarn o pnpm.

### astro.config.mjs

La maggior parte dei framework definisce un modo per specificare le configurazioni specifiche del progetto. Ad esempio, Astro lo fa tramite il file `astro.config`.

```js
import { defineConfig } from "astro/config";

export default defineConfig({});
```

Al momento, definisce una configurazione vuota. Quindi lo lasceremo così com'è. Tuttavia, questo è il posto giusto per specificare diverse opzioni di build e server, ad esempio.

### src/env.d.ts

I file `d.ts` sono chiamati file di dichiarazione dei tipi[^2]. Sì, questo è solo per Typescript, e esistono per un solo scopo: descrivere la forma di un modulo esistente. Le informazioni in questo file vengono utilizzate per il controllo dei tipi da parte di Typescript.

```js
/// <reference types="astro/client" />
```

Il contenuto del file punta a `astro/client`. Questo è essenzialmente un riferimento a un altro file di dichiarazione in `astro/client.d.ts`

### src/pages/index.astro

Come accennato in precedenza, la cartella `src` è dove risiede il codice sorgente del nostro progetto. Ma cos'è la directory `pages` e perché c'è un file `index.astro`?

Innanzitutto, considera il contenuto del file `index.astro`:

```js
---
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
    <h1>Astro</h1>
  </body>
</html>
```

Noterai che sembra notevolmente simile all'HTML standard, con alcune eccezioni.

Inoltre, nota cosa è scritto all'interno del tag `<body>`. Un elemento `<h1>` con il testo `Astro`.

Se visitiamo l'applicazione in esecuzione nel browser, abbiamo l'`<h1>` renderizzato.

<figure>
    <img src="images/ch1/CleanShot%202023-05-11%20at%2014.18.20@2x.png" width="70%" alt="L'intestazione della pagina renderizzata." align="center">
    <figcaption><em>L'intestazione della pagina renderizzata.</em></figcaption>
    <br><br><br>
</figure>

Ora cambia il testo per leggere `<h1>Hello world</h1>` e nota come la pagina viene aggiornata nel browser!

<figure>
    <img src="images/ch1/CleanShot%202023-05-11%20at%2014.19.41@2x.png" width="70%" alt="L'intestazione della pagina aggiornata." align="center">
    <figcaption><em>L'intestazione della pagina aggiornata.</em></figcaption>
    <br><br><br>
</figure>

Questo ci porta a discutere delle pagine in Astro, che considero il punto di ingresso della nostra applicazione.

## Introduzione alle pagine Astro

Astro sfrutta un sistema di routing basato su file e lo fa utilizzando i file nella directory `src/pages`.

Ad esempio, il file `src/pages/index.astro` corrisponde alla pagina `index` servita nel browser.

<figure>
    <img src="images/ch1/CleanShot%202023-04-29%20at%2009.49.26@2x.png" width="70%" alt="La pagina index del progetto." align="center">
    <figcaption><em>La pagina index del progetto.</em></figcaption>
    <br><br><br>
</figure>

Andiamo avanti e creiamo una pagina `src/pages/about.astro` con un contenuto simile a `index.astro` come mostrato di seguito:

```js
// 📂 src/pages/about.astro
---
---

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    <title>About us</title>
  </head>
  <body>
    <h1>About us</h1>
  </body>
</html>
```

- Copia e incolla il contenuto esatto di `index.astro` in `about.astro`.
- Cambia l'`<h1>` per avere il testo `About us`.

Ora, se navighiamo a `/about` nel browser, dovremmo avere la nuova pagina renderizzata.

<figure>
    <img src="images/ch1/CleanShot%202023-04-29%20at%2009.50.13@2x.png" width="70%" alt="La pagina “About us”." align="center">
    <figcaption><em>La pagina “About us”.</em></figcaption>
    <br><br><br>
</figure>

### Cosa rende valida una pagina Astro?

Abbiamo definito le pagine Astro come file nella directory `src/pages/`. Sfortunatamente, questo è solo parzialmente corretto.

Ad esempio, se duplicassimo il file `favicon.svg` in `public/favicon.svg` nella directory `pages`, questo rappresenterebbe una pagina `favicon`?

<figure>
    <img src="images/ch1/CleanShot%202023-04-29%20at%2009.55.21.png" width="40%" alt="Duplicare la favicon nella directory delle pagine." align="center">
    <figcaption><em>Duplicare la favicon nella directory delle pagine.</em></figcaption>
    <br><br><br>
</figure>

Anche se `index.astro` e `about.astro` corrispondono alle pagine index e about del nostro sito web, `/favicon` restituirà un errore `404: Not found`.

<figure>
    <img src="images/ch1/CleanShot%202023-04-29%20at%2009.56.51@2x.png" width="70%" alt="Il percorso /favicon." align="center">
    <figcaption><em>Il percorso /favicon.</em></figcaption>
    <br><br><br>
</figure>

Questo perché solo file specifici rendono valida una pagina astro. Ad esempio, se consideriamo i file `index` e `about` nella directory `pages`, forse noti qualcosa: entrambi hanno l'estensione `.astro`!

In termini semplici, questi sono file Astro, ma una terminologia più tecnica per questi è componenti Astro.

Quindi, quiz rapido: cos'è un componente Astro?

È facile: un file con l'estensione `.astro`.

10 punti per te! Ben fatto.

---

## Anatomia di un componente Astro

Abbiamo stabilito che `index.astro` e `about.astro` rappresentano componenti Astro e sono pagine Astro valide.

Ora, approfondiamo il contenuto di questi file.

Considera il contenuto della pagina `index.astro`:

```js
// 📂 src/pages/index.astro
---
---

<html lang="en">
  <!-- rimosso per brevità -->

</html>
```

Nota la distinzione tra le due parti del contenuto di questo file.

La sezione in basso contiene il markup della pagina:

```js
// 📂 src/pages/index.astro
// ...
<html lang="en">
  <!-- rimosso per brevità -->
</html>
```

Questa parte è chiamata sezione **template del componente**.

Mentre la sezione superiore contiene una sintassi piuttosto strana che sembra un divisore:

```js
---
---
```

Questa parte è chiamata sezione **script del componente**, e il `---` è chiamato fence.

Insieme, questi costituiscono un componente Astro.

Prendiamo la sezione dello script del componente per un giro.

Il nome della sezione suggerisce cosa fa questa sezione del componente. All'interno del fence del codice dello script del componente, possiamo dichiarare variabili, importare pacchetti e sfruttare appieno Javascript o Typescript.

Oh sì, Typescript!

Iniziamo creando una variabile per contenere la foto del profilo del nostro utente, come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
const profilePicture = "https://i.imgur.com/JPGFE75.jpg";
---
```

Possiamo quindi sfruttare la sezione del template del componente per fare riferimento a questa immagine come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
const profilePicture = "https://i.imgur.com/JPGFE75.jpg";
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
    <!-- 👀 Guarda qui  -->
    <img
      src={profilePicture}
      alt="Frau Katerina's headshot."
      width="100px"
      height="100px"
    />
  </body>
</html>

```

Nota che la variabile `profilePicture` è referenziata utilizzando le parentesi graffe `{ }`. Questo è il modo per fare riferimento alle variabili dallo script del componente nel markup del componente.

Ora dovremmo avere l'immagine renderizzata sulla home page:

<figure>
    <img src="images/ch1/CleanShot%202023-04-29%20at%2010.30.54@2x.png" width="70%" alt="Rendering della foto del profilo dell'utente." align="center">
    <figcaption><em>Rendering della foto del profilo dell'utente.</em></figcaption>
    <br><br><br>
</figure>

Non è molto, ma è un lavoro onesto, eh?

Andiamo avanti e completiamo la pagina per avere il markup del profilo dell'utente:

```js
// 📂 src/pages/index.astro
// ...
  <body>
    <!-- Guarda qui 👀 -->
    <div>
      <img
        src={profilePicture}
        alt="Frau Katerina's headshot."
        width="100px"
        height="100px"
      />
      <div>
        <h1>Frau Katerina</h1>
        <h2>VP of Engineering at Goooogle</h2>
        <p>
          Aiutare gli sviluppatori a essere eccellenti e a riuscire a costruire prodotti scalabili
        </p>
      </div>
    </div>
  </body>
// ...
```

Come avrai notato, stiamo scrivendo una sintassi simile all'`HTML` nella sezione del markup del componente!

Ora dovremmo avere la foto dell'utente e la loro biografia renderizzata nel browser come segue:

![La foto del profilo dell'utente e la biografia.](images/ch1/CleanShot%202023-05-10%20at%2014.07.31@2x.png)

## Stili del componente

Lo stile in Astro è relativamente facile da capire. Aggiungi un tag `<style>` a un componente e Astro gestirà automaticamente il suo stile.

Sebbene sia possibile selezionare direttamente gli elementi, andiamo avanti e aggiungiamo classi al markup del componente per facilità:

```js
// 📂 src/pages/index.astro
// ...
<div class="profile">
    <img
      src={profilePicture}
      class="profile__picture"
      {/** ... **/}
    />
    <div class="profile__details">
      <h1>Frau Katerina</h1>
      {/** ... **/}
    </div>
</div>
// ...
```

Aggiungi un tag `<style>` e scrivi CSS come al solito!

```js
// ...
<style>
  .profile {
    display: flex;
    align-items: flex-start;
    flex-wrap: wrap;
    padding: 1rem 0 3rem 0;
  }

  .profile__details {
    flex: 1 0 300px;
  }

  .profile__details > h1 {
    margin-top: 0;
  }

  .profile__picture {
    border-radius: 50%;
    margin: 0 2rem 1rem 0;
  }
</style>

```

I dettagli dell'utente dovrebbero ora essere stilizzati come previsto.

<figure>
    <img src="images/ch1/CleanShot%202023-05-01%20at%2008.42.27@2x.png" width="70%" alt="Applicare stili alla pagina del componente index.astro." align="center">
    <figcaption><em>Applicare stili alla pagina del componente index.astro.</em></figcaption>
    <br><br><br>
</figure>

Se ispezioniamo gli stili finali applicati ai nostri elementi UI tramite gli strumenti di sviluppo del browser, noteremo che i selettori di stile sembrano diversi.

Ad esempio, per stilizzare l'elemento `h1`, abbiamo scritto il seguente CSS:

```js
.profile__details > h1 {
  margin-top: 0;
}
```

Tuttavia, ciò che viene applicato nel browser sembra qualcosa del genere:

```js
.profile__details:where(.astro-J7PV25F6) > h1:where(.astro-J7PV25F6) {
  margin-top: 0;
}
```

Perché è così?

Le dichiarazioni di stile effettive per l'elemento `h1` rimangono invariate. L'unica differenza qui è il selettore.

L'elemento `h1` ha ora nomi di classi auto-generati e il selettore è ora ambito tramite il selettore CSS `:where`.

Questo viene fatto internamente da Astro. Questo assicura che gli stili che scriviamo non si diffondano oltre il nostro componente; ad esempio, se stilizzassimo ogni `h1` nel nostro componente come segue:

```css
h1 {
  color: red;
}
```

Lo stile finale applicato nel browser sarà simile al seguente:

```css
h1:where(.astro-some-unique-id) {
  color: red;
}
```

Questo assicurerà che tutti gli altri `h1` nel nostro progetto rimangano gli stessi e che questo stile si applichi solo al nostro specifico componente `h1`.

## Layout delle pagine

Dai un'occhiata alle pagine della nostra applicazione completata e realizza come tutte abbiano forme identiche.

<figure>
    <img src="images/ch1/CleanShot%202023-05-01%20at%2009.10.55.png" width="70%" alt="Una suddivisione della struttura della pagina dell'applicazione." align="center">
    <figcaption><em>Una suddivisione della struttura della pagina dell'applicazione.</em></figcaption>
    <br><br><br>
</figure>

C'è una barra di navigazione, un footer e un contenitore che contiene il contenuto principale della pagina.

Dovremmo ripetere queste strutture UI simili su tutte le pagine?

La maggior parte delle persone risponderà "No". Quindi, c'è un modo per condividere strutture UI riutilizzabili tra le pagine?

Sì, sì, sì! Qui entrano in gioco i layout.

I layout sono componenti Astro con una svolta. Vengono utilizzati per fornire strutture UI riutilizzabili tra le pagine, ad esempio, barre di navigazione e footer.

Convenzionalmente, i layout sono posizionati nella directory `src/layouts`. Questo non è obbligatorio ma un modello diffuso.

Andiamo avanti e creiamo il nostro primo layout in `src/layouts/Main`. Lo faremo spostando tutte le strutture UI riutilizzabili attualmente in `index.astro` come segue:

```js
// 📂 src/layouts/Main.astro
---
---

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    {/* Aggiungi un nuovo tag meta description */}
    <meta name="description" content="Il sito web di Frau Katarina" />
    {/* Il titolo è hardcoded come Astro, per ora. */}
    <title>Astro</title>
  </head>
  <body>
    <main>
      {/* Vogliamo che il contenuto di ogni pagina vada qui */}
    </main>
  </body>
</html>
```

- Abbiamo spostato gli elementi `<html>`, `<head>` e `<body>` nel layout `Main.astro`.
- Abbiamo anche introdotto un nuovo tag `<meta name=description />` per la SEO.
- Abbiamo ugualmente introdotto un elemento `<main>` dove vogliamo che il resto della nostra pagina vada.
- Nota che il nome del file del layout è maiuscolo, cioè `Main.astro`, non `main.astro`.

Da un lato, i layout sono unici perché fanno principalmente una cosa: fornire strutture riutilizzabili. Dall'altro lato, non sono unici. Sono come altri componenti Astro e possono fare tutto ciò che può fare un componente!

## Rendering dei componenti e slot

Il rendering di un componente Astro è simile a come tenteresti di renderizzare un elemento HTML, ad esempio, renderizzeremmo un div scrivendo il seguente:

```js
<div>render something within the div</div>
```

Lo stesso vale per i componenti Astro.

Per renderizzare il componente `Main.astro`, faremmo lo stesso:

```js
<Main>render something within the Main component</Main>
```

Mettiamo questo in pratica. Possiamo ora utilizzare il layout `Main` nella pagina `index.astro`. Per fare questo, faremo quanto segue:

- Importa il layout `Main` da `"../layouts/Main.astro"`
- Sostituisci gli elementi `<html>`, `<head>` e `<body>` con il layout `<Main>` in `index.astro`.

```js
---
import Main from "../layouts/Main.astro";

const profilePicture = "https://i.imgur.com/JPGFE75.jpg";
---

<Main>
  <div class="profile">
    <img
      src={profilePicture}
      class="profile__picture"
      alt="Frau Katerina's headshot."
      width="100px"
      height="100px"
    />
    <div class="profile__details">
      <h1>Frau Katerina</h1>
      <h2>VP of Engineering at Goooogle</h2>
      <p>
        Aiutare gli sviluppatori a essere eccellenti e a riuscire a costruire prodotti scalabili
      </p>
    </div>
  </div>
</Main>
```

Se controllassimo la nostra app, avremmo una pagina `index` vuota.

<figure>
    <img src="images/ch1/CleanShot%202023-05-10%20at%2017.18.07.png" width="70%" alt="Pagina dell'applicazione vuota." align="center">
    <figcaption><em>Pagina dell'applicazione vuota.</em></figcaption>
    <br><br><br>
</figure>

Perché è così?

A differenza degli elementi HTML, gli elementi figlio nel tag `<Main>` non vengono renderizzati automaticamente.

```js
{/** L'elemento figlio div non verrà renderizzato automaticamente */}
<Main>
  <div>Hello from child</div>
<Main>
```

Il componente layout `<Main>` viene renderizzato e nient'altro. Gli elementi figlio no. Quindi, la pagina vuota.

Per renderizzare gli elementi figlio di un componente Astro, dobbiamo specificare dove renderizzarli utilizzando un elemento `<slot />`.

<figure>
    <img src="images/ch1/a.png" width="70%" alt="Iniettare elementi figlio in uno slot." align="center">
    <figcaption><em>Iniettare elementi figlio in uno slot.</em></figcaption>
    <br><br><br>
</figure>

Aggiungiamo uno `<slot>` all'interno di `Main.astro`:

```js
//...
<body>
  <main>
    {/* Vogliamo che il contenuto di ogni pagina vada qui */}
    <slot />
  </main>
</body>
```

<figure>
    <img src="images/ch1/CleanShot%202023-05-10%20at%2017.19.59.png" width="70%" alt="Pagina rifattorizzata per utilizzare un componente layout riutilizzabile." align="center">
    <figcaption><em>Pagina rifattorizzata per utilizzare un componente layout riutilizzabile.</em></figcaption>
    <br><br><br>
</figure>

Dovremmo ora avere la nostra pagina renderizzata con il layout riutilizzabile in atto.

## Capitalizzare i nomi dei componenti

Abbiamo capitalizzato il nome del file del componente layout `Main.astro`, ma è importante?

Teoricamente, la risposta è no.

Potremmo creare un file con un nome minuscolo, ad esempio, `mainLayout.astro` e importare il componente come segue:

```js
import Main from "../layouts/mainLayout.astro";
```

Questo è perfettamente corretto.

Tuttavia, dove incontriamo problemi è se nominiamo il componente importato con una minuscola:

```js
// main NON Main
import main from "../layouts/mainLayout.astro";
```

In questo caso, incontreremo problemi quando tenteremo di renderizzare il componente poiché il nome collide con l'elemento HTML standard `main`.

Per questo motivo, è prassi comune capitalizzare sia i nomi dei file dei componenti che il nome della variabile importata.

## La direttiva di stile globale

Il layout `Main` è in atto ma non aggiunge molto alla nostra pagina. Iniziamo aggiungendo alcuni stili per le intestazioni e centrando il contenuto della pagina:

```html
<!-- 📂 src/layouts/Main.astro -->
<style>
  h1 {
    font-size: 3rem;
    line-height: 1;
  }

  h1 + h2 {
    font-size: 1.1rem;
    margin-top: -1.4rem;
    opacity: 0.9;
    font-weight: 400;
  }

  main {
    max-width: 40rem;
    margin: auto;
  }
</style>
```

Con questo, avremo l'elemento `main` centrato, ma le intestazioni, `h1` e `h2` rimangono non stilizzate.

<figure>
    <img src="images/ch1/CleanShot%202023-05-10%20at%2017.21.33.png" width="70%" alt="Un confronto delle modifiche prima e dopo lo stile del componente layout." align="center">
    <figcaption><em>Un confronto delle modifiche prima e dopo lo stile del componente layout.</em></figcaption>
    <br><br><br>
</figure>

Questo perché gli stili applicati tramite il tag `<style>` sono ambiti localmente per impostazione predefinita.

Puoi dirmi perché?

L'elemento `main` risiede nel layout `Main`. Tuttavia, le intestazioni `h1` e `h2` esistono in un componente `index.astro` diverso!

Per il nostro caso d'uso, abbiamo bisogno di stili globali.

Dobbiamo uscire dal comportamento predefinito degli stili ambiti localmente forniti dal componente Astro, ma come facciamo?

Gli stili globali possono essere un incubo, tranne quando sono veramente necessari. Per tali casi, Astro fornisce diverse soluzioni. La prima è utilizzare ciò che è noto come direttiva di stile globale.

So che sembra un boccone! Tuttavia, in termini semplici, le direttive di template in Astro sono diversi tipi di attributi HTML che possono essere utilizzati nei template dei componenti Astro[^3].

Ad esempio, per uscire dal comportamento predefinito degli stili `<style>` ambiti localmente, possiamo aggiungere un attributo `is:global` come mostrato di seguito:

```html
<style is:global>
  ...;
</style>
```

Questo rimuoverà l'ambito CSS locale e renderà gli stili disponibili globalmente.

<figure>
    <img src="images/ch1/CleanShot%202023-05-01%20at%2011.06.50.png" width="70%" alt="La pagina con font e stili globali." align="center">
    <figcaption><em>La pagina con font e stili globali.</em></figcaption>
    <br><br><br>
</figure>

## Font personalizzati e CSS globale

I componenti layout di base come `Main.astro` sono un ottimo posto per avere proprietà globali come stili globali e font personalizzati.

Abbiamo aggiunto stili globali tramite la direttiva di template `is:global`, ma in alternativa, potremmo avere tutti gli stili globali importati in `Main.astro` da un file `global.css`.

Nei casi in cui un progetto richiede l'importazione di un file css globale esistente, questo è l'approccio più semplice.

Ad esempio, rifattorizziamo il nostro progetto per utilizzare `global.css`. Per farlo, sposta l'intero contenuto CSS all'interno dell'elemento `<style is:global>` in `src/styles/global.css`. Quindi importa gli stili nel frontmatter del componente `Main.astro`:

```js
// 📂 src/layouts/Main.astro
---
import "../styles/global.css";
---
```

Questo caricherà e inietterà lo stile nella pagina.

Ora, concentriamoci sui font globali.

Utilizzeremo il font Google [Inter](https://fonts.google.com/specimen/Inter) per il progetto, ma come facciamo?

Tecnicamente parlando, per aggiungere Inter al nostro progetto, dobbiamo aggiungere i `<link>` a Inter su ogni pagina richiesta.

Tuttavia, invece di ripeterci su ogni pagina, possiamo sfruttare il componente layout condiviso `Main.astro`.

Vai avanti e aggiungi i `<link>` al font Inter come mostrato di seguito:

```js
// 📂 src/layouts/Main.astro
<html lang="en">
  <head>
    {/** 👀 Guarda qui ... */}
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap"
      rel="stylesheet"
    />
  </head>
  {/** ... */}
</html>
```

Possiamo ora aggiornare il file `global.css` per utilizzare il nuovo font:

```css
body {
  font-family: "Inter", sans-serif;
  padding: 0 0.5rem; /* Stile aggiuntivo per il corpo */
}
```

E boom! Abbiamo risolto i font globali.

<figure>
    <img src="images/ch1/CleanShot%202023-05-10%20at%2017.41.13.png" width="70%" alt="La pagina con font e stili globali." align="center">
    <figcaption><em>La pagina con font e stili globali.</em></figcaption>
    <br><br><br>
</figure>

## Componenti Astro indipendenti

Abbiamo discusso di due tipi speciali di componenti Astro: layout e pagine.

Tuttavia, un sito funzionante è composto da più di semplici layout e pagine. Ad esempio, diversi blocchi di interfacce utente sono tipicamente incorporati all'interno di una pagina. Questi blocchi di interfacce utente indipendenti e riutilizzabili possono anche essere rappresentati utilizzando componenti Astro.

Mettiamo questo in pratica creando componenti `NavigationBar` e `Footer` da utilizzare nel layout `Main.astro`.

Quando si creano componenti, una convenzione standard è averli nella directory `src/components`. Andiamo avanti e creiamone uno.

```js
// 📂 src/components/Footer.astro
<footer>&copy; Frau Katerina</footer>

<style>
  footer {
    /* Applica padding superiore e inferiore */
    padding: 3rem 0;
    /* Centra il contenuto del testo */
    text-align: center;
    /* Rende il font più piccolo */
    font-size: 0.9rem;
  }
</style>
```

Creiamo anche un componente `NavigationBar`:

```js
// 📂 src/components/NavigationBar.astro
---
---

<nav>
  <ul>
    <li>
      <a href="/">Home</a>
    </li>

    <li>
      {/** Il link non punta da nessuna parte per ora */}
      <a href="#">Filosofie</a>
    </li>

    <li>
      {/** Il link non punta da nessuna parte per ora */}
      <a href="#">Oltre la tecnologia</a>
    </li>
  </ul>
</nav>

<style>
  nav {
    display: flex;
    align-items: flex-start;
    padding: 2rem 0;
  }

  ul {
    display: flex;
    flex-wrap: wrap;
    padding: 0;
    margin: 0 auto 0 0;
  }

  nav li {
    opacity: 0.8;
    list-style: none;
    font-size: 0.95rem;
  }

  a {
    padding: 0.5rem 1rem;
    border-radius: 10px;
    text-decoration: none;
  }
</style>
```

Ora renderizza `NavigationBar` e `Footer` come mostrato di seguito:

```js
// 📂 src/layouts/Main.astro
---
//...
import Footer from "../components/Footer.astro";
import NavigationBar from "../components/NavigationBar.astro";
---

{/** ... **/}
<main>
  <NavigationBar />

  <slot />

  <Footer />
</main>
```

<figure>
    <img src="images/ch1/CleanShot%202023-05-01%20at%2015.17.48@2x.png" width="70%" alt="Barra di navigazione e footer renderizzati." align="center">
    <figcaption><em>Barra di navigazione e footer renderizzati.</em></figcaption>
    <br><br><br>
</figure>

## Aggiungere script interattivi

Una parte integrante della filosofia di Astro è spedire zero Javascript per impostazione predefinita al browser.

Questo significa che le nostre pagine vengono compilate in pagine `HTML` con tutto il Javascript rimosso per impostazione predefinita.

Potresti chiederti, che dire di tutto il Javascript scritto nella sezione dello script del componente di un componente Astro?

Lo script del componente e il markup verranno utilizzati per generare le pagine `HTML` finali inviate al browser.

Ad esempio, vai avanti e aggiungi un semplice `console.log` al frontmatter della pagina `index.astro`:

```js
// 📂 src/pages/index.astro
---
console.log("Hello world!");
---
```

Ispeziona la console del browser e nota come il log non arriva mai al browser!

Quindi, dov'è il log?

Astro viene eseguito sul server. Nel nostro caso, questo rappresenta il nostro server di sviluppo locale. Quindi, il `console.log` apparirà nel terminale dove Astro serve la nostra applicazione locale.

<figure>
    <img src="images/ch1/CleanShot%202023-05-01%20at%2017.55.33.png" width="70%" alt="Log del server Astro." align="center">
    <figcaption><em>Log del server Astro.</em></figcaption>
    <br><br><br>
</figure>

Quando alla fine costruiamo la nostra applicazione per la produzione con `npm run build`, Astro produrrà file `HTML` corrispondenti alle nostre pagine in `src/pages`.

In questo esempio, il messaggio `Hello world!` verrà registrato ma non entrerà nelle pagine `HTML` compilate.

<figure>
    <img src="images/ch1/CleanShot%202023-05-01%20at%2018.02.53.png" width="70%" alt="Log durante la costruzione dell'applicazione di produzione." align="center">
    <figcaption><em>Log durante la costruzione dell'applicazione di produzione.</em></figcaption>
    <br><br><br>
</figure>

Per aggiungere script interattivi, cioè script che entrano nella build finale della pagina `HTML`, aggiungi un elemento `<script>` nella sezione del markup del componente.

Ad esempio, spostiamo il `console.log` dal frontmatter al markup tramite un elemento `<script>`:

```js
// 📂 src/pages/index.astro
---
---
// ...

<script>
  console.log("Hello world!");
</script>
```

Dovremmo avere `Hello world!` registrato nella console del browser!

<figure>
    <img src="images/ch1/CleanShot%202023-05-01%20at%2018.07.13@2x.png" width="70%" alt="Il log “Hello world” del browser." align="center">
    <figcaption><em>Il log “Hello world” del browser.</em></figcaption>
    <br><br><br>
</figure>

## Toggle interattivo del tema

Mettiamo a frutto la nostra nuova conoscenza degli script lato client.

Crea un nuovo componente `ThemeToggler.astro` nella directory `src/components`.

Aggiungi il seguente markup:

```js
// 📂 src/components/ThemeToggler.astro
<button aria-label="Theme toggler">
  <svg width="25px" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
    <path
      class="sun"
      fill-rule="evenodd"
      d="M12 17.5a5.5 5.5 0 1 0 0-11 5.5 5.5 0 0 0 0 11zm0 1.5a7 7 0 1 0 0-14 7 7 0 0 0 0 14zm12-7a.8.8 0 0 1-.8.8h-2.4a.8.8 0 0 1 0-1.6h2.4a.8.8 0 0 1 .8.8zM4 12a.8.8 0 0 1-.8.8H.8a.8.8 0 0 1 0-1.6h2.5a.8.8 0 0 1 .8.8zm16.5-8.5a.8.8 0 0 1 0 1l-1.8 1.8a.8.8 0 0 1-1-1l1.7-1.8a.8.8 0 0 1 1 0zM6.3 17.7a.8.8 0 0 1 0 1l-1.7 1.8a.8.8 0 1 1-1-1l1.7-1.8a.8.8 0 0 1 1 0zM12 0a.8.8 0 0 1 .8.8v2.5a.8.8 0 0 1-1.6 0V.8A.8.8 0 0 1 12 0zm0 20a.8.8 0 0 1 .8.8v2.4a.8.8 0 0 1-1.6 0v-2.4a.8.8 0 0 1 .8-.8zM3.5 3.5a.8.8 0 0 1 1 0l1.8 1.8a.8.8 0 1 1-1 1L3.5 4.6a.8.8 0 0 1 0-1zm14.2 14.2a.8.8 0 0 1 1 0l1.8 1.7a.8.8 0 0 1-1 1l-1.8-1.7a.8.8 0 0 1 0-1z"
    ></path>
    <path
      class="moon"
      fill-rule="evenodd"
      d="M16.5 6A10.5 10.5 0 0 1 4.7 16.4 8.5 8.5 0 1 0 16.4 4.7l.1 1.3zm-1.7-2a9 9 0 0 1 .2 2 9 9 0 0 1-11 8.8 9.4 9.4 0 0 1-.8-.3c-.4 0-.8.3-.7.7a10 10 0 0 0 .3.8 10 10 0 0 0 9.2 6 10 10 0 0 0 4-19.2 9.7 9.7 0 0 0-.9-.3c-.3-.1-.7.3-.6.7a9 9 0 0 1 .3.8z"
    ></path>
  </svg>
</button>
```

- Per l'accessibilità, il pulsante ha un `aria-label` di `Theme toggler`.
- L'`SVG` ha una larghezza fissa di `25px`, rendendo due elementi `<path>`.
- Il primo `<path>` rappresenta visivamente un'icona del sole. Il secondo è un'icona della luna.
- Per impostazione predefinita, entrambe le icone (sole e luna) vengono renderizzate. Il nostro obiettivo è alternare l'icona visualizzata in base al tema attivo.

Quindi importa il componente e renderizzalo nella `NavigationBar`:

```js
// 📂 src/components/NavigationBar
---
import ThemeToggler from "./ThemeToggler.astro";
---

<nav>
  <ul>
    {/** ... **/}
  </ul>
  {/** 👀 Guarda qui **/}
  <ThemeToggler />
</nav>
```

<figure>
    <img src="images/ch1/CleanShot%202023-05-02%20at%2006.43.28.png" width="70%" alt="Le icone del sole e della luna renderizzate nel pulsante di toggle." align="center">
    <figcaption><em>Le icone del sole e della luna renderizzate nel pulsante di toggle.</em></figcaption>
    <br><br><br>
</figure>

Aggiungiamo alcuni `<style>` a `ThemeToggler`:

```js
// 📂 src/components/ThemeToggler.astro
// ...
<style>
  button {
    cursor: pointer;
    border-radius: 10px;
    border: 0;
    padding: 5px 10px;
    transition: all 0.2s ease-in-out;
  }

  button:hover {
    /* Rendi il pulsante più piccolo (ridimensiona) quando è in hover */
    transform: scale(0.9);
  }

  button:active {
    /** Riporta il pulsante alla sua dimensione standard quando è attivo */
    transform: scale(1);
  }

  .sun {
    /* Nascondi l'icona del sole per impostazione predefinita. Questo presuppone un tema chiaro per impostazione predefinita */
    fill: transparent;
  }
</style>
```

Ora, dovremmo avere un toggle del tema dall'aspetto decente.

<figure>
    <img src="images/ch1/CleanShot%202023-05-02%20at%2006.50.49.png" width="70%" alt="Un pulsante di toggle del tema stilizzato" align="center">
    <figcaption><em>Un pulsante di toggle del tema stilizzato</em></figcaption>
    <br><br><br>
</figure>

## Il selettore :global()

Prendiamoci un momento per considerare la strategia che useremo per alternare il tema.

Alterneremo una classe CSS sull'elemento radice ogni volta che un utente clicca sul toggle.

<figure>
    <img src="images/ch1/embed.png" width="70%" alt="Aggiungere una nuova classe “dark” al toggle" align="center">
    <figcaption><em>Aggiungere una nuova classe “dark” al toggle</em></figcaption>
    <br><br><br>
</figure>

Ad esempio, se l'utente stava visualizzando il sito in modalità chiara e cliccava per alternare, aggiungeremo una classe `.dark` all'elemento radice e, in base a ciò, applicheremo stili a tema scuro.

Se l'utente è in modalità scura, cliccando sul toggle rimuoverà la classe `.dark`. Ci riferiremo a questa come una strategia di classe per alternare la modalità scura.

In base a questa strategia, dobbiamo aggiornare il nostro stile locale `ThemeToggler` per visualizzare l'icona rilevante in base alla classe globale `.dark`.

Per fare questo, sfrutteremo il selettore `:global`.

Ecco come lo faremo:

```html
<!-- 📂 src/components/ThemeToggler.astro -->
<style>
  /**...**/

  /** Se un elemento genitore ha una classe .dark, target l'icona .sun e rendi il percorso nero (mostra l'icona) */
  :global(.dark) .sun {
    fill: black;
  }

  /** Se un elemento genitore ha una classe .dark, target l'icona .moon e rendi il percorso trasparente (nasconde l'icona) */
  :global(.dark) .moon {
    fill: transparent;
  }
</style>
```

Per vedere questo in azione, ispeziona la pagina tramite gli strumenti di sviluppo e aggiungi una classe `dark` all'elemento radice. L'icona del toggle verrà cambiata di conseguenza.

<figure>
    <img src="images/ch1/CleanShot%202023-05-02%20at%2007.03.08.png" width="70%" alt="Ispezionare il cambio di icona con una classe radice dark" align="center">
    <figcaption><em>Ispezionare il cambio di icona con una classe radice dark</em></figcaption>
    <br><br><br>
</figure>

In pratica, limita `:global` solo ai casi d'uso appropriati perché mescolare stili di componenti globali e ambiti localmente diventerà difficile da debug. Tuttavia, questo è consentito, dato il nostro caso d'uso.

## Gestione degli eventi

Abbiamo gestito gli stili per il nostro toggle, assumendo una classe `.dark` radice. Ora, andiamo avanti e gestiamo l'evento di clic del toggle con un elemento `<script>`.

```html
<!-- 📂 src/components/ThemeToggler.astro -->
<script>
  /** Rappresenta la classe di toggle del tema con una variabile */
  const DARK_THEME_CLASS = "dark";

  /** Afferra il toggle */
  const toggle = document.querySelector("button");
  /** Afferra l'elemento radice del documento. In questo caso <html>  */
  const rootEl = document.documentElement;

  if (toggle) {
    toggle.addEventListener("click", () => {
      /** alterna la classe "dark" sull'elemento radice */
      rootEl.classList.toggle(DARK_THEME_CLASS);
    });
  }
</script>
```

Nota che questo è Javascript standard. Niente di strano qui.

- Il toggle viene selezionato tramite `document.querySelector("button")`.
- Per impostare un listener di eventi, utilizziamo il metodo `.addEventListener` sul pulsante.
- Cliccando sul pulsante, alterniamo la lista delle classi sull'elemento radice: aggiungendo o rimuovendo la classe "dark".

Con questo in atto, l'icona del toggle cambia quando viene cliccata, sia quella del sole che della luna.

Eccellente!

## Tematizzazione tramite variabili CSS

Le variabili CSS[^4] sono eccezionali e le sfrutteremo per tematizzare la nostra applicazione.

Innanzitutto, andiamo avanti e definiamo le variabili di colore che utilizzeremo nel progetto.

```js
// 📂 styles/global.css
html {
  --background: white;
  --grey-200: #222222;
  --grey-400: #444444;
  --grey-600: #333333;
  --grey-900: #111111;
}

html.dark {
  --background: black;
  --grey-200: #eaeaea;
  --grey-400: #acacac;
  --grey-600: #ffffff;
  --grey-900: #fafafa;
}
```

- Imposta le variabili sull'elemento `HTML` radice per essere ambito globalmente.
- Una variabile CSS è una proprietà che inizia con due trattini, `--` ad esempio, `--background`.
- Per semplicità, ci atterremo alla palette di grigi minima sopra.

Il primo cambiamento visivo che faremo è aggiungere le seguenti dichiarazioni di stile `color` e `background` all'elemento `body`:

```js
// 📂 styles/global.css
body {
  color: var(--grey-600);
  background: var(--background);
}
```

Con questo cambiamento apparentemente semplice, dovremmo ora avere il colore del testo e lo sfondo del `body` che reagiscono al clic del toggle.

<figure>
    <img src="images/ch1/CleanShot%202023-05-02%20at%2007.51.51.png" width="70%" alt="Modalità scura attivata" align="center">
    <figcaption><em>Modalità scura attivata</em></figcaption>
    <br><br><br>
</figure>

Infine, aggiorna i link di navigazione in `NavigationBar` per riflettere le preferenze del tema:

```css
/* 📂 src/components/NavigationBar.astro */
<style>
  /* ... */
  a {
    color: var(--grey-400);
    padding: 0.5rem 1rem;
    border-radius: 10px;
    text-decoration: none;
  }

  a:hover {
    color: var(--grey-900);
  }
</style>
```

<figure>
    <img src="images/ch1/CleanShot%202023-05-02%20at%2007.55.56.png" width="70%" alt="Link di navigazione stilizzati per la modalità scura" align="center">
    <figcaption><em>Link di navigazione stilizzati per la modalità scura</em></figcaption>
    <br><br><br>
</figure>

## Accesso agli oggetti client globali

Domanda! 🙋🏼

Dove dovremmo accedere agli oggetti globali come `window.localStorage`? All'interno del frontmatter di un componente Astro o in un `<script>` interattivo?

A questo punto, spero che la risposta alla domanda sia chiara dagli esempi precedenti.

Poiché Astro viene eseguito sul server, tentare di accedere a una proprietà `window` all'interno del frontmatter di un componente risulterà in un errore.

```css
---
{/** ❌ questo fallirà con l'errore: window is undefined **/}
 const value = window.localStorage.getItem("value")
---
```

Per accedere alle proprietà `window`, abbiamo bisogno che lo script venga eseguito sul client, cioè nel browser. Quindi, dobbiamo sfruttare uno o più script lato client.

Un buon caso d'uso per questo è ricordare la scelta del tema dell'utente.

Se gli utenti alternano il loro tema da chiaro a scuro e aggiornano il browser, perdono lo stato del tema selezionato.

Che ne dici di salvare questo stato nella memoria locale del browser e ripristinare il tema selezionato al momento dell'aggiornamento?

Bene, facciamolo!

Ecco i primi passaggi che faremo:

- Afferra lo stato attuale del tema, cioè chiaro o scuro, quando viene cliccato il toggle del tema.
- Salva il valore del tema nella memoria locale del browser nella forma:
  ```ts
  {
    COLOUR_MODE: "LIGHT" | "DARK";
  }
  ```

Ecco il codice tradotto:

```html
<!-- 📂 src/components/ThemeToggler.astro -->
<script>
  const DARK_THEME_CLASS = "dark";
  /** Rappresenta la chiave della memoria locale con una variabile */
  const COLOUR_MODE = "COLOUR_MODE";
  /** Rappresenta i valori della memoria locale con variabili */
  const LIGHT_THEME = "LIGHT";
  const DARK_THEME = "DARK";
  /** ... **/
  toggle.addEventListener("click", () => {
    /** ... */
    /** Ottieni la modalità del tema corrente, cioè chiaro o scuro */
    const colourMode = rootEl.classList.contains(DARK_THEME_CLASS)
      ? DARK_THEME
      : LIGHT_THEME;

    /** Salva il tema corrente nella memoria locale   */
    window.localStorage.setItem(COLOUR_MODE, colourMode);
  });
</script>
```

Abbiamo salvato il tema nella memoria locale ma dobbiamo ora impostare il tema attivo non appena la pagina viene caricata e lo `script` viene eseguito.

Ecco il codice annotato necessario per ottenere questo:

```html
<!-- 📂 src/components/ThemeToggler.astro -->
<script>
  {
    /**... **/
  }
  const getInitialColourMode = () => {
    /** Ottieni la modalità colore dalla memoria locale **/
    const previouslySavedColourMode = window.localStorage.getItem(COLOUR_MODE);
    if (previouslySavedColourMode) {
      return previouslySavedColourMode;
    }
    /** L'utente preferisce la modalità scura, ad esempio, tramite un sistema operativo o un'impostazione dell'utente? */
    if (window.matchMedia("(prefers-color-scheme: dark)").matches) {
      return DARK_THEME;
    }
    /** Predefinito al tema chiaro */
    return LIGHT_THEME;
  };
  /** Ottieni la modalità colore iniziale */
  const initialColourMode = getInitialColourMode();
  const setInitialColourMode = (mode: string) => {
    if (mode === LIGHT_THEME) {
      rootEl.classList.remove(DARK_THEME_CLASS);
    } else {
      rootEl.classList.add(DARK_THEME_CLASS);
    }
  };
  /** Imposta la modalità colore iniziale non appena lo script viene eseguito */
  setInitialColourMode(initialColourMode);
  {
    /**... **/
  }
</script>
```

Ora, prova questo. Prima, alterna il tema e aggiorna per vedere la scelta del tema preservata!

## La magia degli script

Gli script lato client aggiunti tramite un `<script>` possono sembrare il tuo tipico Javascript vanilla JS, ma sono più capaci in modi specifici.

Il punto più cruciale è che Astro elabora questi. Questo significa che all'interno di un `<script>`, possiamo importare altri script o importare pacchetti npm, e Astro risolverà e impacchetterà lo script per l'uso nel browser.

```html
<script>
  /** ✅ importazione valida del pacchetto **/
  import { titleCase } from "title-case";

  const title = titleCase("string");

  alert(title);
</script>
```

```html
/** ✅ riferimento valido allo script **/
<script src="path-to-script.js" />
```

Un altro punto cruciale è che il `<script>` supporta completamente Typescript. Ad esempio, nella nostra soluzione, abbiamo digitato il parametro per la funzione `setInitialColourMode`:

```ts
// mode è di tipo string
const setInitialColourMode = (mode: string) => {
  ...
};
```

Non dobbiamo sacrificare la sicurezza dei tipi all'interno degli elementi `<script>` lato client e possiamo continuare a scrivere codice Typescript standard. Astro rimuoverà i tipi al momento della build e servirà solo il Javascript elaborato al browser.

Ecco un riepilogo di ciò che fa Astro:

- I pacchetti `NPM` e i file locali possono essere importati e verranno impacchettati.
- Typescript è completamente supportato all'interno del `<script>`.
- Se un singolo componente `Astro` con un `<script>` viene utilizzato più volte su una pagina, il `<script>` viene elaborato e incluso solo una volta.
- Astro elaborerà e inserirà lo script nell'`<head>` della pagina con un attributo `type=module`.
- ❗️L'implicazione di `type=module` è che il browser differirà lo script, cioè lo caricherà in parallelo e **lo eseguirà solo dopo** che la pagina è stata analizzata.

## Sfruttare gli script inline

Per impostazione predefinita, Astro elabora gli `<script>`. Tuttavia, per escludere l'elaborazione predefinita degli script di Astro, possiamo passare una direttiva `is:inline` come mostrato di seguito:

```ts
<script is:inline>
  // Le importazioni non verranno elaborate // Typescript non supportato per
  impostazione predefinita // Lo script verrà aggiunto così com'è, ad esempio,
  più volte se il componente viene utilizzato più di una volta su una pagina.
</script>
```

Nel mondo reale, ci rendiamo rapidamente conto che le impostazioni predefinite non soddisfano sempre ogni requisito del progetto.

Ad esempio, considera il flash non stilizzato del contenuto quando aggiorniamo la nostra home page. Per un utente che ha scelto il tema scuro in precedenza, aggiornare la pagina mostra contenuti renderizzati a tema chiaro prima di passare a scuro dopo che lo script è stato analizzato.

<figure>
    <img src="images/ch1/CleanShot%202023-05-03%20at%2003.24.42.png" width="70%" alt="Transizione dei contenuti a tema chiaro visualizzati con il throttling 3G regolare." align="center">
    <figcaption><em>Transizione dei contenuti a tema chiaro visualizzati con il throttling 3G regolare.</em></figcaption>
    <br><br><br>
</figure>

Questo accade perché ripristiniamo il tema scelto dall'utente solo dopo che l'HTML della pagina è stato analizzato, cioè il comportamento predefinito degli script elaborati da Astro.

Per prevenire questo, utilizzeremo la direttiva `is:inline`, che renderà lo script bloccante, cioè eseguito immediatamente e interrompe l'analisi fino al completamento.

Poiché gli script con l'attributo `is:inline` non vengono elaborati, verranno aggiunti più volte se utilizzati in componenti riutilizzabili che appaiono più di una volta sulla pagina.

Quindi, andiamo avanti e spostiamo il bit di codice di ripristino del tema in `Main.astro`, perché il layout `Main` è incluso solo una volta per pagina.

Faremo anche in modo di aggiungerlo all'interno dell'`<head>` del layout, come mostrato di seguito:

```html
<!-- 📂 src/layouts/Main.astro -->
<head>
  <!-- ... -->
  <!-- 👀 aggiungi is:inline -->
  <script is:inline>
    const DARK_THEME_CLASS = "dark";
    const COLOUR_MODE = "COLOUR_MODE";
    const LIGHT_THEME = "LIGHT";
    const DARK_THEME = "DARK";
    const rootEl = document.documentElement;
    const getInitialColourMode = () => {
      /** ... */
    };
    const initialColourMode = getInitialColourMode();
    // 👀 rimuovi il tipo string su mode
    const setInitialColourMode = (mode) => {
      /** ... */
    };
    /** Imposta la modalità colore iniziale non appena lo script viene eseguito */
    setInitialColourMode(initialColourMode);
  </script>
</head>
```

Stiamo esplicitamente aggiungendo questo all'`<head>` perché Astro non elaborerà lo script `is:inline`. Di conseguenza, non verrà spostato nell'`head` da Astro.

Fai attenzione con `is:inline` poiché rimuove la natura non bloccante predefinita degli script. Ma è ideale per questo caso d'uso.

Apri i tuoi strumenti di sviluppo e limita la rete. Quindi vai avanti e aggiorna dopo aver alternato la modalità scura. Dovremmo aver eliminato il flash del contenuto non stilizzato!

<figure>
    <img src="images/ch1/CleanShot%202023-05-11%20at%2007.30.21@2x.png" width="70%" alt="Limitare la rete tramite gli strumenti di sviluppo di Chrome." align="center">
    <figcaption><em>Limitare la rete tramite gli strumenti di sviluppo di Chrome.</em></figcaption>
    <br><br><br>
</figure>

## Selettori globali negli script

Comprendere come Astro elabora lo `<script>` nei nostri componenti ci aiuta a prendere decisioni informate.

Sappiamo che lo `<script>` verrà infine impacchettato e iniettato nell'`<head>` della nostra pagina.

Tuttavia, considera il nostro selettore per registrare i clic del toggle del tema:

```ts
// 📂 src/components/ThemeToggler.astro
const toggle = document.querySelector("button");
```

Il problema con questo codice apparentemente innocuo è che `document.querySelector` restituirà il primo elemento che corrisponde al selettore, un elemento button.

Questo verrà selezionato se aggiungiamo un pulsante casuale da qualche parte sulla pagina prima del nostro pulsante di toggle del tema.

```js
// 📂 src/layouts/Main.astro
<button> Dona in beneficenza </button>
<Nav />

//...
```

Questo pulsante, che non ha nulla a che fare con il toggle del tema, sarà ora responsabile dell'alternanza del tema dell'utente.

Cliccando su "dona in beneficenza" ora alterna il tema. Questo è inaccettabile.

La lezione qui è di essere consapevoli dei tuoi selettori DOM e di essere specifici dove possibile, ad esempio, tramite id o classi:

```js
document.querySelector("#some-unique-id");
```

Rifattorizziamo la nostra soluzione per utilizzare un attributo di dati.

```html
<!-- 📂 src/components/ThemeToggler.astro -->
<button aria-label="Theme toggler" data-theme-toggle>
  <!-- ... -->
</button>

<script>
  /** 👀 Guarda qui */
  const toggle = document.querySelector("[data-theme-toggle]");
  // ...
</script>
```

Con il selettore più specifico, solo un elemento con l'attributo di dati `theme-toggle` verrà selezionato, lasciando `<button> Dona in beneficenza </button>` fuori dai nostri affari di toggle del tema.

## Pagine markdown

Abbiamo stabilito che non tutti i tipi di file sono pagine valide in Astro. Abbiamo visto i componenti Astro come pagine, ma permettimi di presentarti le pagine markdown!

Il markdown[^5] è un linguaggio di markup popolare e facile da usare per creare testo formattato. Sono sicuro che mia nonna non conosce il markdown, quindi è più sicuro dire che è un formato di testo famoso tra gli sviluppatori.

Non sorprende che Astro supporti la creazione di pagine tramite markdown. Quindi, mettiamo questo alla prova.

Creeremo due nuove pagine per sostituire i nostri link di navigazione morti `Filosofie` e `Oltre la tecnologia`.

<figure>
    <img src="images/ch1/CleanShot%202023-05-02%20at%2010.50.19@2x.png" width="70%" alt="I link di navigazione morti." align="center">
    <figcaption><em>I link di navigazione morti.</em></figcaption>
    <br><br><br>
</figure>

Crea la prima pagina in `src/pages/philosophies.md` con il seguente contenuto:

```md
- 5X **Maratoneta**
- Medaglia d'oro olimpica
- Modello di moda
- Proprietario di un ristorante con stelle Michelin
- Consigliere del vicepresidente
```

Crea la seconda pagina in `src/pages/beyond-tech.md` con il seguente contenuto:

```md
- Essere presenti e **godersi il momento**
- Essere guidati dai valori
- La salute è _ricchezza_
- Essere deliberati
- Ridere a crepapelle
```

Questi file sono scritti in sintassi markdown[^6].

Come con le pagine dei componenti Astro, le pagine markdown vengono infine compilate in pagine `HTML` standard renderizzate nel browser. Viene utilizzato anche lo stesso routing basato su file. Ad esempio, per accedere alle pagine `philosophies` e `beyond-tech`, visita rispettivamente i percorsi `/philosophies` e `/beyond-tech`.

<figure>
    <img src="images/ch1/CleanShot%202023-05-03%20at%2002.42.23.png" width="70%" alt="La pagina delle filosofie." align="center">
    <figcaption><em>La pagina delle filosofie.</em></figcaption>
    <br><br><br>
</figure>

## Navigare tra le pagine

Navigare tra le pagine in Astro non richiede una bacchetta magica. Sorpresa!

Astro utilizza l'elemento standard `<a>` per navigare tra le pagine. Questo ha senso poiché ogni pagina è una pagina `HTML` separata.

Aggiorniamo i link di navigazione per puntare alle nuove pagine markdown come mostrato di seguito:

```html
<!-- 📂 NavigationBar.astro -->

<li>
  <a href="/">Home</a>
</li>

<li>
  <a href="/philosophies">Filosofie</a>
</li>

<li>
  <a href="/beyond-tech">Oltre la tecnologia</a>
</li>
```

Cliccando su uno di questi link dovremmo ora portarci alle loro pagine appropriate.

## Layout markdown

Ammettiamolo, non vinceremo nessun premio di design per le nostre attuali pagine markdown. Questo perché sembrano fuori posto e non condividono lo stesso layout della nostra pagina esistente. Possiamo risolvere questo?

Probabilmente hai capito che faccio domande e poi fornisco risposte. Va bene, mi hai beccato. Quindi, questo è il mio trucco per farti pensare a un problema, anche se brevemente, prima di spiegare la soluzione.

Che ci crediate o no, il frontmatter dei componenti Astro è stato ispirato dal markdown! La sintassi markdown originale supporta il frontmatter per fornire metadati sul documento. Ad esempio, potremmo aggiungere un metadato `title` come mostrato di seguito:

```ts
---
title: Comprendere Astro
---
```

Questa è una grande notizia perché Astro sfrutta questo per fornire layout per le pagine markdown!

Invece della pagina _così noiosa che non posso sopportarla_, possiamo utilizzare un layout per portare alcune strutture riutilizzabili a tutte le nostre pagine markdown.

Iniziamo.

Con le pagine markdown di Astro, possiamo fornire layout per una pagina markdown fornendo un metadato di layout nel frontmatter come mostrato di seguito:

```ts
---
layout: path-to-layout
---
```

Innanzitutto, riutilizziamo lo stesso layout `Main` aggiungendo quanto segue a entrambe le pagine markdown:

```ts
// aggiungi in cima alle pagine Markdown.
---
layout: ../layouts/Main.astro
---
```

Le pagine markdown dovrebbero ora riutilizzare il nostro layout esistente con la tematizzazione, la navigazione e il footer tutti impostati!

<figure>
    <img src="images/ch1/CleanShot%202023-05-03%20at%2004.40.15.png" width="70%" alt="Utilizzare il layout Main nelle pagine markdown." align="center">
    <figcaption><em>Utilizzare il layout Main nelle pagine markdown.</em></figcaption>
    <br><br><br>
</figure>

Poiché `Main.astro` include i nostri file `global.css`, andiamo avanti e forniamo alcuni stili globali predefiniti per i paragrafi e le liste:

```css
 {
  /** 📂 src/styles/global.css **/
}
p,
li {
  font-size: 1rem;
  color: var(--gray-400);
  opacity: 0.8;
}

li {
  margin: 1rem 0;
}
```

<figure>
    <img src="images/ch1/CleanShot%202023-05-11%20at%2007.51.10@2x.png" width="70%" alt="Gli stili globali delle liste sono ora applicati alle pagine Markdown." align="center">
    <figcaption><em>Gli stili globali delle liste sono ora applicati alle pagine Markdown.</em></figcaption>
    <br><br><br>
</figure>

Dovremmo ora avere questi stili che prendono effetto sulle nostre pagine markdown! La vita non è migliore con i componenti layout condivisi? 😉

## Composizione dei layout

I layout sono componenti Astro, il che significa che possiamo comporli, cioè renderizzare un layout in un altro.

Ad esempio, creiamo un layout separato `Blog.astro` che compone il nostro layout base `Main.astro`.

```js
// 📂 src/layouts/Blog.astro
---
import Main from "./Main.astro";
---

<Main>
  <slot />
</Main>
```

Comporre i layout in questo modo significa che possiamo riutilizzare tutte le cose buone in `Main.astro` mentre estendiamo `Blog.astro` per includere solo elementi specifici del blog.

La separazione delle preoccupazioni migliora significativamente la leggibilità e costringe ogni layout ad avere una singola responsabilità.

Ora, a questo punto, le pagine markdown hanno lo stesso markup e stili del layout di `Main.astro`. Non abbiamo fatto personalizzazioni.

## Props del componente

Mentre costruiamo componenti riutilizzabili, spesso ci troviamo in situazioni in cui dobbiamo personalizzare determinati valori all'interno di un componente. Ad esempio, considera il `<title>` nel nostro componente layout `Main.astro`:

```js
// 📂 src/layouts/Main.astro
<title>Astro</title>
```

Un `title` hardcoded su ogni pagina in cui viene utilizzato il layout `Main` è ridicolo.

Per favorire la riutilizzabilità, i componenti possono accettare proprietà. Queste sono comunemente note come **props**.

I props vengono passati ai componenti come attributi.

```js
<Main title="Some title" />
```

I valori dei props vengono quindi accessi tramite `Astro.props`. Questo è meglio spiegato con un esempio.

Vai avanti e aggiorna `Main` per accettare un prop `title` come mostrato di seguito:

```js
// 📂 src/layouts/Main.astro
---
// ...
const { title } = Astro.props;
---

<html lang="en">
  <head>
    {/** ... **/}
    {/** 👀 guarda qui **/}
    <title>{title}</title>
  </head>
     {/** ... **/}
</html>
```

Per applicare i controlli di Typescript, definisci l'alias di tipo `Props` o l'interfaccia.

```js
// Uno dei due è valido
type Props = {
  title: string,
};

interface Props {
  title: string;
}
```

Per semplicità, mi atterrò a un alias di tipo per il layout `Main`:

```js
// 📂 src/layouts/Main.astro
---
type Props = {
  title: string
}

const { title } = Astro.props;
---
// ...
```

Con il tipo dichiarato, avremo errori di Typescript nei file in cui abbiamo utilizzato `<Main>` senza il prop `title` richiesto.

<figure>
    <img src="images/ch1/CleanShot%202023-05-03%20at%2006.01.52.png" width="70%" alt="Errore di props del titolo non valido." align="center">
    <figcaption><em>Errore di props del titolo non valido.</em></figcaption>
    <br><br><br>
</figure>

Aggiorna le pagine `index.astro` e `Blog.astro` per passare un prop `title` a `Main`:

```js
// 📂 src/layouts/index.astro
<Main title="Frau Katarina">
{/* ... */}
```

```js
// 📂 src/layouts/Blog.astro
<Main title="Frau Katarina | Blog">
{/* ... */}
```

## Sfruttare le proprietà del frontmatter markdown

Tutte le pagine markdown nella nostra applicazione avranno un titolo, un sottotitolo e un poster. Fortunatamente, un ottimo modo per rappresentare questi è tramite le proprietà del frontmatter.

Aggiorna le pagine markdown per includere ora queste proprietà, come mostrato di seguito.

`📂 src/pages/beyond-tech.md`:

```md
---
layout: ../layouts/Blog.astro
poster: "/images/road-trip.jpg"
title: "Oltre la tecnologia"
subtitle: "Gli esseri umani sono multifaccettati. Oltre la tecnologia, mi dedico a quanto segue:"
---

...
```

`📂 src/pages/philosophies.md`:

```md
---
layout: ../layouts/Blog.astro
poster: "/images/philosophies.jpg"
title: "Le mie filosofie guida"
subtitle: "Queste sono le filosofie che guidano ogni decisione e azione che prendo."
---

...
```

Nota che `poster` punta ai percorsi delle immagini. Questi percorsi fanno riferimento alla directory `public`. Quindi `/images/philosophies.jpg` punta a un'immagine in `public/images/philosophies.jpg`.

Se stai seguendo il codice, sentiti libero di scaricare qualsiasi immagine da Unsplash e spostarla nella directory `public`.

Aggiungere metadati alle nostre pagine markdown non ci fa bene se non possiamo usarli.

Fortunatamente, i layout markdown hanno un superpotere unico: possono accedere al frontmatter markdown tramite `Astro.props.frontmatter`.

Andiamo avanti e gestiamo questo globalmente nel nostro componente layout `Blog.astro`. Di seguito è riportata la sezione dello script del componente:

```ts
// 📂 src/layouts/Blog.astro
---
// importa l'utilità di tipo per i props del layout markdown
import type { MarkdownLayoutProps } from "astro";
// importa il layout base: Main.astro
import Main from "./Main.astro";

// definisci il tipo Props
type Props = MarkdownLayoutProps<{
  // Definisci le proprietà del frontmatter previste qui
  title: string;
  poster: string;
  subtitle: string;
}>;

// ottieni le proprietà dal frontmatter markdown
const { poster, title, subtitle } = Astro.props.frontmatter;
---
```

- Il tipo di utilità `MarkdownLayoutProps` accetta un generico e restituisce il tipo per tutte le proprietà disponibili per un layout markdown. Quindi sentiti libero di ispezionare l'intera forma[^7].
- `MarkdownLayoutProps` accetta la nostra definizione del tipo di proprietà del frontmatter come generico, cioè `title`, `poster` e `subtitle`. Queste sono le proprietà che abbiamo aggiunto nel frontmatter delle nostre pagine Markdown.
- `type Props = ...` o `interface Props {}` è il modo in cui forniamo i tipi per un componente Astro.
- L'ultima riga decompone le proprietà da `Astro.props.frontmatter` con il pieno supporto di Typescript.

Aggiorna ugualmente il markup del layout per renderizzare l'immagine, il titolo e il sottotitolo:

```astro
<!-- 📂 src/layouts/Blog.astro -->
<main>
  <figure class="figure">
    <img
      src={poster}
      alt=""
      width="100%"
      height="480px"
      class="figure__image"
    />
    <figcaption class="figure__caption">
      Immagine del poster per {title.toLowerCase()}
    </figcaption>
  </figure>

  <h1>{title}</h1>
  <h2>{subtitle}</h2>

  <slot />
</main>

<style>
  h1 + h2 {
    margin-bottom: 3rem;
  }

  .figure {
    margin: 0;
  }

  .figure__image {
    max-width: 100%;
    border-radius: 10px;
  }

  .figure__caption {
    font-size: 0.9rem;
  }
</style>
```

La maggior parte del markup è probabilmente standard. Tuttavia, nota la chiamata `title.toLowerCase()` per la didascalia dell'immagine del poster. Questo è possibile perché qualsiasi espressione JavaScript valida può essere valutata all'interno delle parentesi graffe `{ }` nel markup del componente.

Le nostre pagine markdown avranno ora titoli stilizzati, sottotitoli e immagini del poster! Con tutto questo gestito in un unico posto, il layout markdown.

<figure>
    <img src="images/ch1/CleanShot%202023-05-03%20at%2005.19.26.png" width="70%" alt="La pagina Markdown completamente formata." align="center">
    <figcaption><em>La pagina Markdown completamente formata.</em></figcaption>
    <br><br><br>
</figure>

## Stato di navigazione interattivo

Ora che siamo esperti nella gestione degli script interattivi in Astro, andiamo avanti e assicuriamoci di stilizzare i nostri link di navigazione attivi in modo diverso.

Come con tutte le cose di programmazione, ci sono diversi modi per ottenere questo, ma andremo avanti e lo scriveremo.

```html
<!-- 📂 src/components/NavigationBar.astro -->
<script>
  const { pathname } = window.location;
  const activeNavigationElement = document.querySelector(
    `nav a[href="${pathname}"]`
  );

  if (activeNavigationElement) {
    activeNavigationElement.classList.add("active");
  }
</script>
```

- Ottieni il `pathname` dall'oggetto `location`. Questo sarà nella forma `"/beyond-tech"`, `"/philosophies` o `"/"`.
- Poiché il `pathname` corrisponde all'`href` sull'elemento anchor tag, possiamo selezionare l'anchor tag attivo tramite: `` document.querySelector(`nav a[href="${pathname}"]`). ``
- Infine, aggiungiamo la classe `active` all'anchor tag attivo.

Infine, aggiungi lo stile rilevante per il tag attivo:

```css
/* 📂 src/components/NavigationBar.astro */
<style>
  /* ... */
 a.active {
  background: var(--grey-900);
  color: var(--background);
 }
</style>
```

Viola! Dovremmo ora avere il tag anchor attivo stilizzato in modo diverso.

<figure>
    <img src="images/ch1/CleanShot%202023-05-03%20at%2009.44.02.png" width="70%" alt="Stili del tag anchor attivo." align="center">
    <figcaption><em>Stili del tag anchor attivo.</em></figcaption>
    <br><br><br>
</figure>

## Composizione dei componenti

Il nostro primo sguardo alla composizione dei componenti è stato con i layout `Main` e `Blog`. Portiamolo oltre.

Il nostro obiettivo è creare un set di carte diverse ma identiche. Ogni carta funge da link a un blog e avrà un titolo e un gradiente di sfondo.

<figure>
    <img src="images/ch1/CleanShot%202023-05-04%20at%2009.44.58.png" width="70%" alt="Il layout finale della carta che costruiremo." align="center">
    <figcaption><em>Il layout finale della carta che costruiremo.</em></figcaption>
    <br><br><br>
</figure>

Per ottenere questo, avremo un componente `Cards.astro` che renderizza più componenti `Card.astro`.

<figure>
    <img src="images/ch1/b.png" width="70%" alt="La composizione della carta visualizzata." align="center">
    <figcaption><em>La composizione della carta visualizzata.</em></figcaption>
    <br><br><br>
</figure>

Iniziamo creando `Card.astro`.

Definisci i props rilevanti del componente e il markup rilevante come mostrato di seguito:

```js
// 📂 src/components/Card.astro
---
{/** Esporta l'alias di tipo Props **/}
export type Props = {
  to: string;
  title: string;
  gradientFrom: string;
  gradientTo: string;
};

// Ottieni i props del componente da Astro.props
const { title, to } = Astro.props;
---
```

```astro
<a href={to} class="card">
  <div class="card__inner">
    <div class="card__title">{title}</div>
    <!-- Renderizza la freccia tramite il nome dell'entità HTML: → = &rarr;-->
    <div class="card__footer">&rarr;</div>
  </div>
</a>

<style>
  .card {
    /** variabile CSS locale riutilizzata di seguito */
    --radius: 10px;

    padding: 4px;
    border-radius: var(--radius);
    text-decoration: none;
    transition: all 0.2s ease-in-out;
  }

  .card:hover {
    transform: scale(0.95);
  }

  .card__inner {
    background: var(--background);
    padding: 1.5rem;
    border-radius: var(--radius);
    display: flex;
    flex-direction: column;
  }

  .card__title {
    font-size: 1.2rem;
    color: var(--grey-900);
    font-weight: 500;
    line-height: 1.75rem;
  }

  .card__footer {
    padding-top: 2rem;
    font-size: 1.2rem;
    color: var(--grey-900);
    margin: auto 0 0 auto;
  }
</style>
```

Ora, vai avanti e crea il componente `Cards.astro` come segue:

```js
// 📂 src/components/Cards.astro
---
// Importa il componente Card
import Card from "./Card.astro";
// Importa il tipo Props di Card
import type { Props as CardProp } from "./Card.astro";

// Definisci i Props per questo componente
type Props = {
  cards: CardProp[]; // accetta un array di CardProps
};

// Recupera il prop cards
const { cards } = Astro.props;
---
```

```html
<div class="cards">
  <!-- Renderizza dinamicamente più componenti Card e diffondi i props della carta richiesti -->
  {cards.map((card) => <Card {...card} />)}
</div>

<style>
  .cards {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  /* Poiché questo è CSS standard, possiamo avere qui le media query */
  @media screen and (min-width: 768px) {
    .cards {
      flex-direction: row;
    }
  }
</style>
```

Per vedere i frutti del nostro lavoro, dobbiamo ora importare e renderizzare `Cards` nella pagina del componente `index.astro`.

```js
// 📂 src/pages/index.astro
---
// ...
import Cards from "../components/Cards.astro";
---
<Main>
  <div class="profile">
   {/** ... **/}
  </div>
  {/** 👀 guarda qui **/}
  <Cards
    cards={[
      {
        title: "Ecco le mie filosofie guida per la vita",
        gradientFrom: "#818cf8",
        gradientTo: "#d8b4fe",
        to: "/philosophies",
      },
      {
        title: "Un riepilogo della mia storia lavorativa",
        gradientFrom: "#fde68a",
        gradientTo: "#fca5a5",
        to: "/work-summary",
      },
      {
        title: "Cosa faccio oltre la tecnologia",
        gradientFrom: "#6ee7b7",
        gradientTo: "#9333ea",
        to: "/beyond-tech",
      },
    ]}
  />
</Main>
```

<figure>
    <img src="images/ch1/CleanShot%202023-05-04%20at%2010.18.23.png" width="70%" alt="Le carte renderizzate." align="center">
    <figcaption><em>Le carte renderizzate.</em></figcaption>
    <br><br><br>
</figure>

Cliccando su uno dei link si punterà alla rispettiva pagina del blog.

Non dimentichiamo di aggiungere la nuova pagina `work-summary.md`:

```js
// 📂 src/pages/work-summary.md
---
layout: ../layouts/Blog.astro
poster: "/images/work-summary.jpg"
title: "Riepilogo del lavoro"
subtitle: "Un riepilogo del mio lavoro:"
---

- VP Engineering at Google
- VP Engineering at Facebook
- VP Engineering at Tesla
- VP Engineering at Amazon
- VP Engineering at Netflix
```

Ecco fatto!

## Il flusso di dati del template

Come abbiamo discusso, i dati nel frontmatter vengono eseguiti sul server e non sono disponibili nel browser.

Mentre abbiamo costruito la nostra applicazione, abbiamo spesso sfruttato i dati nel frontmatter nella sezione del template, come mostrato di seguito:

```js
---
 const data = "Comprendere Astro"
---

//Usa i dati nel template
<h1>{data}</h1>
```

Questo è facile da capire per il nostro sito statico. Sappiamo che questo verrà infine compilato in HTML.

Tuttavia, considera un markup più robusto che include elementi `<style>` e `<script>`. Come facciamo a fare riferimento ai dati dal frontmatter in queste sezioni di markup?

```js
---
 const data = "Comprendere Astro"
---

// ✅ Usa i dati nel template
<h1>{data}</h1>

// stili
<style>
 {/** ❌fare riferimento ai dati qui fallirà */}
</style>

// script
<script>
{/** ❌fare riferimento ai dati qui fallirà */}
 console.log(data)
</script>
```

Una risposta è tramite la direttiva di template `define:vars`.

`define:vars` passerà le nostre variabili dal frontmatter nello `<script>` o `<style>` lato client. È importante notare che solo i valori serializzabili JSON funzionano qui.

Mettiamo questo alla prova.

Dobbiamo fare riferimento alle variabili `gradientFrom` e `gradientTo` passate come props nel nostro `<style>`.

Innanzitutto, per rendere le variabili disponibili all'interno di `<style>`, andremo avanti e utilizzeremo `define:vars` come mostrato di seguito:

```js
// 📂 src/components/Card.astro
---
const { title, to, gradientFrom, gradientTo } = Astro.props;
// ...
---

<style define:vars={{gradientFrom, gradientTo }}>
  {/** ... **/}
</style>
```

`define:vars` accetta un oggetto di variabili che vogliamo disponibili all'interno di `<style>`.

Le variabili sono definite ma non ancora utilizzate!

Ora, possiamo fare riferimento alle variabili tramite proprietà personalizzate (alias variabili css) come mostrato di seguito:

```css
/** 📂 src/components/Card.astro **/
<style define:vars={{gradientFrom, gradientTo }}>
  /** 👀 guarda qui **/
  .card {
    background-image: linear-gradient(
      to right,
      var(--gradientFrom),
      var(--gradientTo)
    );
  }
 /** ... **/
</style>
```

E voilà!

Le nostre carte sono ora più belle che mai.

<figure>
    <img src="images/ch1/CleanShot%202023-05-04%20at%2010.45.36.png" width="70%" alt="Applicare gradienti dinamici alle carte." align="center">
    <figcaption><em>Applicare gradienti dinamici alle carte.</em></figcaption>
    <br><br><br>
</figure>

## Il lato oscuro di define:vars

Abbiamo visto `define:vars` tornare utile per utilizzare variabili dal frontmatter di un componente Astro. Tuttavia, fai attenzione quando usi `define:vars` con gli script.

Usare `define:vars` con un `<script>` è simile a usare la direttiva `is:inline`.

Astro non impacchetterà lo script e verrà aggiunto più volte se lo stesso componente viene renderizzato più di una volta su una pagina.

Ecco un esempio per chiarire questo.

In `Card.astro` vai avanti e aggiungi un `<script>` con la direttiva `define:vars` come segue:

```js
/** 📂 src/components/Card.astro **/
<script define:vars={{ gradientFrom }}>console.log(gradientFrom);</script>
```

Ispeziona gli elementi tramite gli strumenti di sviluppo. Noterai che lo `<script>` è inline e non elaborato, cioè proprio come lo abbiamo scritto, a parte essere avvolto in una funzione di esecuzione immediata (IIFE).

<figure>
    <img src="images/ch1/CleanShot%202023-05-04%20at%2012.07.32.png" width="70%" alt="Gli script inline." align="center">
    <figcaption><em>Gli script inline.</em></figcaption>
    <br><br><br>
</figure>

Lo script viene anche aggiunto tre volte, con un valore diverso di `gradientFrom` per ogni carta renderizzata.

Con gli script, una soluzione migliore (tranne che il comportamento inline è ideale per il tuo caso d'uso) è passare i dati dal frontmatter del componente all'elemento renderizzato tramite attributi `data-` e quindi accedere a questi tramite Javascript.

Ad esempio, possiamo riscrivere la soluzione precedente come mostrato di seguito:

```astro
---
---

<a href={to} class="card" data-gradientfrom={gradientFrom}> ... </a>
...
<script>
  const card = document.querySelector(".card");

  // restringi il tipo di card a HTMLElement per accedere a ".dataset"
  if (card instanceof HTMLElement) {
    // accedi ai dati in dataset.gradientfrom
    console.log(card.dataset.gradientfrom);
  }
</script>
```

Nota che questo è un esempio artificioso e recupera solo il primo elemento della carta con i relativi dati `gradientfrom`. Tuttavia, questo dimostra come prevenire comportamenti indesiderati con `define:vars` negli `<script>`.

## Caricare più file locali

Andiamo avanti e creiamo una nuova directory `blog` per contenere alcune altre pagine markdown. Le pagine e il loro contenuto sono mostrati di seguito:

`📂 pages/blogs/rust-javascript-tooling.md` :

```md
---
layout: "../../layouts/Blog.astro"
poster: "/images/adventure.jpg"
title: "Perché Rust è il futuro degli strumenti Javascript"
subtitle: "Come creare esperienze di sviluppo veloci e rapide."
---

- Rust è veloce
- Sì, è veloce
- Considerato il nuovo C++
- Ho menzionato che è piuttosto veloce?
```

`📂 pages/blogs/sleep-more.md` :

```md
---
layout: "../../layouts/Blog.astro"
poster: "/images/sleeping-cat.jpg"
title: "Perché dovresti dormire di più"
subtitle: "Il sonno è ottimo per te. Ecco perché:"
---

- Dormi
- Dormi di più
- Dormi un po' di più
```

`📂 pages/blogs/typescript-new-javascript.md ` :

```md
---
layout: "../../layouts/Blog.astro"
poster: "/images/coding.jpg"
title: "Typescript è il nuovo Javascript"
subtitle: "Typescript sta diventando uno standard per lo sviluppo web in questi giorni:"
---

- Sicurezza dei tipi
- Sicurezza dei tipi!
- Ancora più sicurezza dei tipi!
```

Il nostro obiettivo è elencare questi titoli di blog sulla nostra home page. Un modo per farlo sarebbe renderizzare manualmente tutti gli elementi di link in `index.astro`:

```html
<!-- 📂 src/pages/index.astro -->
...
<main>
  ...
  <div class="featured-blogs">
    <h3 class="featured-blogs__title">Blog in evidenza</h3>
    <p class="featured-blogs__description">
      Articoli di opinione che cambieranno tutto ciò che sai sullo sviluppo web.
    </p>
  </div>

  <ol class="blogs">
    <li class="blogs__list">
      <a href="blogs/typescript-new-javascript" class="blog__link"
        >Typescript è il nuovo Javascript</a
      >
    </li>

    <li class="blogs__list">
      <a href="/blogs/rust-javascript-tooling" class="blog__link"
        >Perché Rust è il futuro degli strumenti Javascript</a
      >
    </li>

    <li class="blogs__list">
      <a href="/blogs/sleep-more" class="blog__link"
        >Perché dovresti dormire di più</a
      >
    </li>
  </ol>
</main>
```

Quindi aggiorna i nostri stili dei componenti:

```html
<!-- 📂 src/pages/index.astro -->
...
<style>
  ... .featured-blogs {
    margin: 0;
    padding: 3rem 0 0 0;
  }
  .featured-blogs__title {
    font-size: 2rem;
    color: var(--gray-900);
  }

  .featured-blogs__description {
    margin-top: -1.2rem;
  }

  .blogs {
    font-size: 1rem;
    font-weight: 500;
  }

  .blogs__list {
    border-bottom: 1px solid;
    border-color: var(--gray-200);
  }

  .blog__link {
    opacity: 1;
    height: 100%;
    display: block;
    padding: 1rem 0;
    color: var(--gray-200);
    text-decoration: none;
    transition: opacity 0.2s ease-in-out;
  }

  .blog__link:hover {
    opacity: 0.7;
  }
</style>
```

Questo non è necessariamente un approccio sbagliato per ottenere questo risultato. Ora avremo un elenco dei blog, come previsto.

<figure>
    <img src="images/ch1/CleanShot%202023-05-11%20at%2012.52.18@2x.png" width="70%" alt="L'elenco dei blog renderizzato." align="center">
    <figcaption><em>L'elenco dei blog renderizzato.</em></figcaption>
    <br><br><br>
</figure>

Una soluzione migliore è utilizzare `Astro.glob()` per caricare più file.

`Astro.glob()` accetta un singolo parametro `URL` glob dei file che vorremmo importare. `glob()` restituirà quindi un array delle esportazioni dal file corrispondente.

Parlare è economico, quindi mettiamo questo in azione.

Invece di scrivere manualmente l'elenco degli articoli del blog, utilizzeremo `Astro.glob()` per recuperare tutti i post del blog:

```js
// 📂 src/pages/index.astro
---
const blogs = await Astro.glob<{
  poster: string;
  title: string;
  subtitle: string;
}>("../pages/blogs/*.md");
...
---
...
```

- Nota l'argomento passato a `.glob`, cioè `../pages/blogs/*.md`. Questo percorso glob relativo rappresenta tutti i file markdown nella directory `/blogs`.
- Nota anche la digitazione fornita. `.glob` implementa un generico, che in questo caso rappresenta il tipo di oggetto del frontmatter markdown.
  ```js
  {
    poster: string;
    title: string;
    subtitle: string;
  }
  ```

Ora, possiamo sostituire l'elenco manuale con un elenco renderizzato dinamicamente, come mostrato di seguito:

```js
// 📂 src/pages/index.astro
...
  <ol>
    {
      blogs.map((blog) => (
        <li class="blogs__list">
          <a href={blog.url} class="blog__link">
            {blog.frontmatter.title}
          </a>
        </li>
      ))
    }
  </ol>
```

- Renderizza dinamicamente l'elenco dei blog utilizzando la funzione array `.map`.
- `Astro.glob()` restituisce le proprietà markdown, inclusi frontmatter e `url` dove `blog.url` si riferisce al percorso URL del browser per il file markdown.

E voilà! Stesso risultato con un'implementazione molto più pulita.

---

## Distribuire un sito Astro statico

Abbiamo fatto molta strada! Ora, distribuiamo questo bambino nel mondo.

Distribuire un sito web statico è relativamente lo stesso indipendentemente dalla tecnologia utilizzata per creare il sito.

Alla fine della tua build di distribuzione, avremo risorse statiche da distribuire a qualsiasi servizio scegliamo.

<figure>
    <img src="images/ch1/generate-prod-build.png" width="70%" alt="Generare build di produzione." align="center">
    <figcaption><em>Generare build di produzione.</em></figcaption>
    <br><br><br>
</figure>

Una volta fatto questo, dobbiamo collegare un server web statico per servire questo contenuto quando i tuoi utenti visitano il sito distribuito.

NB: un server web statico è un server web che serve contenuti statici. Serve essenzialmente qualsiasi file (ad esempio, HTML, CSS, JS) richiesto dal client.

Questo suddivide il processo di distribuzione di un sito web statico in due:

(1) Crea le risorse di produzione statiche
(2) Servi le risorse statiche tramite un server web statico

Facciamo questi.

### 1. Crea risorse di produzione statiche

Per costruire la nostra applicazione per la produzione, esegui il comando:

```bash
npm run build
```

Questo eseguirà internamente il comando `astro build` e costruirà le risorse statiche di produzione della nostra applicazione.

Per impostazione predefinita, queste risorse esisteranno nella cartella `dist`.

### 2. Servi le risorse statiche tramite un server web statico

Scegliere un server web dipenderà dalla tua scelta. Andrò avanti e spiegherò come utilizzare Netlify. Tuttavia, i passaggi che devi seguire con il tuo provider di server web saranno simili.

Vai su Netlify e crea un account.

<figure>
    <img src="images/ch1/CleanShot%202023-01-25%20at%2004.51.46@2x.png" width="70%" alt="La homepage di Netlify." align="center">
    <figcaption><em>La homepage di Netlify.</em></figcaption>
    <br><br><br>
</figure>

Una volta creato un account e effettuato l'accesso, troverai una sezione manuale per distribuire un sito.

<figure>
    <img src="images/ch1/CleanShot%202023-01-25%20at%2004.56.37@2x.png" width="70%" alt="La dashboard di Netlify." align="center">
    <figcaption><em>La dashboard di Netlify.</em></figcaption>
    <br><br><br>
</figure>

Ora, clicca su `browse to upload` e carica la cartella `dist` contenente le nostre risorse statiche di produzione.

Una volta completato il caricamento, avrai il tuo sito distribuito con un URL pubblico casuale, come mostrato di seguito:

<figure>
    <img src="images/ch1/CleanShot%202023-01-25%20at%2004.57.57@2x.png" width="70%" alt="URL del sito distribuito su Netlify." align="center">
    <figcaption><em>URL del sito distribuito su Netlify.</em></figcaption>
    <br><br><br>
</figure>

Visita l'URL per visualizzare il tuo sito web appena distribuito!

## Il problema delle distribuzioni manuali

Le distribuzioni manuali sono ottime per suddividere concettualmente il processo di distribuzione di un sito web statico.

Tuttavia, nel mondo reale, potresti trovare questo meno ottimale.

La sfida principale qui è che ogni modifica apportata al tuo sito web richiede di costruire l'applicazione e ricaricarla manualmente sul tuo server.

<figure>
    <img src="images/ch1/manual-redeployment.png" width="70%" alt="Ridistribuire manualmente dopo nuove modifiche." align="center">
    <figcaption><em>Ridistribuire manualmente dopo nuove modifiche.</em></figcaption>
    <br><br><br>
</figure>

Questo è un problema ben noto con una soluzione standardizzata. La soluzione
comporta l'automazione dell'intero processo di distribuzione dei siti web statici collegando il tuo sito web a un provider git.

## Automatizzare la distribuzione di un sito web statico

Automatizzare la distribuzione di un sito web statico sembra qualcosa del genere:

**Passo 1**: Scrivi e spingi il tuo codice a un provider Git come GitHub.
**Passo 2**: Collega il progetto GitHub al tuo provider di server web statico, ad esempio, Netlify.
**Passo 3**: Fornisci il comando `build` del tuo sito web e la posizione delle risorse buildate al tuo provider di server web, ad esempio, Netlify.
**Passo 4**: Il tuo provider di server web esegue automaticamente il comando di build e serve le tue risorse statiche.
**Passo 5**: Ogni volta che apporti modifiche al progetto GitHub, il tuo provider di server web rileva le modifiche e riesegue il passo 4, cioè distribuendo automaticamente le modifiche del tuo sito web.

Per vedere questo processo in pratica con Netlify, vai [alla tua dashboard](https://app.netlify.com/start) e collega un provider Git (passo 1).

<figure>
    <img src="images/ch1/CleanShot%202023-01-25%20at%2005.46.08@2x.png" width="70%" alt="Netlify: collegare un provider Git." align="center">
    <figcaption><em>Netlify: collegare un provider Git.</em></figcaption>
    <br><br><br>
</figure>

Andrò avanti a selezionare Github, autorizzare Netlify e selezionare il progetto GitHub (passo 2).

<figure>
    <img src="images/ch1/CleanShot%202023-01-25%20at%2005.47.23@2x.png" width="70%" alt="Netlify: selezionare il progetto Github." align="center">
    <figcaption><em>Netlify: selezionare il progetto Github.</em></figcaption>
    <br><br><br>
</figure>

Una volta selezionato, fornisci le impostazioni per la distribuzione della tua applicazione (Passo 3). Per impostazione predefinita, Netlify suggerirà il `build` e la `directory di pubblicazione`. Controlla questi per assicurarti che non ci siano errori.

<figure>
    <img src="images/ch1/CleanShot%202023-01-25%20at%2005.49.46@2x.png" width="70%" alt="Netlify: comando di build suggerito e directory di pubblicazione." align="center">
    <figcaption><em>Netlify: comando di build suggerito e directory di pubblicazione.</em></figcaption>
    <br><br><br>
</figure>

Clicca su deploy e il tuo sito sarà live in pochi secondi (passo 4).

Per vedere la ridistribuzione dopo una nuova modifica, spingi una nuova modifica al repository git collegato.

## Quanto è veloce il nostro sito Astro?

Astro vanta siti web incredibilmente veloci rispetto a framework come React o Vue.

Mettiamo questo alla prova seguendo i passaggi di seguito:

- Visita il sito web appena distribuito su Chrome.
- Apri gli strumenti di sviluppo di Chrome.
- Vai alla scheda Lighthouse.
- Analizza il caricamento della pagina.

<figure>
    <img src="images/ch1/CleanShot%202023-05-11%20at%2013.42.45@2x.png" width="70%" alt="Analizzare il caricamento della pagina tramite lighthouse." align="center">
    <figcaption><em>Analizzare il caricamento della pagina tramite lighthouse.</em></figcaption>
    <br><br><br>
</figure>

Ecco il mio risultato eseguendo il test:

<figure>
    <img src="images/ch1/CleanShot%202023-05-11%20at%2013.44.24@2x.png" width="70%" alt="Punteggi del 100% di Lighthouse." align="center">
    <figcaption><em>Punteggi del 100% di Lighthouse.</em></figcaption>
    <br><br><br>
</figure>

Se questo fosse un esame scolastico, avremmo appena ottenuto un A+ in prestazioni senza sforzo!

Questo è un sito web veloce!

Sentiti libero di eseguire il test su altre pagine!

## Conclusione

Questo è stato un lungo discorso su Astro! Abbiamo approfondito la costruzione di un progetto e abbiamo appreso una manciata delle capacità di Astro, dall'installazione alla struttura del progetto, alle sfumature degli script inline e, infine, alla distribuzione del progetto.

Perché fermarsi qui? Abbiamo appena grattato la superficie.

[^1]: Per altri editor, consulta il sito ufficiale di Astro [https://docs.astro.build/en/editor-setup/](https://docs.astro.build/en/editor-setup/)
[^2]: Cos'è un file “.d.ts” in Typescript? [https://medium.com/@ohansemmanuel/what-is-a-d-ts-file-in-typescript-2e2d90d58eca](https://medium.com/@ohansemmanuel/what-is-a-d-ts-file-in-typescript-2e2d90d58eca)
[^3]: Come vedremo più avanti, possono essere utilizzati anche nei file .mdx.
[^4]: Non conosci le variabili CSS? Leggi la mia guida [https://medium.com/free-code-camp/everything-you-need-to-know-about-css-variables-c74d922ea855](https://medium.com/free-code-camp/everything-you-need-to-know-about-css-variables-c74d922ea855)
[^5]: Cos'è il Markdown? [https://en.wikipedia.org/wiki/Markdown](https://en.wikipedia.org/wiki/Markdown)
[^6]: La cheatsheet della sintassi markdown [https://www.markdownguide.org/cheat-sheet/](https://www.markdownguide.org/cheat-sheet/)
[^7]: Proprietà del layout markdown: [https://docs.astro.build/en/core-concepts/layouts/#markdown-layout-props](https://docs.astro.build/en/core-concepts/layouts/#markdown-layout-props)
