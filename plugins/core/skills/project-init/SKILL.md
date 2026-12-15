---
name: project-init
description: Crea o aggiorna il CLAUDE.md di un repository a partire dalle convenzioni personali e dallo stack rilevato. Usala quando l'utente chiede di "inizializzare" un progetto per Claude, quando manca CLAUDE.md, o quando il CLAUDE.md esistente è scarno o datato.
argument-hint: "[note aggiuntive sul progetto]"
---

# Inizializza CLAUDE.md del progetto

Obiettivo: un CLAUDE.md **breve** (idealmente sotto le 80 righe) che dica a una sessione futura ciò che non può dedurre leggendo il codice. Le convenzioni generali arrivano già dal plugin core a ogni sessione: **non ricopiarle**, scrivi solo ciò che è specifico di questo repository.

## 1. Raccogli i fatti (senza chiedere ciò che puoi verificare)

- Struttura: `git ls-files | head -200`, cartelle principali, README.
- Comandi reali: script in `package.json`, `Makefile`, `pyproject.toml`, `pom.xml`, workflow in `.github/workflows/`. Annota solo comandi che esistono davvero; se puoi, eseguine uno veloce (lint o type-check) per confermarlo.
- Stack e versioni: Next.js, Supabase (`supabase/config.toml`, cartella `supabase/migrations`), Docker/Compose, Java/Maven, EMF/Epsilon.
- Variabili d'ambiente: nomi da `.env.example` (mai leggere `.env`).
- App con Supabase cloud: se manca `.mcp.json` con il server del progetto, proponi `claude mcp add --scope project
  --transport http supabase "https://mcp.supabase.com/mcp?project_ref=<ref>"` (da eseguire nella radice; `.mcp.json`
  si committa e va in `.prettierignore`) e scrivi in «Regole specifiche del progetto»: "Il server MCP `supabase` è il
  database di produzione: si legge soltanto; lo schema cambia solo con le migrazioni e `/core:db-push`".
- Deploy: Dockerfile, compose, GHCR, Watchtower, script di deploy.
- Repository senza commit (`git rev-parse --verify HEAD` fallisce): proponi un commit iniziale su `main`
  (`git commit --allow-empty -m "chore: initialize repository"`) prima del primo branch di lavoro, da pubblicare per
  primo: senza un `main` sul remoto `/core:ship` non ha una base per la PR.
- App web: se nome del prodotto, sottotitolo, logo o favicon sono fissi nel codice (intestazione, pagina di login,
  `metadata.title`, file in `public/`) e manca una pagina di branding in amministrazione, segnalalo all'utente e
  scrivilo tra le regole del progetto come lavoro da fare (convenzione «Branding»).
- Se c'è un `domain.ecore.yaml`, segnala che le modifiche di schema partono dal metamodello (`/modeler:metamodel`) e vanno con la migrazione, che il comportamento (`behavior.yaml`, se c'è) si modifica con `/modeler:behavior`, e riporta gli script `model:*` se l'app ha il modellatore (`tools/modeler/`).
- Se esiste già un CLAUDE.md, leggilo: va **aggiornato** conservando ciò che l'utente ha scritto, non riscritto da zero.

Argomenti dell'utente: $ARGUMENTS

## 2. Scrivi CLAUDE.md alla radice del repository

Struttura suggerita, omettendo le sezioni vuote:

```markdown
# <Nome progetto>

<Una o due frasi: cosa fa e per chi.>

## Comandi
- Avvio locale: `…`
- Test: `…`
- Lint / type-check: `…`
- Migrazioni DB: `…`

## Architettura
<5–10 righe: cartelle chiave e responsabilità, flusso principale dei dati.>

## Modello e personalizzazioni
- Fonte di verità: <domain.ecore.yaml | altro modello del progetto | "Nessun modello: sviluppo diretto sul codice">
- Ogni modifica parte dal modello; il codice si rigenera o si allinea (<comando: npm run model:sync / model:drift, …>).
- Personalizzazioni: solo se il modello non le esprime, registrate in `docs/customizations.md` e marcate `CUSTOM(<id>)` nel codice.
- Descrizione del dominio: `docs/DOMAIN.md`, generata da `npm run model:sync`; appunti e regole scritti a mano lì vanno tradotti nel metamodello (/modeler:metamodel).

## Regole specifiche del progetto
- <vincoli non deducibili dal codice: file generati, migrazioni, servizi esterni, dati sensibili>

## Ambiente
- Variabili richieste (vedi .env.example): `…`
- Deploy: <come e dove>
```

La sezione "Modello e personalizzazioni" è obbligatoria: individua il modello del progetto (`domain.ecore.yaml`,
metamodelli `.ecore`/Emfatic nei progetti MDE). Se il progetto non ha un modello, chiedi **una volta** con
AskUserQuestion se adottarlo (`/modeler:install` per le app Next.js + Supabase: ricava il metamodello dal database e
installa il modellatore; opzione "No, sviluppo diretto sul codice"). Con il no, la sezione contiene solo
"Nessun modello: sviluppo diretto sul codice" (niente righe sul modello o sui comandi `model:*`): le sessioni
successive non lo ripropongono. In un'app con modello e più ruoli per utente (`roles` in `behavior.yaml`, o una
tabella `user_roles`) senza `view_as` nel modello, chiedi **una volta** se vuole «Vedi come» (`view_as: {users_by:
[admin]}`, skill `modeler:behavior`); con il no, scrivi in CLAUDE.md "Senza «Vedi come»" così non si ripropone. Personalizzazioni e `CUSTOM(<id>)` servono solo nei progetti con modello. Se esiste codice
scritto a mano che il modello non esprime e manca `docs/customizations.md`, crealo elencando le personalizzazioni
trovate (identificativo, motivo, elementi del modello coinvolti, file, verifica) e chiedi conferma all'utente.

Regole di scrittura: frasi imperative e concrete, comandi copiabili, nessuna ovvietà ("scrivi codice pulito"), nessun segreto.

## 3. Chiudi

Mostra all'utente il file (o il diff se esisteva già) e chiedi se aggiungere qualcosa che solo lui sa: decisioni architetturali, cose da non toccare, persone di riferimento. Non committare: se l'utente vuole, usa `/core:commit`.
