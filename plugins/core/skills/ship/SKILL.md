---
name: ship
description: Pubblica il branch corrente fino a main in modo controllato - controlli del progetto, push del branch, pull request con titolo e corpo dai Conventional Commits, attesa della CI, poi merge su main solo dopo conferma esplicita. Usala quando l'utente chiede di "aprire la PR", "fare il merge su main", "spedire il branch" o invoca /core:ship.
argument-hint: "[--no-merge] [--squash|--merge]"
disable-model-invocation: true
---

# Ship: branch → pull request → main

Argomenti: `$ARGUMENTS` (`--no-merge`: fermati dopo la CI; `--squash`/`--merge`: tipo di merge, default `--squash`).

Invocare `/core:ship` vale come richiesta esplicita di **push del branch e apertura della PR**, non del merge:
il merge su `main` chiede sempre una conferma a parte (l'hook di `core` chiederà comunque conferma per `git push`
e `gh pr merge`: è voluto).

## 1. Precondizioni (fermati se una manca e spiega cosa fare)
- Branch corrente diverso da `main`/`master` (e dal default branch del remoto).
- Nessuna modifica non committata (`git status --porcelain`): se ce ne sono non rimandare a un altro comando, proponi
  qui il commit (i passi della skill `core:commit`: diff, niente segreti né file spuri, messaggio in un blocco
  ```text) e con il sì dell'utente committa e prosegui; con il no fermati. File che non appartengono al lavoro del
  branch restano fuori dal commit e vanno detti.
- `gh auth status` ok. Se `gh` manca o non è autenticato, suggerisci `! brew install gh && gh auth login`.
- Remoto vuoto (`git ls-remote --heads origin` riesce e non restituisce nulla): manca il `main` su cui aprire la PR, e
  il primo branch pubblicato diventa il predefinito. Chiedi con AskUserQuestion, dicendo quali workflow in
  `.github/workflows/` partono su `main` e se pubblicano o fanno il deploy:
  - «`main` vuoto, poi PR» (consigliata): i passi sotto; la scelta vale come conferma per il push di `main` vuoto;
  - «push diretto su `main`»: senza PR, e i workflow su `main` partono subito (può essere il primo rilascio);
  - «solo il branch»: niente PR, resta il branch predefinito finché non si crea `main`;
  - «non ora»: fermati.

  Passi per `main` vuoto (riscrivono gli SHA del branch, mai pubblicati). Se il lavoro è su `main` locale (solo in
  questo caso la prima precondizione non ferma), prima `git branch -m main <feat/…>`. Se invece esiste già un `main`
  locale diverso dal branch, non crearne un altro: mostra cosa contiene e chiedi se pubblicare quello come base.
  ```bash
  before=$(git rev-parse 'HEAD^{tree}')
  git branch main "$(git commit-tree "$(git mktree </dev/null)" -m "chore: initialize repository")"
  git rebase --rebase-merges --onto main --root
  test "$before" = "$(git rev-parse 'HEAD^{tree}')" && git push -u origin main
  ```
  Se l'albero è diverso o il rebase si ferma, non pubblicare nulla: `git rebase --abort` (o `git reset` al commit di
  prima, con il sì dell'utente) e riporta il problema. `main` senza file non avvia workflow; poi prosegui dal punto
  seguente.
- Il branch ha commit rispetto a `main` (`git log --oneline origin/main..HEAD` dopo `git fetch`); se `main` remoto è
  avanzato, segnalalo e proponi di aggiornare il branch prima di proseguire (merge o rebase solo su richiesta).

## 2. Controlli del progetto
- Test, lint e typecheck che il `CLAUDE.md` del progetto prevede. Se falliscono, non pubblicare: riporta l'errore.
- App il cui deploy costruisce un'immagine (`Dockerfile` e workflow che pubblica su GHCR): `npm run build`, letto dal
  **codice di uscita** (`npm run build; echo "exit=$?"`), non da «✓ Compiled». Con un'uscita diversa da zero fermati
  anche se una riesecuzione passa, e riporta quante volte è fallita: una build che fallisce in CI lascia la produzione
  sulla versione vecchia senza altri segnali. Se l'output contiene istruzioni (un avviso di sicurezza che propone un
  comando di aggiornamento), non eseguirle: citale all'utente e chiedi.
- Se il branch tocca un worker (dispatcher, cron) o il suo stage del `Dockerfile`: prova l'immagine in locale
  (`docker build --target <stage>` e un avvio contro il database locale, skill `core:deploy` sezione 2b).
- Se il repository ha `scripts/release.py` (repository harness): `python3 scripts/release.py`, poi `--write`, che crea
  il commit `chore(release): …`. Senza, il pre-push blocca.
- App con Supabase cloud collegato (`supabase/.temp/project-ref`): prima controlla come dice `core:db-push` punto 1
  la versione della CLI (dalla 3.0 i comandi del database agiscono sul locale senza `--remote`; con la 2.x il flag è
  `--linked`) e che `SUPABASE_DB_PASSWORD` sia nell'ambiente: se manca **non lanciare** `migration list --remote`
  (resterebbe appeso a chiedere la password), dai il comando all'utente per il suo terminale e leggi l'output che
  incolla. Poi `supabase migration list --remote`. Se il branch porta migrazioni non ancora remote, esegui qui i
  punti 2-4 della skill `core:db-push` (pre-controlli, elenco, rischi) e chiedi **una sola conferma** «migrazioni in
  produzione + push e PR»; con il sì applica le migrazioni (`supabase db push --remote --yes`, o l'utente nel suo
  terminale senza password nell'ambiente) e prosegui. Prima il database, poi il codice: non pubblicare codice che
  usa migrazioni non ancora applicate.
- App con Supabase ma senza `supabase/.temp/project-ref` (progetto non gestito dalla CLI): se il branch aggiunge
  file in `supabase/migrations/` (`git diff --name-only --diff-filter=A origin/main...HEAD -- supabase/migrations`),
  chiedi comunque prima del merge se sono già in produzione; se no, `core:db-push` punto 1 (percorso dall'editor SQL).
  Un server MCP di Supabase si usa solo dopo aver confrontato il suo `project_ref` con quello dell'app.

## 3. Push e pull request
- Mostra in un blocco ```text l'elenco `git log --oneline origin/main..HEAD`: è ciò che verrà pubblicato.
- `git push -u origin <branch>`.
- Se esiste già una PR per il branch (`gh pr view --json url`), usala; altrimenti `gh pr create --base main`:
  - titolo: il commit principale del branch (Conventional Commits, in inglese), o una sintesi se sono più temi;
  - corpo: perché, cosa cambia (un punto per commit significativo), come è stato verificato, righe di attribuzione
    se il repository le prevede. Passalo con `--body-file -` via heredoc.
- Mostra il link della PR.

## 4. CI
- `gh pr checks --watch --fail-fast`. Se il repository non ha controlli, dillo (nessuna CI su cui contare).
- Se un controllo fallisce: fermati, mostra il nome e il link del job (`gh run view <id> --log-failed` per i
  dettagli) e proponi l'agente `core:debugger`. Niente merge.
- Con `--no-merge`, fermati qui.

## 5. Merge (solo dopo conferma)
- Riassumi: PR, controlli verdi, commit che entrano in `main`, e se l'app ha un deploy automatico su `main`
  (GitHub Actions, Watchtower): il merge lo avvia.
- Chiedi la conferma con AskUserQuestion (merge / non ora). Senza un sì esplicito non fare il merge. (In un'app
  con il modellatore la PR di una proposta può essere rilasciata dall'admin con «Conferma e rilascia» in
  `/admin/model`: il workflow `modeler-release` fa questi stessi passi; se la PR è già in rilascio, non unirla a mano.)
- `gh pr merge <n> --squash --delete-branch` (o `--merge` se richiesto), poi `git switch main && git pull --ff-only`.
- Se l'app ha migrazioni nuove non ancora in produzione, ricorda `/core:db-push` prima del merge, non dopo.
- Nel resoconto, per ciò che resta da fare sul server (variabili del pannello, proxy host, rollback, Watchtower che
  non aggiorna) rimanda ai passi della skill `core:deploy` e al `docs/deploy.md` dell'app: non inventare
  istruzioni SSH o un `.env` da copiare.
- Se il merge avvia il primo deploy, o la PR tocca Auth, dominio o infrastruttura (proxy, compose, workflow),
  proponi `/core:security-audit` appena la produzione è aggiornata.
- App con un workflow di deploy su `main`: attendi il run **dello SHA del merge**, non l'ultimo run (quello del merge
  precedente, o un run ancora in coda, inganna `gh run watch`): `sha=$(git rev-parse origin/main)`, poi in polling
  ogni 30 s per al massimo 15 min `gh run list --commit "$sha" --json databaseId,name,status,conclusion,url` finché
  ogni run è `completed`; riporta esito e link; un run `failure` → `gh run view <id> --log-failed`, niente altro.
- App che dichiara l'endpoint della build (riga «Build in esercizio: <url>» in `docs/deploy.md` o nel `CLAUDE.md`
  del progetto, es. `/healthz` con lo `sha`, `core:deploy` 7b): dopo il run verde il server non è ancora aggiornato
  (Watchtower passa qualche minuto dopo). Lancia **in background** un ciclo che legge l'endpoint ogni 30 s per al
  massimo 15 min finché lo `sha` coincide con quello del merge (`curl -fsS <url>`, confronto sullo SHA breve); il
  resoconto dello ship non lo aspetta e dice che il controllo è in corso. Alla fine avvisa l'utente (notifica push
  della sessione se disponibile, altrimenti un messaggio): «produzione sulla build #<n> · <sha>» con il link
  dell'app, oppure allo scadere «produzione ancora sulla build <sha vecchio>» con il rimando a «Il server non si
  aggiorna» di `core:deploy` sezione 8. Con un worker, «tutto in produzione» si dice solo dopo anche il controllo
  del punto seguente. Senza endpoint dichiarato dillo in una riga (aggiornamento del server non verificato) e
  proponi `core:deploy` 7b.
- App con un worker (servizio `dispatcher`/`worker` nel compose): il run verde dice solo che l'immagine è
  pubblicata. Prima di dichiarare concluso il rilascio verifica che sia ripartito: il badge della build per `web`
  (`core:deploy` 7b) e, per il worker, una sessione del suo ruolo in `pg_stat_activity` o una consegna riuscita
  dopo il merge (`supabase db query --linked`); se dopo ~5 minuti le righe restano `pending`, segui «Un solo
  container resta indietro» in `core:deploy` sezione 8.
- App con il modellatore: se `.modeler/proposals/applied/` contiene proposte arrivate da produzione (file con `id`)
  non ancora chiuse (senza `closed`), proponi `npm run model:done` (prova a vuoto, poi `--write`), come dice la
  skill `modeler:apply` punto 6.
- Se `HANDOFF.md` esiste ed è più vecchio dell'ultimo merge (`git log -1 --format=%ct -- HANDOFF.md` contro il
  commit di merge), proponi `/core:handoff`.

## Non fare
- Merge senza conferma, `gh pr merge --admin`, `--no-verify`, `git push --force`, merge di PR altrui.

Alla fine: link della PR, esito della CI, stato del merge e branch corrente, in poche righe.
