# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

<br /> 
<br />

[![](/images/ch3/watch-instead@3x.png)](https://ohans.me/understanding-astro-udemy)

<br /> 
<br />

[![](/images/ch3/view-project.png)](https://github.com/understanding-astro/astro-islands-showcase)

<br /> 
<br />

## Capitolo 4: La vita segreta delle Astro Component Islands

Le component islands sono il segreto della narrativa super-veloce di Astro. È il momento di imparare tutto su di esse.

## Cosa imparerai

- Esperienza pratica con i componenti dei framework in Astro.
- L'idratazione responsabile e perché è importante.
- Come funzionano le component islands in Astro.
- Perché le islands sono essenziali.

## Come funzionano le islands in Astro

Supponiamo di avere un'applicazione Astro con contenuto statico: una barra di navigazione, un contenuto principale, un footer e un pannello laterale.

<figure>
    <img src="images/ch4/a.png" width="70%" alt="Una struttura di pagina Astro statica." align="center">
    <figcaption><em>Una struttura di pagina Astro statica.</em></figcaption>
    <br><br><br>
</figure>

Se abbiamo bisogno di introdurre contenuto interattivo nel pannello laterale dell'applicazione, come potremmo farlo?

<figure>
    <img src="images/ch4/b.png" width="70%" alt="Aggiungere contenuto interattivo alla pagina statica." align="center">
    <figcaption><em>Aggiungere contenuto interattivo alla pagina statica.</em></figcaption>
    <br><br><br>
</figure>

Astro fornisce i seguenti modi per farlo:

- Abbiamo visto come funziona: introdurre un elemento `<script>` per gestire l'interattività all'interno del tuo componente Astro.
- Usare un componente di un framework supportato e sfruttare una component island.

La seconda opzione è il focus di questo capitolo.

Al momento della scrittura, Astro ti permette di usare componenti costruiti con `React`, `Preact`, `Svelte`, `Vue`, `SolidJS`, `AlpineJS` o `Lit` nei tuoi componenti Astro. D'ora in poi, mi riferirò a questi come **componenti di framework**.

<figure>
    <img src="images/ch4/framework-components.png" width="70%" alt="Sfruttare i componenti di framework in Astro." align="center">
    <figcaption><em>Sfruttare i componenti di framework in Astro.</em></figcaption>
    <br><br><br>
</figure>

Quindi, perché dovremmo usare i componenti di framework e non semplicemente fornire supporto nativo tramite un elemento `<script>`?

Sarebbe meglio attenersi a un elemento `<script>` nei casi in cui puoi cavartela con Javascript o Typescript vanilla. Tuttavia, ci sono casi in cui potremmo preferire un componente di framework. Ad esempio:

-**Sistemi di design**: utilizzare un sistema di design preesistente in un progetto Astro può far risparmiare tempo, a seconda del caso d'uso. Aiuta anche a mantenere tutte le tue applicazioni con lo stesso aspetto e comportamento.

-**Open-source**: potremmo considerare di utilizzare un componente di framework open-source ricco di funzionalità già esistente invece di costruire da zero un componente altamente interattivo. In questo modo, possiamo facilmente utilizzare un componente di framework open-source in Astro.

-**Facilità di sviluppo**: potremmo trovare più facile, gestibile e veloce costruire interfacce utente ricche e stateful tramite componenti di framework rispetto a Javascript / Typescript vanilla forniti in `<script>`.

<br />

Per utilizzare un componente di framework in Astro, sfruttiamo le component islands.

Torniamo al nostro esempio di applicazione.

Supponendo di aver valutato i pro e i contro e deciso di introdurre un componente di framework, la sezione seguente evidenzia i passaggi da seguire.

### Passaggio 1: Costruire un sito Astro

Non possiamo usare componenti di framework senza avere un sito Astro in cui usarli.

Abbiamo già visto come costruire siti statici con Astro, quindi non è necessario creare un nuovo progetto statico. Invece, iniziamo un nuovo progetto Astro che ho preparato.

Clona il progetto:

```bash
git clone https://github.com/understanding-astro/astro-islands-visual-example.git
```

Poi, installa le dipendenze e avvia l'applicazione tramite i seguenti comandi:

```bash
npm install
npm run start
```

Questo eseguirà il progetto su una delle tue porte locali.

<figure>
    <img src="images/ch4/CleanShot%202023-03-11%20at%2014.06.52@2x.png" width="70%" alt="Il progetto di esempio visivo delle Astro islands." align="center">
    <figcaption><em>Il progetto di esempio visivo delle Astro islands.</em></figcaption>
    <br><br><br>
</figure>

Il progetto assume la stessa forma del nostro esempio ipotetico: ha una navigazione, un contenuto principale, un footer e un pannello laterale.

<figure>
    <img src="images/ch4/a-1.png" width="70%" alt="Una struttura di pagina Astro statica." align="center">
    <figcaption><em>Una struttura di pagina Astro statica.</em></figcaption>
    <br><br><br>
</figure>

All'interno del pannello laterale, c'è uno `slot` per rendere il nostro contenuto interattivo tramite un componente di framework.

In `src/pages/index.astro`, troverai il codice responsabile del rendering della pagina come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
import DefaultIslandLayout from "../layouts/DefaultIslandLayout.astro";
---

<DefaultIslandLayout />
```

`DefaultIslandLayout` fornisce il layout per l'intera pagina e include uno `slot` per il rendering di qualsiasi elemento figlio passato ad esso. Inizializza il progetto localmente e dai un'occhiata!

### Passaggio 2: Installa l'integrazione del framework

Astro fornisce integrazioni ufficiali per i componenti dei framework supportati. In questo esempio, useremo il framework `react`.

È importante notare che i passaggi descritti qui sono gli stessi indipendentemente dal componente del framework che scegli. Pertanto, mi attengo a `react` poiché molti più sviluppatori lo utilizzano.

Il modo più conveniente per aggiungere l'integrazione del framework è utilizzare il comando `astro add`, ad esempio, per aggiungere `react`, esegui i seguenti comandi:

```bash
# usando NPM
npx astro add react
# Usando Yarn
yarn astro add react
# Usando PNPM
pnpm astro add react
```

Questo aggiungerà automaticamente le dipendenze del framework rilevanti al nostro progetto.

<figure>
    <img src="images/ch4/CleanShot%202023-03-11%20at%2014.56.20@2x.png" width="70%" alt="Esecuzione di astro add react." align="center">
    <figcaption><em>Esecuzione di astro add react.</em></figcaption>
    <br><br><br>
</figure>

Il comando aggiornerà automaticamente anche la configurazione del nostro progetto, `astro.config.mjs`, per includere l'integrazione del framework.

<figure>
    <img src="images/ch4/CleanShot%202023-03-11%20at%2014.57.00@2x.png" width="70%" alt="Aggiornamento del file di configurazione del progetto." align="center">
    <figcaption><em>Aggiornamento del file di configurazione del progetto.</em></figcaption>
    <br><br><br>
</figure>

Fondamentalmente, questo suddivide l'installazione di un framework nel nostro progetto Astro in due processi distinti:

1.  Installare le dipendenze del framework.
2.  Aggiungere l'integrazione del framework rilevante nel file di configurazione del progetto.

Se non avessimo utilizzato il comando `Astro add`, avremmo potuto ottenere gli stessi risultati manualmente installando le dipendenze del framework e aggiungendo l'integrazione del framework nel file di configurazione del nostro progetto.

### Passaggio 3: Scrivi il componente del framework

Il nostro componente del framework sarà un contatore glorificato. Supponendo che la pagina consista in un articolo che un lettore può votare, costruiremo un pulsante di voto.

<figure>
    <img src="images/ch4/upvote-counter.png" width="50%" alt="Il contatore di voti illustrato." align="center">
    <figcaption><em>Il contatore di voti illustrato.</em></figcaption>
    <br><br><br>
</figure>

Ecco il componente React `UpvoteContent` annotato:

```js
<!-- 📂 src/components/UpvoteContent.tsx -->

import { useState } from "react";

// Il numero massimo di voti disponibili
const MAX_COUNT = 50;

export const UpvoteContent = () => {
  // lo stato iniziale del contatore di voti
  const [upvoteCount, setUpvoteCount] = useState(0);

  return (
    <div>
      <button
       // aggiorna lo stato quando un utente clicca sul contatore. controlla se
       // Il valore massimo del conteggio è stato raggiunto prima.
        onClick={() => {
          setUpvoteCount((prevCount) =>
            prevCount < MAX_COUNT ? prevCount + 1 : prevCount
          );
        }}
      >
       { /** Icona SVG del contatore di voti. abbreviata per brevità **/}
        <svg />
        Upvote
      </button>

      <div>
        <div>{`${upvoteCount} upvotes`}</div>

		{/** mostra una barra visiva crescente in base al conteggio dei voti **/}
        <div
          style={{
            width: `${upvoteCount}%`,
          }}
        />

		{/** mostra un avviso se è stato raggiunto il conteggio massimo **/}
        {upvoteCount === MAX_COUNT && (
          <div>
            Max upvote raggiunto
          </div>
        )}
      </div>
    </div>
  );
};

```

Non preoccuparti se non capisci `react`. L'obiettivo qui è sapere come lavorare con i componenti del framework in Astro. Potremmo costruire lo stesso componente utilizzando qualsiasi altro framework che scegliamo, ad esempio Vue o Svelte.

### Passaggio 4: Renderizza il componente del framework

Procediamo e renderizziamo il componente del framework come mostrato di seguito:

```js
<!-- 📂 src/pages/none.astro -->
---
import { UpvoteContent } from "../components/UpvoteContent.jsx";
import DefaultIslandLayout from "../layouts/DefaultIslandLayout.astro";
---

<DefaultIslandLayout>
  <UpvoteContent />
</DefaultIslandLayout>
```

- Crea una nuova pagina in `src/pages/none.astro`
- Renderizza il componente `UpvoteContent` come figlio di `DefaultIslandLayout`, cioè:

  ```js
  <DefaultIslandLayout>
    <UpvoteContent />
  </DefaultIslandLayout>
  ```

- `DefaultIslandLayout` prende il componente figlio `UpvoteContent` e lo renderizza all'interno del suo slot di layout.

Ora, apri la pagina `/none` nel browser e dovremmo avere il componente `UpvoteContent` renderizzato.

<figure>
    <img src="images/ch4/CleanShot%202023-03-13%20at%2012.59.52@2x.png" width="70%" alt="Renderizzazione del componente del framework." align="center">
    <figcaption><em>Renderizzazione del componente del framework.</em></figcaption>
    <br><br><br>
</figure>

Il contatore di voti è stato renderizzato con successo, ma cliccando sul pulsante non aumenta il conteggio!

Cosa sta succedendo? 🥹

#### Non è un bug. È una caratteristica.

Per impostazione predefinita, quando renderizzi un componente del framework, Astro lo renderizza automaticamente in HTML in anticipo, cioè Astro rimuove tutto il JavaScript del componente.

Fondamentalmente, non ottieni interattività dai componenti del framework per impostazione predefinita.

<figure>
    <img src="images/ch4/no-js-by-default.png" width="50%" alt="#NoJavscriptByDefault" align="center">
    <figcaption><em>Se Astro lanciasse una campagna su Twitter, #NoJavscriptByDefault sarebbe un ottimo hashtag.</em></figcaption>
    <br><br><br>
</figure>

Così com'è, ciò che abbiamo attualmente non è tecnicamente un'isola. Abbiamo il markup del componente renderizzato senza interattività.

## Idratazione responsabile

Astro ti aiuta a minimizzare il gonfiore di Javascript quando usi i componenti del framework sfruttando l'idratazione responsabile.

Se Astro renderizza il tuo componente del framework al `100%` in HTML, come idrati (rendi interattivo) il componente del framework?

Nel contesto dello sviluppo di Astro, l'idratazione responsabile si riferisce al fatto che Astro non prende decisioni su quando idratare il tuo componente del framework e lascia tale decisione interamente allo sviluppatore.

Questo è potente ma comporta l'onere della decisione che ricade su di noi - sviluppatori.

Quando devono essere prese decisioni tecniche come questa, devono essere prese in base a requisiti specifici. In questo caso, la decisione risiede nella valutazione di due criteri, ovvero **priorità** e **interattività**.

- Priorità: questo è un elemento dell'interfaccia utente ad alta o bassa priorità?
- Interattività: questo elemento dovrebbe essere interattivo il prima possibile?

Possiamo rappresentarlo su un piano 2D come segue:

<figure>
    <img src="images/ch4/hydration-plane.png" width="70%" alt="Rappresentare la priorità e l'interattività su un piano 2D." align="center">
    <figcaption><em>Rappresentare la priorità e l'interattività su un piano 2D.</em></figcaption>
    <br><br><br>
</figure>

Ci sono quattro attributi che puoi passare al tuo componente del framework renderizzato, ad esempio,

```js
<ReactComponent attribute />
```

Questi attributi sono chiamati direttive client (o, più genericamente, direttive template). Ecco le cinque direttive client che controllano l'idratazione del tuo componente del framework:

- `client:load`
- `client:only`
- `client:visible`
- `client:media`
- `client:idle`

<figure>
    <img src="images/ch4/responsible-hydration-astro-plane.png" width="70%" alt="Rappresentare le direttive client template su un piano di priorità - interattività." align="center">
    <figcaption><em>Rappresentare le direttive client template su un piano di priorità - interattività.</em></figcaption>
    <br><br><br>
</figure>

### client:load

`client:load` dovrebbe essere utilizzato per elementi dell'interfaccia utente ad alta priorità che devono essere interattivi il prima possibile.

- Priorità: alta
- Interattività: alta

Possiamo procedere e renderizzare il nostro componente `UpvoteContent` come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
import { UpvoteContent } from "../components/UpvoteContent.jsx";
import DefaultIslandLayout from "../layouts/DefaultIslandLayout.astro";
---

<DefaultIslandLayout>
  <UpvoteContent client:load />
</DefaultIslandLayout>
```

Ecco i passaggi di idratazione:

1. Renderizza l'HTML del componente (non idratato).
2. Attendi che la pagina si carichi.
3. Carica il JavaScript del componente.
4. Idrata il componente.

L'evento di caricamento viene attivato quando la pagina è stata caricata, inclusi tutti i file dipendenti come fogli di stile, script, iframe e immagini.

È importante notare che cliccando sul pulsante di voto non si attiveranno voti prima dell'idratazione.

### client:only

`client:only` si comporta in modo simile a `client:load`. Dovrebbe essere utilizzato per elementi in cui si desidera saltare il rendering lato server (il componente non verrà inizialmente renderizzato in HTML) ma renderlo interattivo non appena viene mostrato all'utente sul client.

- Priorità: media (va bene non mostrare l'HTML iniziale del componente)
- Interattività: alta (non appena viene mostrato all'utente)

Possiamo procedere e renderizzare il nostro componente `UpvoteContent` come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
import { UpvoteContent } from "../components/UpvoteContent.jsx";
import DefaultIslandLayout from "../layouts/DefaultIslandLayout.astro";
---

<DefaultIslandLayout>
  <UpvoteContent client:only="react" />
</DefaultIslandLayout>
```

È essenziale passare il nome del framework come mostrato sopra. Altrimenti, Astro non sa quale JavaScript del framework caricare. Questo perché non viene determinato sul server.

```js
<ReactComponent client:only="react" />
<PreactComponent client:only="preact" />
<SvelteComponent client:only="svelte" />
<VueComponent client:only="vue" />
<SolidComponent client:only="solid-js" />
```

Ecco i passaggi di idratazione:

1. Non renderizzare l'HTML del componente.
2. Attendi che la pagina si carichi.
3. Carica il JavaScript del componente.
4. Idrata il componente.

La differenza tra `client:only` e `client:load` è se renderizzare un HTML statico del componente prima che l'elemento sia interattivo. `client:only` è particolarmente utile quando si renderizzano componenti che richiedono API del client (browser).

### client:visible

`client:visible` dovrebbe essere utilizzato per elementi dell'interfaccia utente a bassa priorità sotto la piega (lontano dalla parte superiore della pagina) o che richiedono molte risorse; non vuoi caricarli se l'utente non vede mai il componente.

- Priorità: bassa
- Interattività: bassa

Possiamo procedere e renderizzare il nostro componente `UpvoteContent` come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
import LargeMainContentLayout from "../layouts/LargeMainContentLayout.astro";
import { UpvoteContent } from "../components/UpvoteContent.jsx";
---

<LargeMainContentLayout>
  <UpvoteContent client:visible />
</LargeMainContentLayout>
```

Nota che sto importando un layout diverso `LargeMainContentLayout` nel blocco di codice sopra. Il layout è responsabile di spingere l'isola fuori dalla visualizzazione iniziale.

Ecco i passaggi di idratazione:

1. Renderizza l'HTML del componente.
2. Attendi che l'elemento sia visibile (utilizza `IntersectionObserver`).
3. Carica il JavaScript del componente.
4. Idrata il componente.

### client:media

`client:media` dovrebbe essere utilizzato per elementi dell'interfaccia utente a bassa priorità visibili solo su dimensioni dello schermo specifiche, ad esempio, toggle della barra laterale.

- Priorità: bassa
- Interattività: bassa

Possiamo procedere e renderizzare il nostro componente `UpvoteContent` come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
import { UpvoteContent } from "../components/UpvoteContent.jsx";
import DefaultIslandLayout from "../layouts/DefaultIslandLayout.astro";
---

<DefaultIslandLayout>
  <UpvoteContent client:media="(max-width: 30em)" />
</DefaultIslandLayout>
```

Ecco i passaggi di idratazione:

1. Renderizza l'HTML del componente.
2. Verifica se la query multimediale corrisponde.
3. Carica il JavaScript del componente.
4. Idrata il componente.

### client:idle

`client:idle` dovrebbe essere utilizzato per elementi dell'interfaccia utente a bassa priorità che non devono essere immediatamente interattivi.

- Priorità: media
- Interattività: media (priorità inferiore rispetto a `client:load`)

Possiamo procedere e renderizzare il nostro componente `UpvoteContent` come mostrato di seguito:

```js
// 📂 src/pages/index.astro
---
import { UpvoteContent } from "../components/UpvoteContent.jsx";
import DefaultIslandLayout from "../layouts/DefaultIslandLayout.astro";
---

<DefaultIslandLayout>
  <UpvoteContent client:idle />
</DefaultIslandLayout>
```

Ecco i passaggi di idratazione visualizzati:

1. Renderizza l'HTML del componente.
2. Attendi che la pagina si carichi.
3. Attendi che venga attivato l'evento `requestIdleCallback`.
   > Se `requestIdleCallback` non è supportato, utilizza solo l'evento `load` del documento.
4. Carica il JavaScript del componente.
5. Idrata il componente.

## Utilizzo di più framework

Teoricamente, possiamo utilizzare più componenti di framework in un'applicazione Astro. Questa è una funzionalità potente, ma non dovrebbe essere abusata.

Fa sicuramente delle demo potenti di ciò che è possibile con Astro. Tuttavia, ci sono solo pochi casi nel mondo reale in cui potremmo volerlo fare, ad esempio, componendo micro frontend autonomi su una pagina Astro.

All'interno di un componente Astro, il seguente è valido:

```js
---
 // importa diversi componenti del framework
 import SpecialReactComponent from '../components/
SpecialReactComponent.jsx'

 import SpecialVueComponent from '../components/
SpecialVueComponent.jsx'


import SpecialSvelteComponent from '../components/
SpecialSvelteComponent.jsx'
---

<!-- renderizza i componenti -->
<SpecialReactComponent client:load/>
<SpecialVueComponent client:idle/>
<SpecialSvelteComponent client:load/>
```

Vediamo un esempio reale in pratica.

### Un contatore di voti in Vue

Ricorda che abbiamo costruito il componente `UpvoteContent` iniziale utilizzando React. Ora creeremo il componente `UpvoteContent` utilizzando Vue e renderizzeremo entrambi i componenti nel nostro progetto Astro.

Ecco l'implementazione annotata:

```vue
<!-- 📂 src/components/UpvoteContent.vue -->
<script>
export default {
  data() {
   // proprietà dei dati utilizzate nel template UI
    return {
      upvoteCount: 0,
      maxUpvoteCount: 50,
    };
  },
  methods: {
	// metodo chiamato quando si clicca sul pulsante di voto
    upvote() {
      if (this.upvoteCount < this.maxUpvoteCount) {
        this.upvoteCount++;
      }
    },
  },
};
</script>

<template>
  <div>
    <button
	  // Allegare un gestore di eventi click e invocare "upvote".
      @click="upvote"
    >
	 {/** SVG abbreviato per brevità **/}
      <svg ../>
      Upvote
    </button>

    <div>
      <div>
        Vue
      </div>
      <div>{{ `${upvoteCount} upvotes` }}</div>

	   {/** Aumenta la larghezza del div in base alla "percentuale di conteggio" **/}
      <div :style="{ width: `${upvoteCount}%` }" />

		{/** Renderizza questa sezione solo se
		  il conteggio è uguale al conteggio massimo **/}
      <div
        v-if="upvoteCount === maxUpvoteCount"
      >
        Max upvote raggiunto
      </div>
    </div>
  </div>
</template>
```

E questo è tutto!

### Renderizzazione di diversi componenti del framework

Il processo di renderizzazione dei componenti del framework è essenzialmente lo stesso. Procediamo e renderizziamo i componenti `UpvoteContent` React e Vue su una nuova pagina, come mostrato di seguito:

```js
<!-- 📂 src/pages/multiple-frameworks.astro -->
---
import { UpvoteContent } from "../components/UpvoteContent.jsx";
import UpvoteContentVue from "../components/UpvoteContent.vue";
import DefaultIslandLayout from "../layouts/DefaultIslandLayout.astro";
---

<DefaultIslandLayout>
  <UpvoteContent client:load />
  <UpvoteContentVue client:load />
</DefaultIslandLayout>
```

- Creiamo una nuova pagina in `pages/multiple-frameworks.astro`.
- Importiamo entrambi i componenti React e Vue.
- Renderizziamo entrambi i componenti in un modello identico e con la stessa direttiva client, `client:load`.

È anche essenziale aggiungere il supporto Vue al progetto eseguendo il seguente comando:

```js
npx astro add vue
```

Questo installerà le dipendenze Vue rilevanti e aggiungerà il supporto per l'integrazione nel file di configurazione di Astro.

Una volta fatto ciò, possiamo visualizzare l'applicazione in esecuzione sulla rotta `/multiple-frameworks`.

<figure>
    <img src="images/ch4/CleanShot%202023-03-13%20at%2015.39.40@2x.png" width="70%" alt="Il componente React e Vue renderizzato in una singola rotta della pagina Astro." align="center">
    <figcaption><em>Il componente React e Vue renderizzato in una singola rotta della pagina Astro.</em></figcaption>
    <br><br><br>
</figure>

Come previsto, entrambi i componenti sono stati renderizzati e funzionano come previsto.

## Condivisione dello stato tra le component islands

Man mano che lavoriamo con le component islands in Astro, inevitabilmente avrai bisogno di condividere determinati stati dell'applicazione tra le component islands.

<figure>
    <img src="images/ch4/islands-share-state.png" width="70%" alt="Condivisione dello stato tra due isole di voto." align="center">
    <figcaption><em>Condivisione dello stato tra due isole di voto.</em></figcaption>
    <br><br><br>
</figure>

Ad esempio, supponiamo di voler condividere gli stessi valori del contatore tra i nostri componenti `UpvoteContent`.

Indipendentemente dal framework del componente, ogni framework ha il proprio costrutto per condividere lo stato dell'interfaccia utente tra i componenti, ad esempio, tra i componenti React o Vue.

Tuttavia, quando si lavora all'interno dei componenti Astro, abbiamo bisogno di una soluzione che funzioni in modo agnostico rispetto al framework, cioè non legata a un singolo framework.

Ecco alcune ottime soluzioni agnostiche rispetto al framework che possiamo scegliere:

- **Signals**: Questi sono ottimi per esprimere lo stato basato su principi reattivi. Possiamo utilizzare [signals da Preact](https://github.com/preactjs/signals), [signia da tldraw](https://github.com/tldraw/signia) o [Solid signals](https://www.solidjs.com/docs/latest) al di fuori di un contesto di componente.
- **[API di reattività di Vue](https://vuejs.org/guide/scaling-up/state-management.html#simple-state-management-with-reactivity-api)**: Questa può essere una soluzione pronta all'uso eccellente se utilizzi già componenti Vue nel tuo progetto Astro.
- **[Store di Svelte](https://svelte.dev/tutorial/writable-stores)**: Questa può essere anche una soluzione pronta all'uso eccellente se utilizzi già componenti Svelte nel tuo progetto Astro.
- **[Nano stores](https://github.com/nanostores/nanostores)**: Questa è una piccola libreria agnostica rispetto al framework per la gestione dello stato.

In questo esempio, utilizzeremo Nano stores principalmente perché sono leggeri (meno di 1kb) e non aggiungono molta impronta di Javascript alla nostra applicazione.

### Come funziona nano store

A un livello alto, ciò che stiamo cercando di ottenere è rimuovere i valori di stato dai nostri componenti del framework e gestirli tramite `nanostores`.

Creeremo una nuova variabile di stato `upvoteCounter` all'interno di nanostore. Propagheremo quindi le modifiche a questa variabile di stato ai nostri componenti del framework.

<figure>
    <img src="images/ch4/nanostore-share-variable.png" width="70%" alt="Propagazione delle variabili di stato da nanostore." align="center">
    <figcaption><em>Propagazione delle variabili di stato da nanostore.</em></figcaption>
    <br><br><br>
</figure>

### Installa nano store

Per utilizzare nanostore, dobbiamo installare la libreria nel nostro progetto. Esegui il seguente comando di installazione:

```bash
npm install nanostores @nanostores/vue @nanostores/react
```

- `nanostores` rappresenta la libreria di base per creare e gestire i nostri valori di stato
- Per garantire che il componente del framework venga renderizzato nuovamente ogni volta che un valore di stato cambia, utilizzeremo le integrazioni React e Vue per nanostores tramite `@nanostores/react` e `@nanostores/vue`, rispettivamente.

### Crea il valore di stato

Il nostro esempio include la condivisione del valore del conteggio dei voti tra più componenti del framework.

Per creare un valore di stato, nanostores utilizza gli atomi per memorizzare stringhe, numeri e array.

Creiamo un atomo per memorizzare la variabile di stato del contatore:

```js
<!-- 📂 src/stores/upvote.ts -->
import { atom } from "nanostores";

export const upvoteCountStore = atom(0);
```

- Creiamo un nuovo file in `src/stores/upvote.ts`.
- Importiamo `atom` da `nanostore`.
- Creiamo un nuovo valore di stato numerico chiamato `upvoteCountStore`.

Possiamo pensare agli atomi come piccoli pezzi di stato da condividere tra i componenti della nostra applicazione.

### Utilizzo del valore di stato nei componenti del framework

Nel componente React, sfrutteremo il hook `useStore` fornito in `@nanostores/react` per recuperare il valore di stato da `upvoteCountStore`:

```js
// 📂 src/components/UpvoteContent.tsx

import { useStore } from "@nanostores/react";
import { upvoteCountStore } from "../stores/upvote";

const MAX_COUNT = 50;

export const UpvoteContent = () => {
  // Ottieni il valore di stato dal negozio creato
  const upvoteCount = useStore(upvoteCountStore);

  return (
    <div>
      <button
        onClick={() => {
          if (upvoteCount < MAX_COUNT) {
            //Aggiorna il negozio tramite il metodo set
            upvoteCountStore.set(upvoteCount + 1);
          }
        }}
      >
        {/** Il resto del codice rimane lo stesso **/}
        Upvote
      </button>
      {/** Il resto del codice rimane lo stesso **/}
    </div>
  );
};
```

Il codice è stato annotato per facilità di comprensione. Dai un'occhiata.

Con il componente Vue, possiamo sfruttare `props` per la reattività come mostrato di seguito:

```html
<script>
  import { useStore } from "@nanostores/vue";
  import { upvoteCountStore } from "../stores/upvote";

  export default {
    // imposta i props da utilizzare nel template UI
    setup(props) {
      return {
        // Imposta il valore di upvoteCount dal negozio
        upvoteCount: useStore(upvoteCountStore),
        maxUpvoteCount: 50,
      };
    },

    methods: {
      upvote() {
        if (this.upvoteCount < this.maxUpvoteCount) {
          // Aggiorna il negozio tramite il metodo set
          upvoteCountStore.set(this.upvoteCount + 1);
        }
      },
    },
  };
</script>

<template> { /** Il resto del codice rimane lo stesso **/} </template>
```

Fantastico!

Ora, se proviamo l'applicazione, entrambi i componenti del framework dovrebbero avere valori di voto sincronizzati!

<figure>
    <img src="images/ch4/CleanShot%202023-03-15%20at%2007.20.20.png" width="70%" alt="Valori di stato di voto sincronizzati tramite nanostores." align="center">
    <figcaption><em>Valori di stato di voto sincronizzati tramite nanostores.</em></figcaption>
    <br><br><br>
</figure>

## Passaggio di props e children ai componenti del framework

La maggior parte dei componenti del framework supporta la ricezione di dati tramite props e children. Questi sono ugualmente supportati quando si renderizzano componenti del framework in Astro.

Ad esempio, attualmente abbiamo l'etichetta del pulsante di voto hardcoded.

<figure>
    <img src="images/ch4/CleanShot%202023-05-19%20at%2018.06.54@2x.png" width="70%" alt="L'etichetta del voto." align="center">
    <figcaption><em>L'etichetta del voto.</em></figcaption>
    <br><br><br>
</figure>

Potremmo renderla dinamica tramite props come mostrato di seguito:

```html
// 📂 src/pages/load.astro --- import { UpvoteContent } from
"../components/UpvoteContent.jsx"; import DefaultIslandLayout from
"../layouts/DefaultIslandLayout.astro"; ---

<DefaultIslandLayout>
  <UpvoteContent client:load label="Click" />
</DefaultIslandLayout>
```

Gestiremmo quindi il prop nel componente React `UpvoteContent` come al solito:

```ts
// 📂 src/components/UpvoteContent.tsx
export const UpvoteContent = (props: { label: string }) => {
  // ... render props.label
};
```

È importante notare che possiamo passare qualsiasi primitiva come props e funzioneranno come previsto.

Tuttavia, fai attenzione con i props funzione. I props funzione funzioneranno solo durante il rendering lato server e falliranno quando utilizzati in un componente client idratato, ad esempio, come gestore di eventi. Questo perché le funzioni non possono essere serializzate (trasferite dal server al client).

I children sono spesso trattati come un tipo di prop - a seconda del componente del framework utilizzato. Ad esempio, React, Preact e Solid utilizzano il prop speciale `children`, mentre Svelte e Vue utilizzano l'elemento `<slot />`. Questi sono entrambi supportati quando si lavora con i componenti del framework in Astro.

Ad esempio, con il nostro componente React `<UpvoteContent />`, potremmo procedere e ricevere una descrizione del componente come `children`:

```js
<UpvoteContent client:load>
  <em>Un contatore di voti creato utilizzando React</em>
</UpvoteContent>
```

Questo non cambierà nulla finché non gestiamo esplicitamente il prop `children` all'interno del componente `<UpvoteContent>`, come mostrato di seguito:

```js
// Il componente accetta props come argomento
export const UpvoteContent = (props: PropsWithChildren<{}>) => {
  const upvoteCount = useStore(upvoteCountStore);

  return (
    <>
      {/** Renderizza il contenuto del prop children **/}
      <div>{props.children}</div>

      <div>{/** Il resto del componente va qui **/}</div>
    </>
  );
};
```

<figure>
    <img src="images/ch4/CleanShot%202023-03-15%20at%2012.50.27.png" width="70%" alt="Renderizzazione dell'elemento figlio del componente React." align="center">
    <figcaption><em>Renderizzazione dell'elemento figlio del componente React.</em></figcaption>
    <br><br><br>
</figure>

Con il nostro componente Vue `<UpvoteContent />`, potremmo ugualmente ricevere una descrizione del componente come children:

```js
<UpvoteContentVue client:load>
  <em>Un contatore di voti creato utilizzando Vue</em>
</UpvoteContentVue>
```

Tuttavia, dobbiamo fare riferimento a questo tramite un elemento `<slot>`. Questa è una differenza fondamentale nel modo in cui librerie come React / Preact e Vue / Svelte gestiscono i riferimenti al prop children.

Ecco come fare riferimento all'elemento children in `UpvoteContentVue`:

```js
// 📂 src/components/UpvoteContent.vue
<template>
 <div>
  <div>
    <!-- l'elemento slot renderizza l'elemento children -->
    <slot />
  </div>

  <div>
   <!-- Il resto del template va qui -->
  </div>
 </div>
</template>
```

Inoltre, possiamo utilizzare più slot per raggruppare e fare riferimento ai children all'interno dei nostri componenti del framework.

Considera il seguente esempio con più elementi children:

```js
---
 import { UpvoteContent } from "../components/UpvoteContent.jsx"
---


<UpvoteContent>
  <ul slot="social-links">
	<li><a href="https://twitter.com/understanding-astro">Twitter</a></li>
    <li><a href="https://github.com/understanding-astro">GitHub</a></li>
  </ul>

  <em slot="description">Un contatore di voti creato utilizzando React</em>
</UpvoteContent>
```

Nota che abbiamo due nodi children riferiti dai nomi degli slot `social-links` e `description`, rispettivamente.

All'interno di `<UpvoteContent />`, possiamo fare riferimento a questi separatamente come mostrato di seguito:

```js
export const UpvoteContent = ({ props }) => {
  return (
    <>
      <div>{props.description}</div>
      <div>{props.socialLinks}</div>
      {/** ... **/}
    </>
  );
};
```

È importante notare che i nomi degli slot in `kebab-case` nel componente Astro sono riferiti come valori in `camelCase` sull'oggetto `props`.

<figure>
    <img src="images/ch4/kebab_to_camel_case.png" width="70%" alt="Fare riferimento ai nomi degli slot in kebab-case come camelCase in React o Preact." align="center">
    <figcaption><em>Fare riferimento ai nomi degli slot in kebab-case come camelCase in React o Preact.</em></figcaption>
    <br><br><br>
</figure>

In Svelte e Vue, gli slot saranno riferiti utilizzando un elemento `<slot>` con un attributo `name`. Ecco l'implementazione in `<UpvoteContentVue />`:

```js
<template>
  <slot name="description" />
  <slot name="social-links" />
</template>
```

Si noti come i nomi degli slot in `kebab-case` sono preservati.

<figure>
    <img src="images/ch4/CleanShot%202023-03-16%20at%2008.07.52.png" width="70%" alt="Renderizzazione degli elementi children dei componenti React e Vue." align="center">
    <figcaption><em>Renderizzazione degli elementi children dei componenti React e Vue.</em></figcaption>
    <br><br><br>
</figure>

## Componenti del framework nidificati

In un file Astro, possiamo anche nidificare i componenti del framework, cioè passare i componenti del framework come children. Ad esempio, il seguente è valido:

```js
<DefaultIslandLayout>
  <UpvoteContent client:load>
    <div slot="description">
     <!-- Questo è un componente <UpvoteContent /> nidificato -->
      <UpvoteContent client:load>
        <em slot="description">Questo è il componente nidificato</em>
      </UpvoteContent>
    </div>
  </UpvoteContent>
</DefaultIslandLayout>

```

Come previsto, questo renderizza il componente `UpvoteContent` nidificato:

<figure>
    <img src="images/ch4/CleanShot%202023-03-16%20at%2009.00.38.png" width="70%" alt="Renderizzazione dei componenti del framework nidificati." align="center">
    <figcaption><em>Renderizzazione dei componenti del framework nidificati.</em></figcaption>
    <br><br><br>
</figure>

Il rendering ricorsivo dello stesso componente è raramente l'obiettivo che vogliamo raggiungere. Tuttavia, la renderizzazione dei componenti del framework nidificati è potente perché possiamo comporre un'intera applicazione di componenti del framework come meglio crediamo.

<figure>
    <img src="images/ch4/nesting-framework-component.png" width="50%" alt="Nidificare più componenti figli per creare un'applicazione più grande." align="center">
    <figcaption><em>Nidificare più componenti figli per creare un'applicazione più grande.</em></figcaption>
    <br><br><br>
</figure>

## Problemi delle Astro Island

Come sviluppatori, siamo spesso responsabili di rompere le cose involontariamente. Sebbene il debug possa essere una sfida piacevole, considera i seguenti limiti con le Astro Islands.

### 1. Non utilizzare un componente Astro in un componente del framework

Considera il seguente esempio di importazione di un componente `.astro` e renderizzazione all'interno di un componente React:

```js
import { OurAstroComponent } from "../components/OurAstroComponent";

const OurReactComponent = () => {
  return (
    <div>
      <OurAstroComponent />
    </div>
  );
};
```

```js
<OurReactComponent client:load />
```

Questo è un uso non valido. Il motivo è che il componente React viene renderizzato come un'isola React. Di conseguenza, l'isola dovrebbe contenere solo codice React valido. Questo è lo stesso per altre isole di componenti del framework.

<figure>
    <img src="images/ch4/wrong-astro-island-composition.png" width="50%" alt="Non renderizzare un componente Astro come figlio di un componente del framework senza uno slot." align="center">
    <figcaption><em>Non renderizzare un componente Astro come figlio di un componente del framework senza uno slot.</em></figcaption>
    <br><br><br>
</figure>

Per superare questo, considera di utilizzare il modello di slot discusso in precedenza per passare contenuti statici da un componente Astro:

```js
---
 import { OurReactComponent } from "../components/OurReactComponent"
import { OurAstroComponent } from "../components/OurAstroComponent"
---

<OurReactComponent client:load>
 <!-- passa il componente Astro come figlio tramite uno slot nominato -->
 <OurAstroComponent slot="description" />
</OurReactComponent>
```

### 2. Non idratare un componente Astro

Considera il seguente esempio ingenuo per idratare un componente Astro utilizzando una direttiva client:

```js
---
 import { OurAstroComponent } from "../components/OurAstroComponent"
---

<OurAstroComponent client:load />
```

Questo non è valido. I componenti Astro non hanno un runtime lato client. Tuttavia, utilizza un tag `<script>` se hai bisogno di interattività.

## Perché le islands?

Tipicamente, la maggior parte dei materiali posizionerebbe questa sezione all'inizio del capitolo. Tuttavia, ci sono alcune istanze in cui è più vantaggioso mostrare casi d'uso pratici prima di approfondire le ragioni dietro di essi. Inoltre, questo approccio potrebbe favorire una comprensione intuitiva, che è ciò che ho adottato qui.

Quindi, perché concentrarsi sulle islands? Quali vantaggi offrono?

### 1. Prestazioni

Uno dei principali vantaggi è il miglioramento delle prestazioni. Possiamo migliorare significativamente la velocità del nostro sito convertendo la maggior parte del nostro sito web in HTML statico e caricando selettivamente JavaScript tramite le islands solo quando necessario. Questo perché JavaScript è uno degli asset più lenti da caricare per byte.

### 2. Idratazione responsabile

Se JavaScript è costoso da analizzare ed eseguire, la decisione di caricarlo dovrebbe essere presa con attenzione (da una prospettiva di prestazioni). Inoltre, nessuna soluzione si adatta a tutti i tipi di applicazioni e casi d'uso. Pertanto, controllare quando un'isola del componente viene idratata ti mette al comando delle prestazioni del tuo sito web.

### 3. Caricamento parallelo

Infine, è essenziale utilizzare il caricamento parallelo. Ciò significa che quando carichiamo diverse islands, non dovranno aspettare l'una per l'altra per diventare idratate. Invece, ogni isola è considerata un'unità distinta che si carica e diventa idratata indipendentemente, in isolamento.

## Conclusione

In questo capitolo, abbiamo imparato a conoscere le component islands in Astro e come funzionano. Abbiamo anche esplorato perché i componenti del framework sono talvolta preferiti rispetto a JavaScript o Typescript vanilla tramite un elemento `<script>`.

Abbiamo anche esaminato i passaggi per utilizzare un componente del framework in un'applicazione Astro, inclusa la costruzione di un sito statico, l'installazione del framework e la scrittura del componente. Infine, abbiamo sperimentato l'utilizzo di un componente React e Vue per dimostrare l'uso dei componenti del framework. Ci vediamo nel prossimo capitolo!
