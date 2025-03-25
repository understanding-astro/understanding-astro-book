# 🚀 Capire Astro

Di [Ohans Emmanuel](https://www.ohansemmanuel.com/)

<br />

## Introduzione

Non sono uno di quei tipi che saltano sul carrozzone e sbavano per ogni nuova libreria o framework scintillante che appare sulla scena solo perché è di tendenza. Sono più una persona del tipo "aspetta e vedi".

Quindi, probabilmente ti starai chiedendo perché ho scritto un libro su un framework UI relativamente nuovo, Astro.

Bene, lascia che te lo dica.

Sono in questo settore da quasi un decennio ormai, e ho visto framework andare e venire come un brutto caso di indigestione. E Astro non vivrà per sempre, nemmeno lui. Diciamoci la verità.

Ma ecco il punto: quando usi un nuovo framework UI, non si tratta solo di far funzionare le cose e mettere insieme app a caso. No, no, no. La vera magia sta nel comprendere i principi e i concetti alla base della creazione del framework. Ed è esattamente la mentalità che ho avuto quando ho scritto questo libro.

Devi chiederti: cosa rende questo framework così unico? In cosa è diverso da tutto il resto? Come puoi applicare il suo modello mentale al quadro più ampio dello sviluppo di applicazioni per il web? Inoltre, quali principi agnostici al framework puoi apprendere lungo il percorso?

La buona notizia è che ho risposte a tutte queste domande scottanti sparse per il libro come coriandoli.

Ora, parliamo di prestazioni, vero? Ovviamente, è tutta un'altra storia a seconda del tipo di applicazione con cui hai a che fare. Ma per applicazioni specifiche, ad esempio applicazioni incentrate sui contenuti, Astro è un vero punto di svolta. I suoi valori predefiniti di prestazioni sono fuori scala!

Più ricercavo Astro, più ero affascinato e motivato a scrivere questo libro.

Ecco il punto: questo libro va oltre Astro. In capitoli specifici, discuteremo di concetti che puoi applicare a qualsiasi framework con cui lavori. E questo non è solo interessante; è decisamente pratico.

Astro sta aprendo la strada a una nuova architettura sul web: l'architettura delle isole di componenti. E il mio obiettivo è aiutarti a capirla abbastanza bene da costruire applicazioni di produzione davvero robuste.

Quindi, non limitarti a grattare la superficie. Invece, immergiamoci a fondo e conosciamo bene questo framework.

Questo è il motivo per cui sto scrivendo questo libro. Ehi, sono passati sei mesi e mi piace ancora.

Allora, cosa stai aspettando? Prendi la tua bevanda preferita (tè al posto del caffè qui), immergiti e iniziamo a costruire!

Saluti 🥂

## Non essere scontento

Ok, se non te ne sei già accorto, scrivo come parlo. Uso un linguaggio semplice e analogie che anche mia nonna potrebbe (potenzialmente) capire — quando lo faccio bene.

Rispetto le tue preferenze per i libri tecnici, ma questo libro non si legge come una tipica documentazione tecnica — scusa, amici nerd.

Se questo stile di scrittura ti infastidisce, ti sembra una completa barzelletta o ti colpisce nel modo sbagliato, ti consiglio di separarci ora. Non leggere oltre. Ti scontenterai solo di più.

I libri tecnici dovrebbero essere facili da leggere e piacevoli. E perché non farsi anche una risata mentre ci siamo?

Se sei pronto per divertirti mentre impari qualcosa (beh, molto di più), allora iniziamo!

Altrimenti, ciao, amico. Nessun problema.

## Differenze rispetto alla documentazione ufficiale

Trovo che i libri tecnici che ripetono la documentazione ufficiale della tecnologia che mirano a spiegare siano una perdita di tempo.

Pertanto, questo libro differisce dalla documentazione ufficiale in diversi modi:

- **Il tono di scrittura**: questo libro adotta uno stile di scrittura non tecnico per facilitare la comprensione. Che tu lo apprezzi o meno dipende dal tuo gusto.

- **Non segue il framework Diataxis**: la documentazione tecnica di Astro è scritta seguendo il framework [Diataxis](https://diataxis.fr/). Il framework suggerisce di strutturare i contenuti attorno a quattro tipi distinti: tutorial, guida pratica, spiegazione e riferimento.

  Questo libro rompe questa struttura rigida per enfatizzare la comprensione e l'apprendimento pratico. Questo libro non è un riferimento e non mira a sostituire i riferimenti ufficiali di Astro. Nel linguaggio Diataxis, capire Astro può essere definito come un mix di guide pratiche e un'attenta combinazione di tutorial con spiegazioni elaborate intrecciate.

- **Uso avanzato**: alcuni usi avanzati di Astro sono nascosti nei riferimenti ufficiali - senza spiegazioni o esempi pratici. Questo è perfettamente accettabile per un sito di documentazione. Gli ingegneri esperti possono dedicare del tempo a esplorarli. Tuttavia, questo libro colma il divario.

  Ad esempio, considera la costruzione di integrazioni personalizzate di Astro. Non troverai una risorsa migliore (pratica) di questo libro.

- **Applicazioni del mondo reale**: a volte, per mettere insieme un puzzle, è essenziale vederlo in azione in esempi quasi reali. Questo libro spiega concetti importanti e va oltre mettendoli in pratica in esempi comparativi del mondo reale.

- **Risparmia tempo**: Questo libro ti farà risparmiare innumerevoli ore di sperimentazione con riferimenti e campioni di codice come sottoprodotto delle distinzioni sopra menzionate. Sì, puoi passare ore a scavare nei documenti o nel codice sorgente di Astro, ma io ho passato ore (mesi, in realtà) a farlo! Pertanto, posso presentare le lezioni senza che tu debba fare tanto lavoro - non farti ingannare; devi comunque fare il lavoro di leggere il libro.

> Considera di leggere (o sfogliare) la documentazione ufficiale dopo aver letto questo libro o di usarla come riferimento. Questo libro integra i documenti ufficiali, non li sostituisce.

## Come è strutturato il libro

Ogni capitolo di questo libro è uno dei seguenti:

1. Un capitolo concettuale
2. Un capitolo di progetto
3. Un capitolo di progetto e concetto

La combinazione di questi diversi tipi di capitoli ti manterrà coinvolto e renderà il tuo apprendimento efficace. Ricorda, l'obiettivo è una comprensione adeguata.

### Capitoli concettuali

<figure>
    <img src="images/concept@2x.png" width="70%" alt="Impara nuovi concetti." align="center">
    <figcaption><em>Impara nuovi concetti.</em></figcaption>
    <br><br><br>
</figure>

Nei capitoli concettuali, impareremo i concetti fondamentali di Astro. Questi capitoli includeranno esempi di codice e applicazioni di prova. Non costruiremo progetti reali in questi capitoli.

### Capitoli di progetto

<figure>
    <img src="images/build.png" width="70%" alt="Costruisci progetti reali." align="center">
    <figcaption><em>Costruisci progetti reali.</em></figcaption>
    <br><br><br>
</figure>

Nei capitoli di progetto, applicheremo i concetti precedentemente appresi per costruire un progetto quasi reale.

### Capitoli di progetto e concetto

<figure>
    <img src="images/concept%20and%20build.png" width="70%" alt="Costruire e imparare nuovi concetti." align="center">
    <figcaption><em>Costruire e imparare nuovi concetti.</em></figcaption>
    <br><br><br>
</figure>

Un capitolo di progetto e concetto si concentra sulla costruzione di un'applicazione reale mentre introduce nuovi concetti lungo il percorso.

## Panoramica dei capitoli

Di seguito è riportato un riepilogo dei capitoli del libro:

### Capitolo 1: Costruisci la tua prima applicazione con Astro

Il libro inizia con un capitolo di progetto e concetto.
In questo capitolo, impareremo le basi di Astro mentre costruiamo un sito web personale ricco di funzionalità.

### Capitolo 2: Componenti Astro in profondità

Questo è un capitolo concettuale che approfondisce i componenti di Astro. Andremo oltre le basi e padroneggeremo (probabilmente) l'entità essenziale di Astro.

Inizieremo esplorando un argomento per eliminare il sovraccarico del runtime di Javascript dove appropriato. Studieremo quindi il comportamento del markup dei componenti Astro, degli stili e degli script, e la potente sintassi dei template.

### Capitolo 3: Costruisci la tua isola di componenti

Questo capitolo di progetto si allontana da Astro e considera l'architettura delle isole di componenti in isolamento.

Considereremo una panoramica del rendering delle applicazioni, comprenderemo l'architettura delle isole dalle basi e costruiremo la nostra implementazione da zero.

Questo capitolo solidificherà la tua conoscenza fondamentale del nuovo modello di architettura focalizzato sulle prestazioni web.

### Capitolo 4: La vita segreta delle isole di componenti Astro

Questo è un capitolo concettuale in cui acquisiremo esperienza pratica lavorando con i componenti del framework in Astro. Ti introdurrò all'idratazione responsabile e perché è importante.

Costruiremo molte applicazioni di prova per esplorare come funzionano le isole di componenti in Astro e perché sono significative.

### Capitolo 5: Oh My React! (Il clone del sito di documentazione di React)

In questo capitolo di progetto e concetto, esploreremo tecniche per gestire grandi quantità di contenuti all'interno di un'applicazione Astro. Inoltre, esamineremo casi d'uso reali per fornire esempi pratici.

Questo capitolo solidificherà i concetti precedentemente appresi e ne introdurrà di nuovi mentre costruiamo un clone del sito di documentazione di React con le migliori pratiche di produzione.

### Capitolo 6: Rendering lato server (SSR) in Astro

Questo capitolo concettuale esplorerà il rendering lato server e le nuove funzionalità sbloccate in un'applicazione Astro renderizzata lato server. Esploreremo il routing dinamico, gli endpoint API, lo streaming del server e molto altro.

### Capitolo 7: Sii udibile! (Progetto full stack Astro)

Questo capitolo di progetto ti porterà oltre i siti statici nella costruzione di applicazioni full stack con Astro. In questo capitolo, sosterrò che se puoi costruire l'app come un MPA e sfruttare le isole di componenti, puoi costruirla con Astro.

### Capitolo 8: Costruisci le tue integrazioni Astro

Questo è un capitolo di progetto e concetto in cui risponderemo alla domanda, cosa succede quando vuoi una funzionalità al di fuori di ciò che Astro fornisce di default?

Sfrutteremo i hook nel processo di build di Astro per costruire funzionalità personalizzate. Queste sono chiamate integrazioni Astro.

### Capitolo 9: Conclusione

Qui, faremo un passo indietro e apprezzeremo quanto siamo arrivati lontano. Poi ribadiremo le caratteristiche che rendono Astro eccezionale. Caratteristiche che hai già visto in pratica!

Questo è probabilmente dove finisce il nostro viaggio e inizia il tuo viaggio nel mondo di Astro.

## Prerequisiti

Ho cercato disperatamente di rendere questo libro "adatto a tutti", ma è incredibilmente difficile.

Quindi, per ottenere il massimo da questo libro:

- Dovresti già conoscere un po' di HTML, CSS e JS: questo non è una guida per principianti allo sviluppo web.
- Dovresti già conoscere le basi di Typescript: non mi aspetto che tu sia un campione di Typescript, tuttavia, una comprensione superficiale ti preparerà per tutto il Typescript nel libro.

Ho scritto questo libro specificamente per ingegneri di livello medio, senior e senior+, e il libro contiene capitoli di varia difficoltà tecnica. Tuttavia, ho fatto del mio meglio per spiegare questi concetti in modo chiaro e visivo per soddisfare diversi livelli di abilità.

## Convenzioni tipografiche

Quando il testo è scritto in un carattere monospaziato, rappresenta tipicamente esempi di codice. Questi esempi possono essere frammenti autonomi o riferirsi a una sezione specifica del codice di un'applicazione.

Di seguito un esempio:

```js
---
const { author } = Astro.props;
const book = "Understanding Astro.js";
---

<h1 data-name={book}>A new book</h1>
```

A volte, per mostrare la fonte del codice, viene aggiunto un commento al percorso del file nella parte superiore del blocco di codice, come mostrato di seguito:

```js
{/** 📂 src/pages/index.astro **/}
---
const { author } = Astro.props;
const book = "Understanding Astro.js";
---

<h1 data-name={book}>A new book</h1>
```

Con frammenti di codice che si riferiscono a modifiche nel codice di un'applicazione vicina, troverai un'ellissi per indicare che non ci sono modifiche nel codice precedente, ad esempio:

```js
// ...
<h1 data-name={book}>A changed book name</h1>
```

Il codice sopra suggerisce che il blocco di codice precedente rimane lo stesso, tranne per il nuovo `<h1>` con `A changed book name`.

Infine, il libro utilizza il gestore di pacchetti `npm`. Ad esempio, il codice per installare un pacchetto sarà descritto come mostrato di seguito:

```js
npm install some-package
```

Si prega di utilizzare i comandi associati per altri gestori di pacchetti, come `yarn` o `pnpm`.

Uff! Abbiamo finito con le formalità. Ora, immergiamoci in Astro!
