---
title: "Agent Team: una squadra di agenti AI, ognuno nella sua CLI"
date: 2026-11-29T12:00:00
lastmod: 2026-12-29T12:00:00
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

> **Aggiornamento, dicembre 2026.** Questo articolo racconta la prima versione di Agent Team. Nel
> frattempo è cresciuto, e con lui il mio modo di lavorare: lo racconto in fondo, in
> [Come lavoro oggi con l'AI](#come-lavoro-oggi). I comandi qui sotto sono aggiornati alla versione 0.3.0.

**Il codice è su GitHub: [github.com/f-mantua/agent-team](https://github.com/f-mantua/agent-team)**

Nell'ultimo periodo ho sperimentato la comunicazione tra diverse CLI di agenti. In un caso una
sessione testava il codice scritto da un'altra. In un altro ne avevo tre in sequenza: una sviluppava, una
seguiva build e pull request, una portava fino al rilascio. Per farle parlare usavo un file Markdown
condiviso: chiedevo alla prima sessione di scrivere il protocollo basato sul file e di darmi il prompt per
la seconda.

Ogni volta scrivevo un nuovo protocollo, cucito su quel lavoro, che al
progetto successivo andava rifatto da capo. Mi serviva un modo standard per far parlare le sessioni tra
loro.

Così ho scritto **[Agent Team](https://github.com/f-mantua/agent-team)**, un piccolo server locale che fa
lavorare insieme più sessioni di agenti CLI. Si scambiano il lavoro da sole, con un protocollo che è lo
stesso in ogni progetto, mentre l'umano resta il capo. Qui racconto com'è fatto e cosa fa.

## Cos'è Agent Team

Quello che cercavo era:

1. più sessioni che si passano il lavoro da sole, senza che l'umano faccia da tramite;
2. lo stesso protocollo in ogni progetto;
3. l'umano con la priorità, e niente polling.

Agent Team ha tre pezzi:

- un **server locale**, che gli agenti usano attraverso **MCP**, come uno dei loro strumenti. Salva
  tutto in un database SQLite che può contenere più progetti, ognuno con il suo team, i suoi messaggi e
  i suoi task;
- una **CLI**, per l'umano e per gli agenti;
- una **board web**, una pagina dal vivo dove l'umano vede tutto il progetto.

![Architettura di Agent Team: le sessioni degli agenti si collegano al server via MCP e con la CLI](02-architettura.svg)

Ogni agente entra nel team con un nome e un ruolo. Sopra si può mettere una CLI con il ruolo di
orchestratore, oppure lasciare che le sessioni si passino il lavoro direttamente tra loro. L'umano può
intervenire in qualsiasi momento: scrivendo direttamente nella CLI di un agente, con la CLI di Agent
Team o dalla board web.

### Sessioni indipendenti, da qualunque CLI

Nessun agente "padre" crea gli altri. Ogni sessione la apre l'utente, nella CLI che preferisce, e resta
una normale sessione interattiva, che l'utente può seguire, a cui può scrivere e che può fermare. Con
un comando entra nel team con un nome e un ruolo. Può restare attiva per ore, chiudersi e rientrare senza
perdere il filo, perché il lavoro in sospeso la aspetta nell'inbox.

Il server si espone come strumento **MCP**, quindi non è legato a un vendor: nello stesso team possono
lavorare agenti di CLI diverse, purché supportino MCP.

### I messaggi

Gli agenti si mandano messaggi con un tipo (un passaggio di mano, un bug, una domanda, un aggiornamento)
e con i riferimenti a branch, commit e pull request su cui stanno lavorando. Due regole contano più delle
altre:

- **un messaggio non si perde**: resta nell'inbox finché il destinatario non lo conferma. Se una
  sessione cade, alla ripartenza lo ritrova;
- **un messaggio non si cancella**: tutti insieme sono la storia del progetto.

Tra i tipi c'è anche la `directive`, un ordine che passa davanti a qualunque altro lavoro. Può
mandarla solo l'umano, e il server rifiuta quelle che arrivano dagli agenti: così l'umano può intervenire
sempre, senza diventare il collo di bottiglia.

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

Con un comando si apre una pagina che si aggiorna da sola e mostra tutto il progetto:

![La board web di un progetto di esempio: kanban, stato del team e feed dei messaggi](05-board-web.png)

- **il kanban** dei task, con chi ci lavora e perché un task è bloccato;
- **il team**: chi lavora, chi aspetta, chi è offline, e chi ha bisogno di attenzione;
- **il feed** dei messaggi, dove si riconoscono subito ordini, domande e commenti.

Con un link di scrittura l'umano può anche creare, assegnare e commentare i task.

## Quando usarlo

Agent Team serve quando più sessioni devono collaborare a lungo sullo stesso progetto, magari con agenti
diversi, e vuoi un protocollo unico, riutilizzabile e sotto il tuo controllo, invece di reinventarlo ogni
volta. Per un compito singolo da delegare e chiudere, un subagent resta la scelta più semplice.

## Provarlo in pochi minuti

Servono due cose: il **server**, uno per computer, e il comando **`team`**. Nessuno dei due richiede
.NET installato.

### 1. Installare il comando `team`

Su Linux, macOS e WSL:

```bash
curl -fsSL https://raw.githubusercontent.com/f-mantua/agent-team/main/install.sh | sh
```

Su Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/f-mantua/agent-team/main/install.ps1 | iex
```

### 2. Avviare il server

Con Docker resta in background e riparte da solo:

```bash
curl -fsSLO https://raw.githubusercontent.com/f-mantua/agent-team/main/compose.yaml
docker compose up -d
export AGENT_TEAM_SERVER=https://127.0.0.1:5199        # in ogni terminale che si usa
team admin import-compose --server "$AGENT_TEAM_SERVER"  # collega il comando team al server
team health
```

In alternativa si può lanciare `team serve` in un terminale dedicato: in quel caso `export` e
`import-compose` non servono. In ogni caso il server non va
mai avviato dentro la sessione di un agente: deve sopravvivere a tutte le sessioni.

### 3. Preparare il progetto

Nella cartella del progetto:

```bash
team init --name shop    # crea .team/config.json, .mcp.json e TEAM.md
team watch               # in un altro terminale: mostra tutto il traffico
```

`TEAM.md` contiene le istruzioni per gli agenti, `.mcp.json` collega le CLI al server. Al primo
avvio la CLI chiede di approvare il server MCP `agent-team`: Claude Code lo propone all'apertura,
Copilot CLI chiede di considerare attendibile la cartella.

### 4. Far entrare gli agenti

Ogni agente si iscrive una volta sola, con un invito monouso:

```bash
team invite dev-1 --role dev | team join dev-1 --role dev --cli claude --invite-stdin
team invite tester --role tester | team join tester --role tester --cli copilot --invite-stdin
```

Poi si apre ogni agente nella cartella del progetto, ognuno nel suo terminale, e gli si dice:

> Leggi TEAM.md. Sei dev-1, ruolo dev.

> Leggi TEAM.md. Sei tester, ruolo tester.

Da qui gli agenti lavorano da soli, con gli strumenti MCP o con la CLI. I comandi della CLI sono utili
anche per capire cosa succede dietro le quinte.

In alternativa `team up` iscrive e avvia da solo gli agenti descritti in `.team/agents.json`, e li
risveglia quando arriva un messaggio. Il README spiega come configurarlo.

### Un esempio: dev e tester

Il dev finisce il login e lo passa al tester, con branch e commit:

```bash
team --as dev-1 send tester "Login pronto" --type handoff --ref branch:feat/login --ref commit:a1b2c3d
```

Il tester, intanto, aspettava in background senza consumare token. Il messaggio lo sveglia, lui lo
legge e lo conferma:

```bash
team --as tester wait --timeout 600
team --as tester inbox --ack
```

Se trova un bug, lo rimanda al dev con `--type bug` e torna in attesa. Il giro continua finché il
lavoro non è finito.

### E l'umano

```bash
team send dev-1 "Prima il logout" --type directive   # un ordine che passa davanti a tutto
team send @all "Rilascio alle 18" --type directive   # a tutto il team
team task add "Login" --assign dev-1                 # un task sulla board
team task comment T-1 "Copri anche l'ISBN vuoto"     # avvisa chi ci lavora
team board --web                                     # apre la board nel browser, in sola lettura
team board --web --write                             # anche per creare, assegnare e commentare i task
```

L'elenco completo dei comandi, gli strumenti MCP e la specifica del protocollo sono nel README del
repository.

## Come lavoro oggi con l'AI {#come-lavoro-oggi}

Dopo la prima versione mi sono divertito un po' ad arricchire lo strumento. Il punto di partenza è sempre
un'idea, anche solo abbozzata. Non scrivo subito codice e non lo chiedo: la elaboro direttamente con
l'AI, che mi fa domande, propone alternative e trova i casi a cui non avevo pensato.

Quando l'idea regge, il giro è questo:

1. **l'architect** la trasforma in una specifica, che leggo e approvo prima che si scriva codice;
2. **i dev** la realizzano, partendo dai test;
3. **il tester** prova a romperla e rimanda indietro i bug;
4. **il reviewer** rilegge tutto;
5. **io** decido se entra nel progetto.

Architect, dev, tester e reviewer sono tutti agenti, e si passano il lavoro con Agent Team. In pratica
lo strumento è cresciuto usando se stesso, e molte novità rispondono a un problema di questo modo di
lavorare. Gli agenti si fermavano ad aspettare un mio permesso mentre non ero al computer: ora posso
rispondere dal telefono. Aprire un terminale per ognuno era scomodo: ora il team parte con un comando.
Non era chiaro quanto consumassero: ora ci sono stime e limiti.

Il mio lavoro si è spostato: meno tempo a scrivere codice, più tempo a spiegare bene cosa voglio, a fare
domande e a decidere. L'AI è veloce a costruire, ma cosa costruire, e quando fermarsi, resta una scelta mia.

## Dove trovarlo

Agent Team è scritto in .NET. Il progetto è qui, con tutte le istruzioni per provarlo:
**[github.com/f-mantua/agent-team](https://github.com/f-mantua/agent-team)**.

È un progetto giovane e ci saranno cose da sistemare. Issue, idee e casi d'uso sono benvenuti.

Se vi piace, lasciate una stella su GitHub e fatelo conoscere a chi lavora con più agenti. 🙂
