# Handoff — Harness: revisione delle note del 2026-12-15, da pubblicare
_Aggiornato: 2026-12-15 · branch `feat/core-harness-review-2026-12-15` (`2c2d4d8`), 7 commit avanti a `origin/main` (`0cb4c09`, PR #48)_

## Obiettivo
Marketplace personale di plugin per Claude Code: su `origin/main` `core` 0.29.0 e `modeler` 0.40.1. Le tre note aperte
(5zCRM, embeddedAirQ) sono applicate sul branch; manca la pubblicazione, che porta `core` alla 0.30.0.
`NOTES.md` ha 0 note aperte e 2 rinviate.

## Stato
- Fatto (`2abf965`): riga in `plugins/core/context/conventions.md` «Lavoro sul codice»: prima di una prova che spedisce
  davvero qualcosa, leggere i destinatari effettivi e mostrarli nella conferma.
- Fatto (`53dc8c3`): caso «Remoto vuoto» in `plugins/core/skills/ship/SKILL.md` §1 (scelta dell'utente; `main` vuoto,
  rebase `--root`, confronto dell'albero) e riga sul commit iniziale in `plugins/core/skills/project-init/SKILL.md` §1.
- Fatto (`68eadbb`): punto 11 «Esiti ignorati» in `plugins/core/agents/code-reviewer.md` e riga breve in
  `conventions.md`.
- Fatto (`2c2d4d8`): decisioni registrate in `NOTES.md`.
- Già su `origin/main` (PR #48, 2026-11-24, `core` 0.29.0): `core:ship` §5 avvisa quando la produzione gira la build del
  merge, se l'app dichiara «Build in esercizio: <url>».
- Verificato (2026-12-15, prima di ognuno dei tre commit `feat`): `python3 -m unittest discover -s tests` → 26 OK;
  `-s plugins/modeler/tests` → 130 OK, 10 saltati (quelli con `MODELER_PG`); `claude plugin validate .` → passed.
  Comandi del remoto vuoto provati su un remoto locale temporaneo, con un commit di merge: albero identico. Non
  eseguiti: `node --test plugins/modeler/tests/*.test.mjs` (modeler non toccato). Nessuna CI nel repository.
- Non pubblicato: tutto il branch, compresi i 3 `docs(notes)` (`58e0f60`, `9515143`, `12cba55`) che sono anche sul `main`
  locale. Nessuna PR; commit `chore(release)` non ancora creato.
- Non committato: questo `HANDOFF.md`.
- Su questo computer sono installati `core` 0.29.0 e `modeler` 0.40.1. File di riserva delle note vuoto.
- Modellatore nei cloni locali (2026-12-15): order-management e invitations-af 0.40.1; ACS-GSSI 0.40.0;
  LudoActivityManager 0.39.0; modeler-sandbox 0.36.2.

## Decisioni
- **Destinatari: solo la convenzione**, niente passo in `core:ship`/`core:deploy` (sarebbe un doppione) né hook (un invio
  non si riconosce in modo affidabile da un comando).
- **Remoto vuoto: niente riga in `conventions.md`** — il caso capita una volta per repository, non vale un costo in ogni
  sessione.
- **Esiti ignorati: revisore e convenzione** — il revisore trova il difetto, la riga breve guida chi scrive il codice.
- Dalle revisioni precedenti, ancora valide: `/core:ship`, `/core:commit` e `/core:release` le lancia solo l'utente;
  skill `/core:next-steps` non fatta (si riprende solo se lo «Stato del rilascio» non basta); un blocco scritto a mano
  non si riscrive mai intero (`apply --write` si ferma, resta `--rewrite`); regola del server MCP solo per Supabase;
  `harness-note` committa ma non pubblica; branding = nome, sottotitolo, logo, favicon.
- **Rinviate** (condizioni ricontrollate il 2026-12-15 nei cloni locali, non avverate): trigger del massimo delle
  collezioni, al primo progetto con `upper` finito (nota 2026-10-19); pagina e tabella di branding nel kit di
  `modeler:install`, alla prima app nuova (nota 2026-11-20).

## Problemi aperti
- Dopo lo squash della PR il `main` locale avrà ancora i 3 `docs(notes)`: `git pull --ff-only` (ultimo passo di
  `core:ship` §5) fallirà. Verificare che `NOTES.md` su `origin/main` li contenga, poi riallineare `main` a
  `origin/main` (`git reset --hard`, con conferma). Può ripetersi a ogni revisione, perché `harness-note` committa sul
  `main` locale: la skill non lo prevede.
- Il caso «Remoto vuoto» non è ancora stato provato con `/core:ship` su un repository GitHub vero.
- Le convenzioni nuove e lo «Stato del rilascio» sono istruzioni senza test: vanno osservate in sessioni vere.
- L'importazione del file di riserva in `harness-review` §1 non è mai stata provata con note presenti.
- `find_harness_clone` cerca solo in `~/Documents/GitHub/`: con i repository altrove serve l'opzione `harness_repo`.
- L'avviso del server MCP dipende dal formato di `~/.claude.json`: visto solo nel test.
- Ereditati e non ricontrollati: order-management usa ancora il flag `accountingChecked` invece di una regione;
  `--yes` in `modeler-release.yml` mai visto in un run vero; primo run di `modeler-apply`/`modeler-release`; avviso dei
  ruoli e riquadri delle regioni non visti nel browser; `psql` assente sul Mac (shim sotto); `guard_harness_edit` solo
  Edit/Write; `MAX_ROWS` non si applica al box `Role`; test con `MODELER_PG` non eseguiti dopo la PR #43.

## Prossimi passi
1. Committare questo file sul branch, poi `/core:ship`: `release.py --write` (`core` 0.30.0), push, PR, merge dopo
   conferma.
2. Riallineare il `main` locale a `origin/main` (vedi «Problemi aperti»).
3. Qui: `git pull && ./install.sh`, poi `/reload-plugins` nelle sessioni aperte. Altri computer con il clone: lo stesso;
   senza clone: `claude plugin marketplace update iovino-harness && claude plugin update core@iovino-harness`.
4. Nelle app sotto la 0.40.1 (ACS-GSSI, LudoActivityManager, modeler-sandbox): `/modeler:install`, poi
   `npm run model:validate` e `npm run model:drift`.
5. In ACS-GSSI: rifare con `npm run model:apply -- <proposta> --write` una proposta che cambia una regola e controllare
   `git diff --stat domain.ecore.yaml`: solo le righe cambiate.
6. Con Docker acceso: i test con `MODELER_PG` (comandi sotto).

## Per riprendere
`cd <clone> && git switch feat/core-harness-review-2026-12-15 && claude` (il branch esiste solo su questo computer finché
non è pubblicato). Dopo una modifica ai plugin: `/reload-plugins`.
Test senza database: `python3 -m unittest discover -s tests && python3 -m unittest discover -s plugins/modeler/tests && node --test plugins/modeler/tests/*.test.mjs && claude plugin validate .`
Test con database (motore end-to-end, «view as», migrazione dei ruoli; Docker Desktop acceso):
```bash
docker run -d --rm --name modeler-pg-test -e POSTGRES_PASSWORD=pg -p 55499:5432 postgres:16
mkdir -p /tmp/pgbin && cat > /tmp/pgbin/psql <<'PY'
#!/usr/bin/env python3
import subprocess, sys
args = [a.replace("localhost:55499", "localhost:5432") for a in sys.argv[1:]]
sys.exit(subprocess.run(["docker", "exec", "-i", "-e", "PGPASSWORD=pg", "modeler-pg-test", "psql", *args], stdin=sys.stdin).returncode)
PY
chmod +x /tmp/pgbin/psql
PATH=/tmp/pgbin:$PATH MODELER_PG=postgresql://postgres:pg@localhost:55499/postgres python3 -m unittest discover -s plugins/modeler/tests
docker stop modeler-pg-test
```
File da leggere per primi: `CLAUDE.md`, `NOTES.md` (le tre voci di dicembre e le due rinviate),
`plugins/core/skills/ship/SKILL.md` §1, `plugins/core/context/conventions.md` («Lavoro sul codice»),
`plugins/core/agents/code-reviewer.md`.
