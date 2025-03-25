# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Capitolo 5: Oh mio React!

Tutto ciò che devi sapere per sviluppare siti web ricchi di contenuti seguendo le migliori pratiche del mondo reale. Questa è una sezione pratica che è meglio seguire scrivendo il codice.

<br /> 
<br />

[![](/images/ch5/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)

<br /> 
<br />

[![](/images/ch5/view-project.png)](https://github.com/understanding-astro/react.dev-astro)

---

## Cosa imparerai

- Stilizzare progetti Astro con Tailwind.
- Diverse soluzioni per l'evidenziazione della sintassi in Astro.
- Sfruttare le collezioni di contenuti per uno sviluppo scalabile e type-safe.
- Capire il routing dinamico in Astro.

---

## Configura il progetto iniziale

Abbiamo passato molto tempo a imparare i dettagli della costruzione di siti web statici con Astro. Quindi, in questo capitolo, non partiremo da zero.

Invece, inizieremo con un progetto statico di base che svilupperemo durante il capitolo.

<figure>
    <img src="images/ch5/project-shell.png" width="70%" alt="Building from a starter project." align="center">
    <figcaption><em>Building from a starter project.</em></figcaption>
    <br><br><br>
</figure>

In questo capitolo, adotteremo un approccio orientato alla soluzione simile a quello dei detective. Il nostro obiettivo è risolvere vari `TODO` sparsi per il progetto iniziale.

<figure>
    <img src="images/ch5/todos.png" width="70%" alt="Solving small isolated problems." align="center">
    <figcaption><em>Solving small isolated problems.</em></figcaption>
    <br><br><br>
</figure>

Il motivo di questo è ignorare i concetti già appresi e concentrarsi sull'apprendimento di nuovi concetti o sul consolidamento di concetti più vecchi tramite la pratica — risolvendo problemi isolati.

Per iniziare, vai avanti e clona il progetto:

```bash
git clone https://github.com/understanding-astro/react.dev-astro.git
```

Poi cambia directory:

```bash
cd react.dev-astro
```

Infine, passa al branch `clean-slate` che ho preparato in modo da poter costruire sistematicamente l'applicazione di base.

```bash
git checkout clean-slate
```

## Installazione delle dipendenze

Vai avanti e installa le dipendenze del progetto tramite il seguente comando:

```bash
npm install
```

Poi installa l'integrazione `react` di Astro:

```bash
npx astro add react
```

Quando richiesto, digita "y" per accettare ogni prompt. "y" significa "sì"!

L'installazione completa aggiungerà tutte le dipendenze rilevanti di react e aggiornerà il file di configurazione del progetto `astro.config.mjs`.

<figure>
    <img src="images/ch5/CleanShot%202023-06-23%20at%2008.11.48.png" width="70%" alt="Installing the React integration and dependencies." align="center">
    <figcaption><em>Installing the React integration and dependencies.</em></figcaption>
    <br><br><br>
</figure>

Infine, vai avanti e installa l'integrazione `mdx`. Descriverò il cosa e il perché più avanti nel capitolo. Per ora, vai avanti e installa l'integrazione eseguendo il seguente comando:

```bash
npx astro add mdx
```

Questo installerà l'integrazione `@astrojs/mdx` e aggiornerà anche il file di configurazione del progetto `astro.config.mjs`.

<figure>
    <img src="images/ch5/CleanShot%202023-06-23%20at%2008.13.42.png" width="70%" alt="Installing the MDX integration." align="center">
    <figcaption><em>Installing the MDX integration.</em></figcaption>
    <br><br><br>
</figure>

Ora esegui l'applicazione:

```bash
npm start
```

Questo eseguirà l'applicazione in una porta locale disponibile, ad esempio, il `localhost:3000` predefinito.

Visita il server locale e troverai l'applicazione di base non stilizzata in esecuzione nel browser come mostrato di seguito:

<figure>
    <img src="images/ch5/CleanShot%202023-06-23%20at%2008.16.14.png" width="70%" alt="The unstyled homepage." align="center">
    <figcaption><em>The unstyled homepage.</em></figcaption>
    <br><br><br>
</figure>

Devo dire che è una pagina dall'aspetto davvero brutto.

Lo sistemeremo subito.

## Stilizzare progetti Astro con Tailwind

Amalo o odialo, il CSS è il modo in cui creiamo applicazioni web belle.

Nel Capitolo Uno, abbiamo scritto gli stili per il sito personale a mano, cioè scrivendo ogni dichiarazione CSS, tuttavia, in questo capitolo, useremo un framework CSS chiamato Tailwind.

Quindi, cos'è Tailwind?

Una definizione eccessivamente semplice sarebbe, Tailwind è il moderno [bootstrap](https://getbootstrap.com/). Non hai mai usato Bootstrap? Allora pensa a Tailwind come a un framework CSS utility-first che fornisce nomi di classi come `flex`, `text-lg`, `items-center` e molti altri che puoi applicare al tuo markup per gli stili.

Tailwind ci permetterà di costruire siti web moderni — velocemente.

### Installazione di Tailwind

Mantieni il progetto in esecuzione nel tuo terminale e apri un'altra scheda del terminale. Esegui il seguente comando di installazione:

```bash
npx astro add tailwind
```

Questo installerà l'integrazione tailwind di Astro nel progetto e aggiornerà la configurazione del progetto.

<figure>
    <img src="images/ch5/CleanShot%202023-06-24%20at%2008.16.12.png" width="70%" alt="Installing the Astro Tailwind integration." align="center">
    <figcaption><em>Installing the Astro Tailwind integration.</em></figcaption>
    <br><br><br>
</figure>

Una volta completata l'installazione, gli stili dell'applicazione esistente prenderanno effetto. Visita l'applicazione sulla tua porta locale per vedere l'applicazione stilizzata.

<figure>
    <img src="images/ch5/CleanShot%202023-06-24%20at%2008.17.17.png" width="70%" alt="The styled application." align="center">
    <figcaption><em>The styled application.</em></figcaption>
    <br><br><br>
</figure>

Che differenza fa lo stile!

Prenditi il tuo tempo e sfoglia le diverse pagine dell'applicazione stilizzata.

### Come funziona Tailwind?

Usare Tailwind in Astro è semplice. Installa l'integrazione Tailwind e fornisci un attributo `class` con le classi utility di Tailwind nel tuo markup del componente.

Ad esempio, considera il testo stilizzato "The library for web and native user interfaces" sulla homepage del progetto:

<figure>
    <img src="images/ch5/CleanShot%202023-07-03%20at%2006.50.11@2x.png" width="70%" alt="The homepage subtitle." align="center">
    <figcaption><em>The homepage subtitle.</em></figcaption>
    <br><br><br>
</figure>

Ora, considera il codice responsabile degli stili:

```js
// pages/index.astro
// ...
<p class="max-w-lg py-1 text-center font-display text-4xl leading-snug text-secondary dark:text-primary-dark md:max-w-full">
  The library for web and native user interfaces
</p>
```

Nell'esempio sopra, le classi applicate sono come mostrato di seguito:

```html
"max-w-lg py-1 text-center font-display text-4xl leading-snug text-secondary
dark:text-primary-dark md:max-w-full"
```

Anche se questo non è un libro su Tailwind, è giusto dare una spiegazione generale di ciò che sta accadendo qui.

Innanzitutto, la maggior parte delle classi utility di Tailwind sono ben nominate e puoi dedurre cosa fanno. Altre potrebbero non esserlo.

Se stai scrivendo codice in VSCode, ti consiglio di installare l'integrazione ufficiale di Tailwind:

<figure>
    <img src="images/ch5/CleanShot%202023-07-03%20at%2006.55.50@2x.png" width="70%" alt="Installing the official VSCode Tailwind plugin." align="center">
    <figcaption><em>Installing the official VSCode Tailwind plugin.</em></figcaption>
    <br><br><br>
</figure>

Se non stai usando VSCode, considera di trovare la tua [configurazione dell'editor](https://tailwindcss.com/docs/editor-setup) nella documentazione ufficiale di Tailwind.

Installare l'integrazione porta molti benefici. Il beneficio importante che vorrei evidenziare qui è che puoi passare il mouse su qualsiasi delle classi utility di Tailwind per vedere il valore esatto della proprietà CSS a cui corrisponde la classe.

Ad esempio, passando il mouse su `max-w-lg` viene visualizzato il valore della proprietà css per la classe utility come mostrato di seguito:

```css
.max-w-lg {
  max-width: 32rem /* 512px */;
}
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-03%20at%2006.58.37@2x.png" width="70%" alt="Hovering over Tailwind classes." align="center">
    <figcaption><em>Hovering over Tailwind classes.</em></figcaption>
    <br><br><br>
</figure>

Questo è molto utile perché ora puoi ispezionare quali classi sono state aggiunte a qualsiasi markup nel progetto!

### Configurazione di Tailwind

Una volta installato Tailwind, viene fornito con il suo tema predefinito.

Non è un brutto tema, tuttavia, quando costruisci progetti, probabilmente vuoi avere il controllo sul tema del progetto.

Nel nostro esempio, vogliamo un tema che modelli il tema della documentazione ufficiale di React.

Per personalizzare Tailwind, possiamo fornire un file `tailwind.config.js` in cui possiamo definire i font del nostro progetto, la palette di colori, la scala dei tipi, i valori del raggio di bordo, i punti di interruzione e molto altro.

Guarda il file `tailwind.config.cjs` nella radice del progetto. Questo è dove avviene la magia della configurazione di tailwind del progetto.

Per ulteriori dettagli sulla personalizzazione di Tailwind, consulta la [documentazione ufficiale](https://tailwindcss.com/docs/theme).

## Alias di importazione di Typescript

Diciamoci la verità, a nessuno piacciono quelle brutte importazioni relative, eh?

```js
import MyComponent from '../../components/MyComponent.astro
```

Ugh!!

Dai, possiamo fare di meglio.

Qui entrano in gioco gli alias di importazione. Il modo più semplice per configurare questo in un progetto Astro è definire gli alias nel file `tsconfig.json`.

Ad esempio, possiamo fare quanto segue:

```js
// 📂 tsconfig.json

{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@components/*": ["src/components/*"],
    }
  }
}
```

Stiamo essenzialmente mappando qualsiasi directory nel percorso di importazione `src/components` a `@components`.

Ora, aspetta.

Il risultato di questo è che possiamo prendere il nostro precedente brutto percorso di importazione e trasformarlo in un'opera d'arte come mostrato di seguito:

```js
// Prima
import MyComponent from '../../components/MyComponent.astro

// Dopo
import MyComponent from '@components/MyComponent.astro'
```

Bello e pulito, vero?

Il motivo per cui lo menziono è che il progetto iniziale è stato configurato per utilizzare gli alias di importazione. Quindi, non confonderti.

Vai avanti e guarda nel file `tsconfig.json` dove troverai i seguenti alias di importazione:

```js
"paths": {
   "@components/*": ["src/components/*"],
   "@layouts/*": ["src/layouts/*"],
   "@utils/*": ["src/utils/*"]
}
```

Prego 😉

## Isole e componenti di pagina collocati

Abbiamo imparato che i tipi di file appropriati nella directory `src/pages` vengono trasformati in pagine HTML.

Tuttavia, cosa succede se abbiamo bisogno di avere alcuni file collocati nella directory `src/pages` senza essere trasformati in pagine `HTML` associate?

<figure>
    <img src="images/ch5/exclude_page_intro.png" width="70%" alt="Colocating files in the pages directory." align="center">
    <figcaption><em>Colocating files in the pages directory.</em></figcaption>
    <br><br><br>
</figure>

Questo può essere utile per collocare test, utility e componenti insieme alle pagine associate.

Bene, c'è una soluzione per questo.

Per escludere un tipo di file di pagina valido nella directory `src/pages` dall'essere compilato in una pagina HTML associata, prefissa il nome del file con un trattino basso `_`.

<figure>
    <img src="images/ch5/prefix_exclude_page.png" width="70%" alt="Prefix file name with a underscore to not transform into HTML pages." align="center">
    <figcaption><em>Prefix file name with a underscore to not transform into HTML pages.</em></figcaption>
    <br><br><br>
</figure>

Ad esempio, dai un'occhiata alla directory `pages/_components/Home` nel progetto.

Questa directory contiene una manciata di componenti che non sono destinati a essere riutilizzati in tutto il progetto. Esistono solo per essere utilizzati nella homepage del progetto.

Per escluderli dall'essere pagine del browser separate, nota come è nominata la directory `_components`.

Ad esempio, se visiti `/_components/Home/Code` nel browser, questo restituirà un `404`. Anche se i componenti `Code` esistono, non è una pagina.

Ora, uniamo la nostra conoscenza dei componenti collocati e delle isole di Astro per risolvere il nostro primo TODO nel progetto.

Dai un'occhiata al `index.astro` e considera il `TODO` per rendere il componente `Video` React come mostrato di seguito:

```js
// 📂 src/pages/index.astro
❗️ <Code class="text-white">TODO:</Code> (Astro Island): Render the ...
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-05%20at%2008.40.18@2x.png" width="70%" alt="TODO: Render the Video React component island." align="center">
    <figcaption><em>TODO: Render the Video React component island.</em></figcaption>
    <br><br><br>
</figure>

Ora considera la soluzione annotata di seguito:

```js
// 📂 src/pages/index.astro
===
// Import the Video component from "_components ..."
import { Video } from "./_components/home/Video";
// ...
---
<ExampleResultPanel slot="right-content">
  {/** Render the Video component. NB: this is a React component **/}
   <Video
     client:visible {/** 👈 Add the client directive **/}
     video={{ title: "My video", description: "Video description" }}
    />
</ExampleResultPanel>
```

- Render the `Video` React component
- Pass a `client:visible` attribute to hydrate the island as soon as the component is visible
- Finally pass the required `video` object props to the `Video` component: `{title: "my video", description: "Video description"}`.

<figure>
    <img src="images/ch5/CleanShot%202023-07-05%20at%2008.39.19@2x.png" width="70%" alt="The rendered video island." align="center">
    <figcaption><em>The rendered video island.</em></figcaption>
    <br><br><br>
</figure>

Similarly, let’s resolve the second TODO. This time around we’ll render multiple `Video` components.

```js
// 📂 src/pages/index.astro
❗️ <Code class="text-white">TODO:</Code> (Astro Island): Render two ...
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-05%20at%2008.43.18@2x.png" width="70%" alt="TODO: Render two React component islands." align="center">
    <figcaption><em>TODO: Render two React component islands.</em></figcaption>
    <br><br><br>
</figure>

Consider the solution below:

```js
<ExampleResultPanel slot="right-content">
  <div class="flex w-full flex-col gap-4">
    {/** ... **/}
    {/** Render both islands **/}
    <Video
      client:visible
      video={{ title: "My video", description: "Video description" }}
    />
    <Video
      client:visible
      video={{ title: "My video", description: "Video description" }}
    />
  </div>
</ExampleResultPanel>
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-05%20at%2008.45.15@2x.png" width="70%" alt="The rendered Astro islands." align="center">
    <figcaption><em>The rendered Astro islands.</em></figcaption>
    <br><br><br>
</figure>

## Evidenziazione della sintassi

Non ho mai capito le complessità dell'evidenziazione della sintassi fino a quando non ho iniziato a ricercare questa sezione del libro. È una benedizione quanto viene astratto nelle librerie.

Comunque, salterò le sfumature e fornirò ciò che credo siano i punti più importanti.

Quindi, come affrontiamo l'evidenziazione della sintassi in un'applicazione Astro?

Per impostazione predefinita, Astro utilizza [Shiki](https://github.com/shikijs/shiki) - una libreria di evidenziazione della sintassi sotto il cofano, e in generale, ci sono due modi per evidenziare i blocchi di codice in un componente Astro[^1].

Diamo un'occhiata a questi.

### Il componente Code predefinito

Astro viene fornito con un componente `<Code />` che fornisce l'evidenziazione della sintassi al momento della build.

<figure>
    <img src="images/ch5/code_component.png" width="70%" alt="The Code component renders to HTML and inline styles without any Javascript." align="center">
    <figcaption><em>The Code component renders to HTML and inline styles without any Javascript.</em></figcaption>
    <br><br><br>
</figure>

Per implicazione, non c'è sovraccarico di runtime con questo metodo di evidenziazione della sintassi poiché non vengono eseguite computazioni al runtime e il risultato finale è un insieme di elementi con stili inline.

Questo è alimentato da Shiki.

<figure>
    <img src="images/ch5/CleanShot%202023-06-25%20at%2008.35.52.png" width="70%" alt="Sample syntax highlighted DOM output." align="center">
    <figcaption><em>Sample syntax highlighted DOM output.</em></figcaption>
    <br><br><br>
</figure>

Torniamo al nostro progetto iniziale e risolviamo un altro TODO.

```js
📂 src/pages/index.astro

// ...
❗️ <Code class="text-white">TODO:</Code> Replace with Syntax highlighted code
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-05%20at%2016.06.25@2x.png" width="70%" alt="TODO: Add syntax highlighted code block." align="center">
    <figcaption><em>TODO: Add syntax highlighted code block.</em></figcaption>
    <br><br><br>
</figure>

L'obiettivo qui è fornire codice evidenziato sintatticamente all'interno del markup del componente.

Per risolvere questo, utilizzeremo il componente `Code` di Astro come mostrato nel blocco di codice annotato di seguito:

```js
// 📂 src/pages/index.astro
---
// import Code from "astro/components"
import { Code as AstroCode } from "astro/components";
//... other imports
---

// ...Render the component and pass the code and lang string props
<div slot="left-content">
  <AstroCode
            code={`function Video({ video }) {
  return (
    <div>
      <Thumbnail video={video} />
      <a href={video.url}>
        <h3>{video.title}</h3>
        <p>{video.description}</p>
      </a>
      <LikeButton video={video} />
    </div>
  );
}`}
    lang="jsx" {/** 👈 code language for syntax highlighting **/}
   />
</div>
```

<figure>
    <img src="images/ch5/CleanShot%202023-06-25%20at%2013.04.02@2x.png" width="70%" alt="The syntax highlighted code block." align="center">
    <figcaption><em>The syntax highlighted code block.</em></figcaption>
    <br><br><br>
</figure>

Poiché i frammenti di codice sono solo vecchi nodi DOM HTML, possiamo applicare alcuni stili sul `div` genitore per stilizzarli ulteriormente come mostrato di seguito:

```js
// 📂 src/pages/index.astro
<div
   slot="left-content"
   class="[&_pre]:!bg-transparent [&_pre]:!text-sm [&_pre]:!leading-6">
	<AstroCode ... />
</div>
```

Questo ridurrà la dimensione del font, ridurrà l'interlinea del tipo e renderà trasparente lo sfondo del codice. Nota che le parentesi quadre sono il modo in cui scriviamo stili [personalizzati arbitrari](https://tailwindcss.com/docs/adding-custom-styles#using-arbitrary-values) in Tailwind.

Guarda i risultati di seguito:

<figure>
    <img src="images/ch5/CleanShot%202023-06-25%20at%2013.03.25@2x.png" width="70%" alt="Better styled syntax highlighted code block." align="center">
    <figcaption><em>Better styled syntax highlighted code block.</em></figcaption>
    <br><br><br>
</figure>

Molto meglio, eh?

Possiamo andare avanti e fare lo stesso per l'altro `TODO` :

```js
// 📂 src/pages/index.astro
❗️ <Code class="text-white">TODO:</Code> Replace with Syntax highlighted code
```

Considera la soluzione identica di seguito:

```js
<div
   slot="left-content"
   {/** Similar style as before. Leverages Tailwind **/}
   class="[&_pre]:!bg-transparent [&_pre]:!text-sm [&_pre]:!leading-6"
        >
          <AstroCode
            code={`function VideoList({ videos, emptyHeading }) {
  const count = videos.length;
  let heading = emptyHeading;
  if (count > 0) {
    const noun = count > 1 ? 'Videos' : 'Video';
    heading = count + ' ' + noun;
  }
  return (
    <section>
      <h2>{heading}</h2>
      {videos.map(video =>
        <Video key={video.id} video={video} />
      )}
    </section>
  );
}`}
   lang="jsx"
 />
```

<figure>
    <img src="images/ch5/CleanShot%202023-06-25%20at%2013.05.02@2x.png" width="70%" alt="The syntax highlighted code block." align="center">
    <figcaption><em>The syntax highlighted code block.</em></figcaption>
    <br><br><br>
</figure>

Il componente `Code` predefinito supporta anche tutti i temi ufficiali di Shiki [themes](https://github.com/shikijs/shiki/blob/main/docs/themes.md#all-themes). Ad esempio, possiamo cambiare il tema del componente in `poimandres` come mostrato di seguito:

```js
<AstroCode
  // ...
  lang="jsx"
  theme="poimandres"
/>
```

<figure>
    <img src="images/ch5/CleanShot%202023-06-25%20at%2013.15.33@2x.png" width="70%" alt="The poimandres theme." align="center">
    <figcaption><em>The poimandres theme.</em></figcaption>
    <br><br><br>
</figure>

Consideriamo i PRO e i CONTRO dell'utilizzo del componente `Code` predefinito fornito da Astro.

#### Pro

- Facile da usare
- Ottimi risultati con poco sforzo
- Molti temi disponibili per impostazione predefinita

#### Contro

- È necessario più lavoro per personalizzare i temi, ad esempio, il nostro clone di www.react.dev richiede il suo tema personalizzato
- Nessun supporto predefinito per il tema scuro e chiaro

### Porta il tuo tema

Usare i tuoi temi specifici per la sintassi probabilmente non è in cima alla lista di tutti.

Tuttavia, Shiki supporta la stessa sintassi per i temi di VSCode. Ad esempio, potremmo caricare alcuni temi open-source di VSCode personalizzati (o costruirci sopra) per i nostri blocchi di codice.

Diamo un'occhiata a [Nightowl](https://github.com/sdras/night-owl-vscode-theme) : un tema scuro di VS Code per il contrasto per la codifica notturna.

Vai avanti e copia il codice [snippet theme](https://raw.githubusercontent.com/sdras/night-owl-vscode-theme/main/themes/Night%20Owl-color-theme.json) in un file `src/snippet-theme.json`.

Successivamente, scriveremo un semplice componente per caricare il nostro tema personalizzato come mostrato di seguito:

```js
// 📂 src/components/Shiki.astro

---
import type { Lang } from "shiki";

// Similar to Astro's Code component, this is built on shiki
import shiki, { getHighlighter } from "shiki";

// Similar to Astro's Code component, receive lang and code as props
type Props = {
  lang: Lang;
  code: string;
};

const { code = "", lang = "jsx" } = Astro.props;

// 👀 Load the custom theme
const theme = await shiki.loadTheme("../../snippet-theme.json");

const highlighter = await getHighlighter({
  theme,
  langs: [lang],
});
---

{/**
  A fragment is an available Astro component. Use Fragment to prevent unnecessary markup.
The set:html directive is used to inject an HTML string into an element e.g., similar to el.innerHTML.
**/}
<Fragment
  set:html={highlighter.codeToHtml(code, {
    lang,
  })}
/>
```

Importa e usa il nuovo componente:

```js
// 📂 src/pages/index.astro
---
import Shiki from "@components/Shiki.astro";
// ...
---

// Change AstroCode to Shiki (new component)

<Shiki
 code={`function Video({ video }) {
  return (
    <div>
      <Thumbnail video={video} />
      <a href={video.url}>
        <h3>{video.title}</h3>
        <p>{video.description}</p>
      </a>
      <LikeButton video={video} />
    </div>
  );
}`}
  lang="jsx"
/>
```

Ed eccoci qua! Abbiamo caricato con successo un tema personalizzato.

<figure>
    <img src="images/ch5/CleanShot%202023-06-25%20at%2013.55.54@2x.png" width="70%" alt="Comparing the previous highlighted code with the new Night Owl theme." align="center">
    <figcaption><em>Comparing the previous highlighted code with the new Night Owl theme.</em></figcaption>
    <br><br><br>
</figure>

Per ulteriori personalizzazioni, potremmo passare del tempo a modificare i diversi token del tema nel file `snippet-theme.json`.

#### Pro

- Flessibilità: possiamo personalizzare i token del tema in modo granulare come necessario

#### Contro

- Richiede più lavoro
- Supporto per il tema scuro e chiaro

### Gestione dei temi chiari e scuri

Supportare i temi chiari e scuri in Shiki (l'evidenziatore di sintassi sottostante di Astro) è complicato perché Shiki genera i temi al momento della build.

Al momento in cui un utente attiva il tema del sito, non verranno apportate modifiche all'evidenziazione della sintassi poiché è stata generata al momento della build.

Quando si lavora con i componenti Astro, una soluzione semplice è sfruttare le variabili CSS.

```js
---
import { Code as AstroCode } from "astro/components";
---

// Among, other properties, pass a "css-variables" theme prop to the Code component
 <AstroCode theme="css-variables" />
```

Quindi fornisci i token di stile per entrambi i temi scuri e chiari. Ricorda che questo dovrebbe essere globale. Ad esempio, potremmo farlo nel componente di layout `Baselayout.astro` come mostrato di seguito:

```js
// 📂 src/layouts/BaseLayout.astro
<style is:global>
  @media (prefers-color-scheme: dark) {
    :root {
      --astro-code-color-text: #ffffff;
      --astro-code-color-background: black;
      --astro-code-token-constant: #86d9ca;
      --astro-code-token-string: #977cdc;
      --astro-code-token-comment: #757575;
      --astro-code-token-keyword: #77b7d7;
      --astro-code-token-parameter: #ffffff;
      --astro-code-token-function: #86d9ca;
      --astro-code-token-string-expression: #c64640;
      --astro-code-token-punctuation: #ffffff;
      --astro-code-token-link: #977cdc;
    }
  }

  :root {
    --astro-code-color-text: #24292e;
    --astro-code-color-background: #ffffff;
    --astro-code-token-constant: #032f62;
    --astro-code-token-string: #032f62;
    --astro-code-token-comment: #6a737d;
    --astro-code-token-keyword: #d73a49;
    --astro-code-token-parameter: #24292e;
    --astro-code-token-function: #6f42c1;
    --astro-code-token-string-expression: #c64640;
    --astro-code-token-punctuation: #ffffff;
    --astro-code-token-link: #977cdc;
  }
</style>
```

Se l'evidenziazione della sintassi del tema scuro e chiaro è fondamentale per la tua applicazione, dai un'occhiata alla [documentazione ufficiale](https://github.com/shikijs/shiki/blob/main/docs/themes.md#theming-with-css-variables) per ulteriori informazioni.

## Iniziare con le collezioni di contenuti

Considera la costruzione di una grande applicazione guidata da molti contenuti, che si tratti di file Markdown (`/md`), MDX (`.mdx`), JSON (`.json`) o YAML (`.yaml`).

Una soluzione per organizzare al meglio i contenuti del progetto potrebbe essere quella di salvare i dati dei contenuti in un database in cui possiamo convalidare lo schema del documento e assicurarci che i contenuti richiesti si adattino al modello di dati desiderato.

Potremmo modellare visivamente questi come collezioni di dati salvati in un database con uno schema di dati predefinito.

<figure>
    <img src="images/ch5/predefined_schema_db.png" width="70%" alt="Modelling data with a predefined schema in a database." align="center">
    <figcaption><em>Modelling data with a predefined schema in a database.</em></figcaption>
    <br><br><br>
</figure>

Con i progetti Astro, non abbiamo particolarmente bisogno di un database per memorizzare e applicare i nostri modelli di dati dei contenuti.

Entra nelle collezioni di contenuti.

Indipendentemente dalle dimensioni del progetto Astro, le collezioni di contenuti sono il modo migliore per organizzare i nostri documenti di contenuti, convalidare la struttura del documento e godere anche del supporto Typescript out-of-the-box quando si interroga o si manipola la collezione di contenuti.

Quindi, cos'è una collezione di contenuti?

Una collezione di contenuti è qualsiasi directory di livello superiore nella cartella `src/content` di un progetto Astro.

<figure>
    <img src="images/ch5/content_collections.png" width="50%" alt="Content collections - top directories in src/content." align="center">
    <figcaption><em>Content collections - top directories in src/content.</em></figcaption>
    <br><br><br>
</figure>

Nota che la directory `src/content` è riservata esclusivamente alle collezioni di contenuti. Non utilizzare questa directory per nient'altro.

Ora che sappiamo cos'è una collezione di contenuti, i singoli documenti o le voci all'interno di una collezione sono chiamati voci di collezione.

<figure>
    <img src="images/ch5/collection_entries.png" width="70%" alt="Collection entries within a single collection." align="center">
    <figcaption><em>Collection entries within a single collection.</em></figcaption>
    <br><br><br>
</figure>

Le voci di collezione sono documenti in formati come Markdown o MDX. Possono anche essere in formati di dati come JSON o YAML. Per coerenza, troverai la maggior parte delle voci di collezione con un modello di denominazione coerente, ad esempio, kebab-case.

### Quali problemi risolvono le collezioni di contenuti?

Spargere un progetto con diversi documenti di contenuti e nessuna struttura chiara è un modo sicuro per creare un pasticcio.

La soluzione migliore: usa le collezioni di contenuti.

Ora, le collezioni di contenuti mirano a risolvere tre problemi principali:

1. Organizzare i documenti.
2. Convalidare la struttura del documento, ad esempio, convalidare le proprietà del frontmatter di un file markdown.
3. Fornire una forte sicurezza dei tipi durante l'interrogazione e il lavoro con le collezioni di contenuti.

### Organizzare le collezioni di contenuti

Quando si lavora con le collezioni di contenuti, nota che solo le directory di livello superiore in `src/content` contano come collezioni. Ad esempio, con più collezioni come `blogs`, `authors` e `comments`, potremmo rappresentare accuratamente questi tipi di contenuti distinti con tre directory di livello superiore all'interno di `src/content`.

<figure>
    <img src="images/ch5/content_collection_example.png" width="50%" alt="Organising different content collections." align="center">
    <figcaption><em>Organising different content collections.</em></figcaption>
    <br><br><br>
</figure>

Se c'è bisogno di organizzare ulteriormente i contenuti tramite sottodirectory all'interno di una collezione, è del tutto accettabile! Ad esempio. La collezione di contenuti `blogs` potrebbe avere sottodirectory per organizzare i contenuti tramite lingue, ad esempio, `en`, `fr`, ecc.

<figure>
    <img src="images/ch5/collection_subdirectories.png" width="50%" alt="Subdirectories within content collections." align="center">
    <figcaption><em>Subdirectories within content collections.</em></figcaption>
    <br><br><br>
</figure>

### Scrivere contenuti con MDX

Dai un'occhiata alla collezione di contenuti esistente nel progetto.

Cosa vedi?

Dovresti trovare una collezione `blog` in `src/content/blog` con una manciata di file `.mdx`.

<figure>
    <img src="images/ch5/CleanShot%202023-07-11%20at%2006.44.39.png" width="70%" alt="Entries in the blog collection." align="center">
    <figcaption><em>Entries in the blog collection.</em></figcaption>
    <br><br><br>
</figure>

Ogni file `mdx` si riferisce alla voce della collezione per la collezione di blog. Tuttavia, cos'è un file `mdx`?

MDX si definisce come il markdown per l'era dei componenti. Pensa, e se potessimo usare i componenti nel markdown? Bene, con `MDX`, possiamo!

In questi file, possiamo importare componenti e incorporarli nel nostro contenuto markdown standard.

Nella sezione di installazione di questo capitolo, abbiamo installato il plugin Astro MDX eseguendo `npx astro add mdx`.

È ora di iniziare a utilizzare MDX.

### Configurare le collezioni di contenuti

Una grande parte delle collezioni di contenuti è garantire un formato di voce di collezione coerente per ogni collezione di contenuti.

Ad esempio, assumendo un numero di voci di collezione markdown o MDX, possiamo andare avanti e garantire che ogni voce di collezione abbia le stesse proprietà di frontmatter. Come puoi immaginare, questo protegge l'integrità di ogni voce di collezione e genera fiducia che nessun bug sorprendente ci colpirà quando lavoriamo con le voci.

Quindi, come garantiamo tale coerenza?

Il modo in cui lo facciamo è creando schemi di collezione.

Uno schema garantisce dati di voce di collezione coerenti all'interno di una collezione. Questo è anche ciò che alimenta il supporto Typescript che otterremo quando lavoriamo con le voci di collezione.

Per creare il nostro schema di collezione, vai avanti e crea un file `src/content/config.ts` con il seguente contenuto:

```js
// Import utilities from astro:content
import { z, defineCollection } from "astro:content";

// Define the type and schema for one or more collections
const blogCollection = defineCollection({
  type: "content",
  // an object of strings - title, year, month, day, and intro
  schema: z.object({
    title: z.string(),
    year: z.string(),
    month: z.string(),
    day: z.string(),
    intro: z.string(),
  }),
});

// Export a single collections object to register the collections
// The key should match the collection directory name in "src/content"
export const collections = {
  blog: blogCollection, // add the blog collection
};
```

Dai un'occhiata al codice annotato sopra.

Non è necessario memorizzare come farlo poiché puoi sempre fare riferimento alla documentazione ufficiale. Tuttavia, ricorda che lo schema per le collezioni di contenuti di un progetto è definito in un file `src/content/config.ts` (o `.js` e `.mjs`).

Se scomponiamo ciò che accade in un file di configurazione della collezione, abbiamo tre azioni principali:

1. Importare le utility da `astro:content`.
2. Definire lo schema della collezione di contenuti tramite l'utility `z`.
3. Esportare un singolo oggetto di nome della collezione e valore dello schema.

Lo schema è il cervello dietro la garanzia che i nostri contenuti contengano i dati corretti e fornisce anche il supporto Typescript — completamento automatico e controllo dei tipi durante l'interrogazione della collezione.

So la domanda che probabilmente stai facendo.

Cos'è l'utility `z` esportata da `astro:content`?

L'utility `z` riesporta la popolare libreria [zod](https://github.com/colinhacks/zod) — una libreria di convalida dello schema TypeScript-first con inferenza dei tipi statica. La variabile `z` nel `config` è un'esportazione conveniente da `zod`.

#### Zod rapido

Anche se questo non è un libro su Zod, la verità rimane che se definiremo schemi con Zod, è utile capire le basi.

Quindi, ecco una breve introduzione.

Innanzitutto, considera lo schema per la nostra collezione `blog`:

```js
z.object({
  title: z.string(),
  year: z.string(),
  month: z.string(),
  day: z.string(),
  intro: z.string(),
});
```

Scomponiamo questo.

Creare uno schema inizia con l'importazione di Zod. Con, Astro questo viene fatto tramite l'importazione da `astro:content`

```js
import { z } from "astro:content";
```

Per creare uno schema per una proprietà stringa, utilizza il metodo `string` come mostrato di seguito:

```js
const stringSchema = z.string();
```

Per creare uno schema oggetto, hai indovinato. Utilizziamo il metodo `object` come mostrato di seguito:

```js
const myObjectSchema = z.object({});
```

Ora, all'interno di questo oggetto, possiamo definire le proprietà come mostrato di seguito:

```js
const myObjectSchema = z.object({
  someString: z.string(),
});
```

Nel nostro schema di collezione di blog, stiamo essenzialmente dicendo che i file markdown (e MDX) all'interno della collezione `blog` devono avere proprietà di frontmatter stringa di `title`, `year`, `month`, `day` e `intro`.

Il frontmatter è rappresentato dallo schema dell'oggetto e dalle sue proprietà, le chiavi dell'oggetto.

Ora, vai avanti e visualizza tutte le voci di collezione nella collezione `blog` e nota come tutte abbiano proprietà definite.

#### La cartella .astro

Man mano che crei e lavori con le collezioni di contenuti, Astro crea una directory `.astro` nella radice del nostro progetto per tenere traccia dei metadati importanti per le nostre collezioni di contenuti — principalmente informazioni sui tipi generati.

È sicuro ignorare questa directory.

La directory `.astro` viene aggiornata automaticamente quando eseguiamo i comandi `astro dev` o `astro build`. Tuttavia, se troviamo che le informazioni sui tipi non sono sincronizzate, possiamo eseguire manualmente `astro sync` in qualsiasi momento per aggiornare manualmente la directory `.astro`.

## Interrogare e rendere le collezioni di contenuti

Quindi, sappiamo come creare collezioni di contenuti e definire i loro schemi. Cosa c'è dopo?

Le collezioni di contenuti esistono per essere consumate in qualche modo — tipicamente interrogando e rendendo le collezioni.

Quindi, come iniziamo con questo?

Una collezione consiste in una o più voci di collezione. Quindi, per interrogare un'intera collezione, Astro fornisce il metodo `getCollection()`.

Considera come potremmo recuperare tutti i post del blog nel nostro progetto:

```js
---
import { getCollection } from 'astro:content'

// Get all entries from the blog collection
const allBlogPosts = await getCollection('blog')
---
```

Per filtrare le voci della collezione, possiamo passare una seconda funzione argomento a `getCollection` come mostrato di seguito:

```js
---
import { getCollection } from 'astro:content'

// Get all entries from the blog collection
const allBlogPosts = await getCollection('blog', ({data}) => {
  // return only blogs from a certain year
  return data.year === '2023'
})
---
```

Nota che nel nostro caso, i `data` sopra si riferiscono alle proprietà del frontmatter delle nostre voci di blog `MDX`.

Come ottenere una singola voce di collezione?

La tua prima inclinazione potrebbe essere quella di filtrare come mostrato di seguito:

```js
---
import { getCollection } from 'astro:content'

// Get all entries from the blog collection
const allBlogPosts = await getCollection('blog', ({data}) => {
  // return only a specific title
  return data.title === 'my-single-blog-title"
})
---
```

Quanto sopra è tecnicamente valido. Tuttavia, Astro fornisce un metodo `getEntry()` specificamente per questo caso.

Considera l'uso di seguito:

```js
import { getEntry } from "astro:content";

// Get a single blog entry with the entry slug
const blog = await getEntry("blog", "introduction-to-react");
```

L'esempio sopra recupererà la voce nel percorso `src/content/blog/introduction-to-react.mdx`.

Nota che sia `getCollection` che `getEntry` restituiscono un tipo [CollectionEntry](https://docs.astro.build/en/reference/api-reference/#collection-entry-type).

Basta con la teoria, torniamo a costruire il nostro progetto.

Trova il prossimo TODO sulla pagina `blog/index.astro`:

```js
📂 src/pages/blog/index.astro

<!-- ❗️TODO: List and render (all) blog post cards -->
```

L'obiettivo è recuperare tutti i blog nella collezione di contenuti del blog e rendere le carte visive per ogni voce. Inoltre, nota che cliccando su ogni carta dovrebbe puntare al blog effettivo.

<figure>
    <img src="images/ch5/CleanShot%202023-07-10%20at%2005.49.23.png" width="70%" alt="Rendering blog post cards." align="center">
    <figcaption><em>Rendering blog post cards.</em></figcaption>
    <br><br><br>
</figure>

Considera la soluzione di seguito:

```js
📂 src/pages/blog/index.astro

---
// Import getCollection from astro:content
import { getCollection } from "astro:content";
// Import the BlogCard visual component
import BlogCard from "@components/BlogCard.astro";
// Import the getMonthName utility
import { getMonthName } from "@utils/getMonthName";

// Fetch all the blog posts
const allBlogPosts = await getCollection("blog");
---

{/** render all blog posts **/}
  <div class="mt-12 flex flex-col gap-5 px-5 sm:-mx-5 lg:px-4">
    {
      allBlogPosts.map(({ data, slug }) => {
        const url = `/blog/${data.year}/${data.month}/${data.day}/${slug}`;

        return (
          <BlogCard
            url={url}
            date={`${getMonthName(+data.month)} ${data.day}, ${data.year}`}
            title={data.title}
          >
            {data.intro}
          </BlogCard>
        );
      })
    }
  </div>
```

Nota l'URL di ogni blog costruito nella soluzione sopra:

```js
const url = `/blog/${data.year}/${data.month}/${data.day}/${slug}`;
```

Ad esempio, la voce della collezione di blog `data-fetching-with-react-server-components.mdx` avrà il percorso: `/blog/2020/12/21/data-fetching-with-react-server-components`.

Vai avanti e clicca su una delle carte del blog. Al momento, dovrebbero portare a una pagina vuota.

Risolveremo questo.

## Routing dinamico

Le rotte statiche sono probabilmente facili da capire. Ad esempio, i file `.astro`, `.md` e `.mdx` in `src/pages` diventeranno automaticamente pagine sul nostro sito web.

Tuttavia, a volte abbiamo bisogno di rotte dinamiche per evitare ripetizioni. Questo accade tipicamente quando abbiamo diverse rotte con minimi cambiamenti nell'interfaccia utente.

Ad esempio, considera il nostro progetto attuale. I blog avranno diverse rotte, ma l'aspetto e la sensazione di ogni blog sono identici.

```ts
// example routes for different blogs
/blog/2020/12/21/data-fetching-with-react-server-components
/blog/2023/04/24/some-other-blog-title
/blog/2023/07/12/getting-started-with-react
```

```ts
// 👀 Manually creating multiple pages for each blog
/pages/2020/12/21/data-fetching-with-react-server-components.astro
/pages/2023/04/24/some-other-blog-title.astro
/pages/2023/07/12/getting-started-with-react.astro
```

Creare manualmente più pagine per ogni blog è probabilmente noioso.

Invece di creare manualmente diverse pagine per rappresentare ogni blog, possiamo gestire dinamicamente il routing in uno dei due modi.

### 1. Parametri nominati

La struttura dell'URL dei blog potrebbe essere rappresentata da `/${year}/${month}/${day}/${title}` dove `title` rappresenta il titolo del blog e `year`, `month` e `day`, descrivono quando il blog è stato pubblicato.

Potremmo rappresentare le variabili nel percorso della rotta con parametri nominati circondati da parentesi quadre.

Ad esempio, possiamo creare un file nella directory `pages/blog` con il seguente nome file:

```md
/[year]/[month]/[day]/[title].astro
```

Poiché le nostre pagine sono costruite staticamente, ad esempio, quando eseguiamo lo script di build, tutte le rotte devono essere determinate al momento della build.

Per ottenere questo, dobbiamo esportare una funzione `getStaticPaths` che restituisce un array di oggetti che corrispondono a ciascuna rotta. Ecco come:

```js
// 📂 pages/blog/[year]/[month]/[day]/[title].astro
---
import BlogLayout from "@layouts/BlogLayout.astro";

export function getStaticPaths() {
    return [
        {
            params: {
                title: "data-fetching-with-react-server-components",
                year: "2020",
                month: "12",
                day: "21",
            },
        },
    ];
}
---
```

Nota che `getStaticPaths` restituisce specificamente un oggetto con un campo `params` che definisce tutte le variabili nel percorso della rotta, cioè `title`, `year`, `month` e `day`

Per aggiungere un'altra rotta del blog, basta aggiungere un altro oggetto con la sua proprietà `params`:

```js
// 📂 pages/blog/[year]/[month]/[day]/[title].astro
---
export function getStaticPaths() {
    return [
        {
            params: {
                title: "data-fetching-with-react-server-components",
                year: "2020",
                month: "12",
                day: "21",
            },
        },
        {
            params: {
                title: "introducing-react-dev",
                year: "2023",
                month: "03",
                day: "16",
            },
        },
    ];
}
---
```

Con i parametri della rotta definiti, possiamo quindi recuperare le variabili e rendere ogni blog come mostrato di seguito:

```js
// 📂 pages/blog/[year]/[month]/[day]/[title].astro
---
import BlogLayout from "@layouts/BlogLayout.astro";

export function getStaticPaths() {
    return [
        {
            params: {
                title: "data-fetching-with-react-server-components",
                year: "2020",
                month: "12",
                day: "21",
            },
        },
        {
            params: {
                title: "introducing-react-dev",
                year: "2023",
                month: "03",
                day: "16",
            },
        },
    ];
}

// Get the path variables from Astro.params
const { title, year, month, day } = Astro.params;
---

// Provide markup for each matched page
<BlogLayout title="React Blog - React" header="React Blog">
    <h1>{title}</h1>
    <p>{year}</p>
    <p>{month}</p>
    <p>{day}</p>
</BlogLayout>

```

Cliccando sui link dei blog _data fetching with react server components_ e _introducing react dev_ dovrebbe ora rendere la loro pagina associata.

<figure>
    <img src="images/ch5/CleanShot%202023-07-02%20at%2007.41.17.png" width="70%" alt="Rendered blog markup." align="center">
    <figcaption><em>Rendered blog markup.</em></figcaption>
    <br><br><br>
</figure>

### 2. Parametri rest

I parametri rest forniscono la massima flessibilità nel nostro routing degli URL. Ad esempio, possiamo usare `[...path]` per abbinare percorsi di file **di qualsiasi profondità**. Dove `path` potrebbe essere rappresentato da qualsiasi stringa, ad esempio, `[...file]` o `[...somestring]`.

Seguendo il nostro esempio esistente, come possiamo ridurre il percorso `pages/blog/[year]/[month]/[day]/[title].astro` a semplicemente `pages/blog/[...path].astro`

Elimina le directory e il file precedenti che componevano `[year]/[month]/[day]/[title].astro` e crea un singolo `blog/[...path].astro`.

Questo nuovo file corrisponderà al percorso del blog.

Allo stesso modo, dobbiamo fornire una funzione `getStaticPaths`, tuttavia, la variabile da fornire qui è `path` come mostrato di seguito:

```js
---
import BlogLayout from "@layouts/BlogLayout.astro";

export function getStaticPaths() {
    return [
        {
            params: {
                path: "2020/12/21/data-fetching-with-react-server-components",
            },
        },
        {
            params: {
                path: "2023/03/16/introducing-react-dev",
            },
        },
    ];
}

const { path } = Astro.params;
---

<BlogLayout title="React Blog - React" header="React Blog">
    <h1>{path}</h1>
</BlogLayout>
```

Cliccando sui link dei blog _data fetching with react server components_ e _introducing react dev_ dovrebbe ora rendere la loro pagina associata.

<figure>
    <img src="images/ch5/CleanShot%202023-07-02%20at%2007.40.03.png" width="70%" alt="Rendered blog markup." align="center">
    <figcaption><em>Rendered blog markup.</em></figcaption>
    <br><br><br>
</figure>

### Ordine di priorità

Come abbiamo discusso, i percorsi URL possono essere abbinati in diversi modi, il che solleva la domanda, cosa succede quando diversi percorsi di file corrispondono allo stesso percorso URL nel nostro progetto?

Bene, Astro deve prendere una decisione, e questo seguendo l'elenco di priorità di seguito:

1. Le rotte statiche, cioè senza parametri di percorso, hanno la massima priorità, ad esempio, `/pages/products/this-is-a-product`.
2. Le rotte dinamiche con parametri nominati hanno la priorità successiva, ad esempio, `/pages/products/[id]`.
3. Le rotte dinamiche con parametri rest hanno la priorità più bassa, ad esempio, `/pages/products/[...path]`.
4. Seguendo quanto sopra, eventuali pareggi saranno risolti in ordine alfabetico.

<figure>
    <img src="images/ch5/route_priority.png" width="70%" alt="Route priority order from first to last." align="center">
    <figcaption><em>Route priority order from first to last.</em></figcaption>
    <br><br><br>
</figure>

Un esempio decente è notare che anche se il percorso dinamico `[...path.astro]` corrisponde al percorso radice `/blog`, la rotta statica `blog/index.astro` ha sempre la priorità mentre la rotta dinamica `[...path.astro]` entra in gioco per ogni pagina del blog.

## Generare rotte con le collezioni di contenuti

In questo momento, stiamo aggiungendo manualmente oggetti alla funzione `getStaticPaths` esportata per definire i percorsi del nostro blog.

Tuttavia, la nostra soluzione desiderata è generare questi dalle collezioni di contenuti del blog.

<figure>
    <img src="images/ch5/auto_entry_route.png" width="70%" alt="Automatically generate routes for each collection entry" align="center">
    <figcaption><em>Automatically generate routes for each collection entry.</em></figcaption>
    <br><br><br>
</figure>

Per ottenere questo, dobbiamo rielaborare l'implementazione di `getStaticPaths` per recuperare tutti i post del blog dalla collezione di contenuti e generare i percorsi richiesti.

Considera la soluzione di seguito:

```js
---
import { getCollection } from "astro:content";
import BlogLayout from "@layouts/BlogLayout.astro";

// Make the function async
export async function getStaticPaths() {
    // Fetch all blog posts
    const allBlogPosts = await getCollection("blog");
    // Dynamically construct the blog paths
    const paths = allBlogPosts.map((blogEntry) => ({
        // construct params
        params: {
            path: `${blogEntry.data.year}/${blogEntry.data.month}/${blogEntry.data.day}/${blogEntry.slug}`,
        },
    }));

    // Eventually return the constructed paths
    return paths;
}

const { path } = Astro.params;
---

<BlogLayout title="React Blog - React" header="React Blog">
    <h1>{path}</h1>
</BlogLayout>
```

Ora, ogni singola voce del blog ha ora un percorso associato definito. Prova questo cliccando su qualsiasi link del blog dalla home page.

<figure>
    <img src="images/ch5/CleanShot%202023-07-02%20at%2007.51.47.png" width="70%" alt="All blog paths now automatically handled." align="center">
    <figcaption><em>All blog paths now automatically handled.</em></figcaption>
    <br><br><br>
</figure>

### Rendere ogni contenuto del blog

Solo rendere il percorso del blog era ottimo per semplificare i concetti precedenti, tuttavia, non è proprio il nostro risultato.

Rendiamo correttamente ogni contenuto del blog. Prima ecco la soluzione:

```js
---
import { getCollection } from "astro:content";
import BlogLayout from "@layouts/BlogLayout.astro";

// Make the function async
export async function getStaticPaths() {
    const allBlogPosts = await getCollection("blog");
    // dynamically construct the blog paths
    const paths = allBlogPosts.map((blogEntry) => ({
        // construct params
        params: {
            path: `${blogEntry.data.year}/${blogEntry.data.month}/${blogEntry.data.day}/${blogEntry.slug}`,
        },
        // 👀 Pass blogEntry as props to be later accessed in the markup via Astro.props
        props: {
            blogEntry,
        },
    }));

    //Eventually return the constructed paths
    return paths;
}

// Get the blog entry from the props
const { blogEntry } = Astro.props;

// get blog content via entry.render()
const { Content } = await blogEntry.render();
---

<BlogLayout title="React Blog - React" header="React Blog">
    <!-- Render the Content -->
    <Content />
</BlogLayout>
```

Scomponiamo questa soluzione.

Il pezzo più importante del puzzle della soluzione è passare ogni singola voce del blog come `prop` nella funzione `getStaticPath`.

Facendo questo ci permette di fare riferimento a ogni voce nella sezione del markup del componente tramite `Astro.props`.

In secondo luogo, ogni voce della collezione interrogata ha un metodo `render()` che rende la voce in `HTML`. La soluzione utilizza questo per rendere ogni blog.

```js
const { Content } = await blogEntry.render();
//...
<Content />;
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-02%20at%2008.48.36.png" width="70%" alt="The rendered blog content." align="center">
    <figcaption><em>The rendered blog content.</em></figcaption>
    <br><br><br>
</figure>

## Componenti MDX

Torniamo a MDX.

La caratteristica più impressionante di MDX è la possibilità di utilizzare componenti con contenuti markdown standard.

Consideriamo esempi pratici.

### Elementi HTML personalizzati

Quando il contenuto MDX viene reso in HTML, il risultato finale utilizza elementi HTML standard.

Ad esempio, se avessimo il seguente contenuto MDX:

```js
# Title

This is a paragraph
```

Questo produrrà un risultato HTML simile al seguente:

```js
<h1>Title</h1>
<p>This is a paragraph</p>
```

La buona notizia è che, invece di fare affidamento sugli elementi HTML standard, possiamo specificare componenti da utilizzare al posto degli elementi HTML. Ad esempio, possiamo fornire i nostri componenti di intestazione e paragrafo stilizzati al posto degli elementi HTML `h1` e `p` standard.

Per fare questo, crea un oggetto di mappatura degli elementi HTML ai componenti personalizzati.

```js
// sample MDX component map

// Provide custom header and paragraph
import H1 from "./H1.astro"; // custom Astro component
import P from "./P.astro"; // custom paragraph component

// map of HTML element to custom component
export const mdxComponents = {
  h1: H1,
  p: P,
};
```

Ora, quando il contenuto MDX viene reso in HTML, passa la mappa dei componenti come mostrato di seguito:

```js
---
import {getEntry} from 'astro:content'
// import the component map
import { mdxComponents } from '../mdxComponents'

// Get a collection entry
const blogCollection = await getEntry('blog', 'some-title')
// Get the entry Content
const { Content } = await blogEntry.render();
---

{/** Render to HTML and pass the components map**/}
<Content components={mdxComponents} />
```

Mettiamolo in pratica.

Dai un'occhiata al file `src/components/mdxComponents.ts` nel progetto. Contiene un elenco di elementi HTML e componenti Astro personalizzati associati.

Importiamo questo oggetto e passiamolo al contenuto del blog `<Content />` come mostrato di seguito:

```js
// 📂 pages/blog/[...path].astro
---
import { mdxComponents } from "@components/mdxComponents";
// ... other imports
---

<BlogLayout title="React Blog - React" header="React Blog">
    {/** 👀 pass the components down to Content **/}
    <Content components={mdxComponents} />
</BlogLayout>
```

Con questo, dovremmo ora avere componenti correttamente stilizzati al posto degli elementi HTML semplici.

<figure>
    <img src="images/ch5/CleanShot%202023-07-10%20at%2006.39.24.png" width="70%" alt="Leveraging custom components for the MDX HTML output." align="center">
    <figcaption><em>Leveraging custom components for the MDX HTML output.</em></figcaption>
    <br><br><br>
</figure>

Considera l'elenco completo degli elementi HTML disponibili che possono essere sovrascritti con componenti personalizzati nella [documentazione ufficiale di MDX]([https://mdxjs.com/table-of-components/]).

### Componenti interni

I componenti possono anche essere importati e resi direttamente all'interno di MDX. Questa è parte del divertimento!

Vai avanti e apri la prima rotta del blog in `/blog/2020/12/21/data-fetching-with-react-server-components` e trova il primo `TODO` sulla pagina.

<figure>
    <img src="images/ch5/CleanShot%202023-07-10%20at%2006.42.47.png" width="70%" alt="TODO: add the Intro component." align="center">
    <figcaption><em>TODO: add the Intro component.</em></figcaption>
    <br><br><br>
</figure>

Per risolvere questo TODO, dobbiamo importare e rendere il componente `Intro` in `src/components/Intro.astro`.

Considera la soluzione di seguito:

```js
// 📂 src/content/blog/data-fetching-with-react-server-components.mdx
---

import Intro from "@components/Intro.astro";

{/** First content after the frontmatter and other imports**/}
<Intro>
  2020 has been a long year. As it comes to an end we wanted to share a special
  Holiday Update on our research into zero-bundle-size **React Server
  Components**.
</Intro>
---
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-02%20at%2009.07.29.png" width="70%" alt="The rendered Intro component." align="center">
    <figcaption><em>The rendered Intro component.</em></figcaption>
    <br><br><br>
</figure>

Abbiamo importato e reso un componente Astro direttamente nel file MDX. Che fantastico!

Nota che la sintassi `---` rappresenta i divisori (come visto in 1 e 2 sopra) e non le recinzioni di codice come utilizzato per definire il frontmatter del markdown.

Non c'è limite a quanti componenti possiamo importare e rendere in un file MDX. Quindi, possiamo andare oltre e rendere un altro componente come mostrato di seguito:

```js
{
  /** Import the Note component **/
}
import Note from "@components/Note.astro";

{
  /** Render at the bottom of the file **/
}
<Note>React Server Components are still in research and development.</Note>;
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-02%20at%2010.43.07.png" width="70%" alt="The rendered Note component." align="center">
    <figcaption><em>The rendered Note component.</em></figcaption>
    <br><br><br>
</figure>

Nota che, a differenza delle importazioni JavaScript che devono essere in cima al file, possiamo importare componenti in un file MDX ovunque tranne che nella sezione del frontmatter.

Di solito preferisco mantenere le importazioni in cima al documento, subito dopo il frontmatter, ma puoi anche collocare le importazioni vicino a dove vengono rese. Entrambe le opzioni funzionano!

### Importazioni esterne

Abbiamo visto diversi componenti importati nei nostri documenti MDX. Fortunatamente, diventa ancora più divertente.

Possiamo anche importare e rendere componenti esterni, ad esempio, da NPM in MDX.

Vai avanti e installa `astro-embed`

```
npm install astro-embed
```

`astro-embed` ci consente di incorporare componenti come Tweet e video di Youtube in un progetto Astro.

Nello stesso blog in `/blog/2020/12/21/data-fetching-with-react-server-components` considera il prossimo TODO:

```md
## Reference

To introduce React Server Components, we have prepared a talk
and a demo. If you want, you can check them out during the.
holidays, or later when work picks back up in the new year.

❗️TODO: Add Youtube video embed here
```

Per risolvere questo, vai avanti e importa il componente `Youtube` da `astro-embed` e rendi il componente con una proprietà `id` come mostrato di seguito:

```md
## Reference

To introduce React Server Components, we have prepared a talk and a demo. If you want, you can check them out during the holidays, or later when work picks back up in the new year.

import { YouTube } from "astro-embed";

<YouTube id="https://youtu.be/TQQPAU21ZUw" />
```

<figure>
    <img src="images/ch5/CleanShot%202023-07-10%20at%2007.05.09.png" width="70%" alt="The rendered Youtube component." align="center">
    <figcaption><em>The rendered Youtube component.</em></figcaption>
    <br><br><br>
</figure>

Nota che stiamo collocando l'istruzione di importazione vicino al rendering del componente. Tuttavia, possiamo anche spostare l'importazione più in alto nel file.

```md
{/** ✅ This is correct **/}

import { YouTube } from "astro-embed";

<YouTube id="https://youtu.be/TQQPAU21ZUw" />
```

```md
{/** ✅ This is equally correct **/}

{/** Keep all imports on top, right after the frontmatter **/}

import Intro from "@components/Intro.astro";
import { YouTube } from "astro-embed";

{/** Render other content ... and component much later **/}

<YouTube id="https://youtu.be/TQQPAU21ZUw" />
```

### AutoImport

I componenti `Youtube`, `Intro` e `Note` sono utilizzati in tutti i blog. Al momento, importare i componenti ogni singola volta sembra ripetitivo.

Con i componenti che vogliamo riutilizzare in tutti i nostri file MDX, come possiamo importarli automaticamente, cioè senza duplicare manualmente l'importazione in ogni documento MDX?

Per ottenere questo, sfrutteremo il pacchetto `astro-auto-import`.

Con `astro-auto-import`, possiamo facilmente importare componenti o moduli automaticamente e utilizzarli nei file MDX senza la necessità di importare manualmente.

Innanzitutto, installa `astro-auto-import`:

```md
npm install astro-auto-import
```

`astro-auto-import` funziona come un'integrazione di Astro. Per usarlo, dobbiamo aggiornare il file di configurazione del progetto `astro.config.mjs` come mostrato di seguito:

```js
// other imports ...
// import AutoImport
import AutoImport from "astro-auto-import";

export default defineConfig({
  integrations: [
    // Pass AutoImport in the integrations array
    AutoImport({
      imports: [
        /**
         * Generates:
         * import Intro from './src/components/Intro.astro';
         */
        "./src/components/Intro.astro",
        "./src/components/Note.astro",
        /**
         * Generates:
         * import { YouTube } from 'astro-embed';
         */
        { "astro-embed": ["YouTube"] },
      ],
    }),
    react(),
    tailwind(),
    mdx(),
  ],
});
```

Per utilizzare `AutoImport` lo passiamo nell'array `integrations` e invochiamo `AutoImport` con un elenco di importazioni:

```js
AutoImport({
  imports: [
    "./src/components/Intro.astro",
    "./src/components/Note.astro",
    { "astro-embed": ["YouTube"] },
  ],
});
```

Le `imports` rappresentano un elenco di importazioni da aggiungere automaticamente ai nostri file MDX.

Una stringa con il percorso dell'importazione come `"./src/components/Intro.astro"` genererà un'importazione predefinita come `import Intro from './src/components/Intro.astro'`.

Un oggetto come `{ "astro-embed": ["YouTube"] }` genera un'importazione nominata come `import { Tweet, YouTube } from 'astro-embed'`.

Con questi in atto, dobbiamo ora rimuovere le importazioni manuali nei file MDX e fare affidamento sulla magia di `AutoImport` ✨

Fantastico!

## Integrazione in evidenza: Astro SEO

Hai già visto molte integrazioni di Astro! Pensa a `@astrojs/react` per avere isole React in un progetto Astro, o all'integrazione ufficiale `@astrojs/tailwind` per utilizzare tailwind in Astro.

In generale, le integrazioni aggiungono nuove funzionalità e comportamenti a un progetto Astro, di solito con solo poche righe di codice.

Sembra una vittoria!

In questa sezione, parliamo di `astro-seo`, un'integrazione che rende semplice aggiungere informazioni rilevanti per la SEO a qualsiasi app Astro.

Conosci il rodeo.

Innanzitutto, installa l'integrazione:

```js
npm install astro-seo
```

Per utilizzare `astro-seo`, importiamo il componente `SEO` e passiamo le proprietà rilevanti come visto di seguito:

```js
// 📂 src/layouts/BaseLayout.astro
---
import { SEO } from "astro-seo";
// ...
---
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />

    <SEO
      title={title}
      description={description}
      openGraph={{
        basic: {
          title,
          type: "website",
          image: "https://react.dev/images/og-home.png",
        },
      }}
      twitter={{
        creator: "@reactjs",
      }}
      extend={{
        meta: [
          {
            name: "twitter:image",
            content: "https://react.dev/images/og-home.png",
          },
          { name: "twitter:title", content: "@reactjs" },
          {
            name: "twitter:description",
            content: description,
          },
        ],
      }}
    />
  {/** ... **/}
</head>
{/** ... **/}
</html>
```

Questo genererà i meta tag rilevanti, inclusi i meta tag open-graph per un'applicazione più conforme alla SEO.

## Pagine 404 personalizzate in Astro

Le pagine 404 personalizzate sono facili da capire in Astro. Crea una pagina `404.astro` o qualsiasi altra pagina rilevante che termina in `src/pages`. Questo creerà una pagina `404.html` che la maggior parte dei servizi di distribuzione utilizzerà se viene richiesta una pagina non valida e non trovata.

Facciamolo per il nostro progetto.

Crea una pagina `404.astro` in `src/pages` con il seguente contenuto:

```js
// 📂 src/pages/404.astro
---
import BaseLayout from "@layouts/BaseLayout.astro";
---

<BaseLayout title="Redirecting ..." page="index" />

<script is:inline>
// lazy redirect. This is better done server-side: discussed in the next book's chapter
const { pathname } = window.location;

window.location.replace(`https://www.react.dev${pathname}`);
</script>
```

La nostra pagina `404` ha una svolta.

Rende una pagina vuota tramite `<BaseLayout />` e reindirizza automaticamente l'utente al percorso associato su `www.react.dev`. Viola!

Prova questo visitando il link di riferimento API sulla homepage.

<figure>
    <img src="images/ch5/CleanShot%202023-07-10%20at%2007.28.40.png" width="70%" alt="The API reference link." align="center">
    <figcaption><em>The API reference link.</em></figcaption>
    <br><br><br>
</figure>

## Conclusione

Costruire applicazioni ricche di contenuti è proprio il punto forte di Astro! Con le collezioni di contenuti, possiamo costruire grandi applicazioni guidate dai contenuti con organizzazione e fiducia.

[^1]: Per i file Markdown, è possibile utilizzare un numero di plugin come [https://rehype-pretty-code.netlify.app/](https://rehype-pretty-code.netlify.app/)
