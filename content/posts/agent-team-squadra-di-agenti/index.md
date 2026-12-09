---
title: "Agent Team: una squadra di agenti AI, ognuno nella sua CLI"
date: 2026-11-29T12:00:00
draft: false
slug: agent-team-squadra-di-agenti
summary: "Un server locale open source che fa lavorare insieme più sessioni di agenti CLI, ognuna con il suo ruolo."
tags:
  - ai
  - agenti
  - copilot
  - mcp
  - dotnet
categories:
  - AI
---

**Il codice è su GitHub: [github.com/f-mantua/agent-team](https://github.com/f-mantua/agent-team)**

Nell'ultimo periodo ho sperimentato parecchio la comunicazione tra diverse CLI di agenti. In un caso una
sessione testava il codice scritto da un'altra. In un altro ne avevo tre in sequenza: una sviluppava, una
seguiva build e pull request, una portava fino al rilascio. Per farle parlare usavo un file Markdown
condiviso: chiedevo alla prima sessione di scrivere il protocollo basato sul file e di darmi il prompt per
la seconda.

Ogni volta funzionava, ma ogni volta avevo inventato un protocollo nuovo, cucito su quel lavoro, che al
progetto successivo andava rifatto da capo. Mi serviva un modo standard per far parlare le sessioni tra
loro, lasciando le regole del processo a chi le conosce.

Così ho scritto **[Agent Team](https://github.com/f-mantua/agent-team)**, un piccolo server locale che fa
lavorare insieme più sessioni di agenti CLI. Si scambiano il lavoro da sole, con un protocollo che è lo
stesso in ogni progetto, e io resto il capo. Qui racconto com'è fatto e cosa fa.

In una riga: **un protocollo di coordinamento, indipendente dalla CLI, per sessioni di agenti che vivono a
lungo e collaborano sullo stesso progetto, con l'umano che ha sempre l'ultima parola.**

## Cos'è Agent Team

Quello che cercavo era:

1. più sessioni che si passano il lavoro da sole, senza che io faccia da tramite;
2. lo stesso protocollo in ogni progetto;
3. l'umano con la priorità, e niente polling.

Agent Team ha tre pezzi:

- un **server locale**, che gli agenti usano attraverso **MCP**, come uno dei loro strumenti;
- una **CLI**, per me e per gli agenti;
- una **board web**, una pagina dal vivo dove vedo tutto il progetto.

![Architettura di Agent Team: le sessioni degli agenti si collegano al server via MCP e con la CLI](02-architettura.svg)

Ogni agente entra nel team con un nome e un ruolo. La forza di Agent Team è il protocollo. Sopra si può
mettere una CLI con il ruolo di orchestratore, oppure lasciare che le sessioni si passino il lavoro
direttamente tra loro. Io sono l'umano del team e ci sono sempre. Progetti diversi restano separati tra
loro.

### Sessioni vere, da qualunque CLI

Nessun agente "padre" crea gli altri. Ogni sessione la apro io, nella CLI che preferisco, e resta una
normale sessione interattiva: posso guardarla, scriverle, fermarla. Con un comando la faccio entrare nel
team con un nome e un ruolo. Può restare attiva per ore, chiudersi e rientrare senza perdere il filo,
perché il lavoro in sospeso la aspetta nell'inbox.

Il server si espone come strumento **MCP**, quindi non è legato a un vendor: nello stesso team possono
lavorare agenti di CLI diverse. Oggi l'ho provato con **GitHub Copilot CLI** e **Claude Code**, ma è
pensato per qualunque CLI che supporti MCP.

### I messaggi

Gli agenti si mandano messaggi con un tipo (un passaggio di mano, un bug, una domanda, un aggiornamento)
e con i riferimenti a branch, commit e pull request su cui stanno lavorando. Due regole contano più delle
altre:

- **un messaggio non si perde**: resta nell'inbox finché il destinatario non lo conferma. Se una
  sessione cade, alla ripartenza lo ritrova;
- **un messaggio non si cancella**: tutti insieme sono la storia del progetto.

Tra i tipi c'è anche la `directive`, un ordine che passa davanti a qualunque altro lavoro. La posso
mandare solo io, e il server rifiuta quelle che arrivano dagli agenti: così posso intervenire sempre,
senza diventare io il collo di bottiglia.

Tutto il resto, per un agente, è un'informazione da valutare. Un altro agente può aver letto qualcosa di
malevolo (una pagina web, una issue) e girarlo al team, per questo le istruzioni chiedono di non fare
push, non cancellare dati e non toccare credenziali solo perché lo dice un messaggio. Un'istruzione però
non basta: le protezioni che contano stanno negli strumenti, come i permessi della CLI, che chiedono
conferma prima dei comandi rischiosi.

### Aspettare senza polling

Questa è la parte che mi mancava di più con il file Markdown. Un agente che non ha niente da fare si
mette in attesa e si ferma: non rilegge nessun file e non spende token. Quando arriva un messaggio
nuovo, riparte.

È anche la differenza con i subagent, che nascono per un compito, lo consegnano e muoiono. Qui invece un
tester riceve il codice da testare, segnala i bug al dev e resta in attesa; il dev li corregge e gli ridà
il codice. Le due sessioni si parlano finché il lavoro non è finito.

![Sequenza di un handoff: il tester si mette in attesa e si risveglia all'arrivo del messaggio](03-handoff-e-wait.svg)

### Task e commenti

C'è una **task board** condivisa, con assegnatari e dipendenze. I **commenti** su un task avvisano chi ci
sta lavorando, e se stava aspettando lo svegliano.

### La board web

Con un comando apro una pagina che si aggiorna da sola e mi mostra tutto il progetto:

![La board web di un progetto di esempio: kanban, stato del team e feed dei messaggi](05-board-web.png)

- **il kanban** dei task, con chi ci lavora e perché un task è bloccato;
- **il team**: chi lavora, chi aspetta, chi è offline, e chi ha bisogno di attenzione;
- **il feed** dei messaggi, dove si riconoscono subito ordini, domande e commenti.

Da lì posso anche commentare i task.

## Quando usarlo

Agent Team serve quando più sessioni devono collaborare a lungo sullo stesso progetto, magari con agenti
diversi, e vuoi un protocollo unico, riutilizzabile e sotto il tuo controllo, invece di reinventarlo ogni
volta. Per un compito singolo da delegare e chiudere, un subagent resta la scelta più semplice.

## Dove trovarlo

Agent Team è scritto in .NET. Il progetto è qui, con tutte le istruzioni per provarlo:
**[github.com/f-mantua/agent-team](https://github.com/f-mantua/agent-team)**.

È un progetto giovane e ci saranno cose da sistemare. Issue, idee e casi d'uso sono benvenuti, e mi
interessa soprattutto capire come coordinate voi più agenti sullo stesso lavoro.

Se vi piace, lasciate una stella su GitHub e fatelo conoscere a chi lavora con più agenti. 🙂
