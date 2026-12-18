# Fidelitree — Guida per Coding Agent

> **Punto di ingresso unico** per qualsiasi coding agent (Claude Code, Codex, Gemini CLI, OpenCode, ...).
> Leggi questo file prima di toccare il codice. Approfondimenti in [`.agents/`](.agents/).

> **Versione in produzione: v0.4.1 — Campagne pilota: promo via DM e commenti Instagram**, in produzione dal 2026-11-25 su
> `https://fidelitree.app` (tag `v0.4.1`, Neon `production`). Spec in [`.agents/tickets/v0.4.1/`](.agents/tickets/v0.4.1/README.md),
> decisioni in [`.agents/decisions/`](.agents/decisions/README.md), storico in
> [`STORICO.md`](.agents/tickets/v0.4.1/STORICO.md).
>
> Costruita su **v0.3.0 — carta fedeltà via DM Instagram (Zernio)**, in produzione dal 2026-10-30 (ticket in
> [`.agents/tickets/v0.3.0/`](.agents/tickets/v0.3.0/README.md)): prima release in produzione dopo v0.1.0, assorbe v0.2.x
> (mai rilasciata; storia in [`.agents/tickets/v0.2.0/`](.agents/tickets/v0.2.0/README.md)). Lo stato del lavoro è in
> [`.agents/planner/current.md`](.agents/planner/current.md). In produzione ci sono dati veri: ogni modifica allo schema
> richiede lo script SQL preparato prima (vedi «Vincoli»). Nessun merge su `develop`/`main` e nessun tag senza l'ok
> esplicito dell'utente. Cosa manca prima dei pilota: `.agents/planner/current.md`.

## Contesto di business

**Fidelitree** è una micro-SaaS solo-founder di **carte fedeltà digitali che piantano alberi veri** per piccoli negozi (bar, forni, fioristi...).

- **Per il cliente finale** è una carta fedeltà che riceve **scrivendo al negozio su Instagram**: nessuna app né iscrizione, un link alla sua carta con cashback e *tree points*.
- **Per il merchant** è uno strumento di fidelizzazione con una storia di marketing pronta: *"questo mese, insieme ai nostri clienti, abbiamo piantato 5 alberi"*.
- **Per il founder** l'app è **gratuita per i merchant**: i ricavi arrivano da consulenza/gestione social e contenuti IA venduti ai merchant (modello agenzia). Gli alberi sono l'hook narrativo del build-in-public e **sono pagati dal founder** (Ecologi, ~0,80 €/albero, chiave API unica di piattaforma).

### Come funziona (v0.3.0)

1. **Il merchant collega il suo Instagram** dalle impostazioni: incolla la sua chiave **Zernio** (account gratuito suo), sceglie l'account Instagram Business/Creator; l'app configura da sola il webhook e la voce di menu "🌳 La mia carta" (solo se il menu del negozio è vuoto). Diventa attivo dopo un DM di prova.
2. **Il cliente scrive "CARTA" in DM al negozio** (o tocca la voce di menu). Zernio chiama il nostro webhook: se il cliente segue il negozio l'app crea (o ritrova) la sua carta e risponde con **una card** (titolo = nome del negozio, testo fisso, bottone "Apri la carta"); se non lo segue riceve solo l'invito a seguire e a riscrivere. Nessun dato dinamico nel messaggio; a ogni nuova parola chiave arriva di nuovo la stessa card con lo stesso link. **La carta vera la ricevono i clienti nuovi dei negozi approvati**: se il negozio è ancora in attesa di approvazione, un cliente nuovo riceve la stessa card con il link a `/carta-di-prova` (carta fittizia, nessuna riga `Card`); chi ha già una carta la apre vera.
3. Il link apre la **pagina carta** (`/c/<token segreto>`, nessun login): punti, cashback, livello del pool e un QR. Il merchant scansiona il QR dalla sua **PWA** e aggiunge **tree points** (e, a sua discrezione, **cashback** in €).
4. **Tree points del cliente → cashback**: raggiunta una soglia scelta dal merchant, i tree points della carta si convertono automaticamente in cashback (es. 50 punti → 2,00 €). Il merchant può disattivare la conversione ("solo alberi") e può sempre aggiungere/togliere cashback a mano.
5. **Pool del negozio (gamification collettiva)**: tutti i tree points raccolti dai clienti di un negozio nel **mese solare** formano il pool. Il pool raggiunge dei livelli:

   | Livello | Alberi piantati a fine mese (totali, non cumulativi) |
   |---|---|
   | 🥉 Bronzo | 1 |
   | 🥈 Argento | 3 |
   | 🥇 Oro | 5 |

   Le soglie di punti hanno un default di piattaforma (config) con override per singolo negozio deciso dall'admin. Il cliente vede sulla carta il livello del negozio e quanto manca al successivo.
6. **A fine mese** il founder lancia la chiusura del periodo (script con anteprima e conferma): per ogni negozio approvato si piantano gli alberi del livello raggiunto con la chiave Ecologi di piattaforma. Il pool riparte da zero.

### Regole di business chiave

- **Il founder paga gli alberi** → la spesa è controllata da tre leve: soglie decise dall'admin, merchant **approvati manualmente** (`is_approved`), **cap globale mensile** di alberi (env). Se la chiusura supera il cap, lo script si **blocca e chiede** al founder (nessuna ripartizione automatica in v0.2.0).
- **Il cashback lo paga il merchant** → soglia e valore della conversione li decide lui.
- Il pool conta i movimenti netti di tree points del mese (una rimozione per errore lo riduce); la **conversione in cashback non tocca il pool**.
- Lo scan del merchant **non pianta mai alberi**: la piantumazione avviene solo alla chiusura del periodo.
- **Solo un merchant attivo (approvato e non in pausa) aggiunge tree points e cashback**; in attesa o in pausa può solo togliere, senza conversioni (vedi «Stato del servizio»).
- **Il founder gestisce i merchant dalla dashboard `/admin`** (password = `ADMIN_SECRET_KEY`): vede chi si è iscritto, lo avvia (approva), lo mette in pausa o lo riattiva e gli reimposta la password con una temporanea. Non crea profili né modifica i dati del negozio da lì (vedi «Dashboard admin»).

## Stack

| Livello | Tecnologia |
|---|---|
| Backend | FastAPI + SQLModel (Python 3.12) |
| Frontend | Template Jinja2 + Vanilla JS (Tailwind via CDN, QR client-side); **PWA solo per il merchant** (scanner e gestione); pagina carta del cliente = pagina web semplice |
| Database | PostgreSQL su **Neon** oggi, **Supabase** in un rilascio successivo / SQLite in-memory (test) e su file (collaudo locale) |
| Auth | Merchant: interfaccia `AuthProvider` con provider **`local`** (email+password, hash `scrypt` stdlib in `AuthCredential` nel nostro DB, **ammesso in produzione**), `dev` (locale/test; l'app **non parte** con `ENVIRONMENT=production`) e `supabase` (stub, più avanti). Admin: `ADMIN_SECRET_KEY` (cookie `admin_session` di 12 ore sulla dashboard `/admin`, header `X-Admin-Key` per script e API). Cliente: **nessuna auth**, link segreto |
| Instagram | **Zernio** (API unificata social): webhook `message.received` + invio card; client httpx diretto. Pilota: **chiave Zernio del merchant**, cifrata |
| Cifratura | `cryptography` (AES-256-GCM) per chiave Zernio e secret del webhook; HMAC per indice cieco dell'IGSID e token del link |
| Alberi | Ecologi Impact API, **chiave unica di piattaforma** (env) |
| Hosting | **DigitalOcean App Platform** (Docker, auto-deploy da `main`) |

## Versionamento

- **Fonte unica della versione**: `[project] version` in `pyproject.toml` (SemVer 0.x).
- A ogni rilascio: bump in `pyproject.toml` → merge su `main` → tag git `vX.Y.Z` con lo stesso valore.
- `v0.1.0` = MVP cashback. `v0.2.0`/`v0.2.1` = pool del negozio + auth + wallet cliente (assorbe la vecchia "Release 2"; mai andata in produzione, non verrà rilasciata). `v0.3.0` = carta via DM Instagram (assorbe v0.2.x: prima release in produzione dopo v0.1.0). `pyproject.toml` è a `0.4.1` (campagne pilota, in produzione); `scripts/smoke_test_prod.py` ha la costante `EXPECTED_VERSION` da tenere uguale (un test le confronta: al prossimo bump fallisce finché non la si aggiorna).

## Comandi essenziali

```bash
# Ambiente (Windows)
.venv\Scripts\activate
pip install -r requirements.txt

# Avvio locale con hot-reload (richiede .env — vedi .env.example)
python local_main.py

# Test (SQLite in-memory: NON toccano il DB reale, nessuna rete)
python -m pytest
python -m pytest tests/unit      # solo core puro, velocissimi

# Utilità DB (ATTENZIONE: agiscono sul DATABASE_URL in .env = Neon development, o su quello del terminale.
# MAI su Neon production: lì ci sono dati veri)
python -m scripts.reset_db [--force]  # drop + ricrea schema (chiede conferma, --force la salta)
python -m scripts.seed_db [--links]  # 2 merchant, carte "Instagram" finte e scan di prova; --links stampa anche i link /c/<token> (segreti) (solo AUTH_PROVIDER=dev)

# Chiusura mensile: pianta gli alberi del pool (anteprima, conferma, idempotente)
python -m scripts.close_period [--month AAAA-MM] [--cap N] [--yes]

# Verifica la chiave Ecologi: chiamata reale con test=true, nessun addebito
python -m scripts.ecologi_check [--trees N] [--merchant-name NOME] [--month AAAA-MM]

# Zernio: chiamate reali con una chiave (ZERNIO_CHECK_API_KEY nel .env o nell'ambiente, oppure richiesta a video) o quella di un merchant
python -m scripts.zernio_check accounts | conversations | send-card | send-text | send-private-reply [--merchant-id N]

# Collaudo locale del webhook: evento message.received firmato verso il server (che invia DAVVERO a Zernio)
python -m scripts.replay_webhook --merchant-id N --conversation-id ID [--text CARTA | --postback] [--standby] [--follower si|no] [--event-id ID]
# oppure un comment.received firmato (senza --conversation-id): risposta privata con post e commento finti
python -m scripts.replay_webhook --merchant-id N --comment TESTO [--post-id ID] [--comment-id ID] [--event-id ID]

# Migrazioni: script SQL a mano in migrations/ (nessun comando): console Neon, prima development poi production
# dopo il branch di backup (procedura in .agents/workflows/deploy.md, «Applicare uno script SQL»)

# Collaudo manuale (.agents/workflows/collaudo.md): tunnel https + server con i log dell'app.
# run_collaudo si rifiuta con un DB che non sia Neon development o SQLite
cloudflared tunnel --url http://127.0.0.1:8001
python -m scripts.run_collaudo | Tee-Object -FilePath collaudo.log

# Dashboard admin del founder (password = ADMIN_SECRET_KEY): http://127.0.0.1:8001/admin  (in produzione: https://fidelitree.app/admin)

# Smoke test post-deploy (non pianta alberi; controlla anche /admin/login e l'API admin).
# La chiave admin si mette nella variabile d'ambiente ADMIN_SECRET_KEY, non come argomento (vedi deploy.md)
python scripts/smoke_test_prod.py https://fidelitree.app
```

## Mappa del codice

```
app/
  main.py               # FastAPI app, engine DB, lifespan (chiavi di cifratura, filtro dei log, create_all), router, /sw.js, /health
  core/
    config.py           # Settings da .env — variabili obbligatorie: vedi .env.example
    auth.py             # AuthProvider + provider dev/local (Supabase: stub); core puro: hash scrypt, regole password, freno ai tentativi, confronto della chiave admin
    security.py         # JWT (sessione merchant e sessione admin `role=admin`), controllo Origin/Host dei POST admin
    crypto.py           # AES-GCM (chiave Zernio, secret webhook), indice cieco IGSID, token del link, mask_secret
    dependencies.py     # get_session, get_auth_identity, get_current_merchant, require_admin_key (X-Admin-Key, API /api/merchant), require_admin_session / require_admin_action (dashboard), cookie di sessione (Secure in produzione)
    errors.py enums.py money.py clock.py   # errori di dominio (anche TooManyAttemptsError → 429), enum (Level, InstagramStatus...), centesimi↔euro, utc_now
    logging_filters.py  # filtro di uvicorn.access: maschera /c/<token> e /webhooks/zernio/<hook_id> nei log
  models/models.py      # tabelle SQLModel
  version.py            # versione letta da pyproject.toml (esposta da /health)
  schemas/              # Pydantic request/response
  services/             # un modulo per funzionalità: core puro + shell (vedi sotto)
    card_service.py     # carte, cashback, conversione tree points → cashback; stato del servizio (service_state, permessi di aggiunta/rimozione)
    instagram_service.py # trigger, card di risposta, finestra 24 h, quota, webhook → carta (o carta di prova), campagne in DM e commenti (risposta privata), link della carta
    zernio_service.py   # client API Zernio + zernio_credentials_for (UNICO punto che sa da dove arriva la chiave)
    merchant_service.py # registrazione, login con freno, cambio password, impostazioni, onboarding Instagram, dashboard admin (login admin, lista, stato, reset password)
    campaign_service.py # campagne promozionali: core puro (validazione, parola chiave, testi dei DM) + shell (CRUD admin, archiviazione con la pausa, richieste da DM e commento, «Applica» dello scanner)
    tree_service.py     # pool del negozio, livelli, chiusura periodo
    ecologi_service.py  # client Impact API Ecologi
    db_crud/            # accesso DB puro (card_crud, merchant_crud, campaign_crud)
  routes/
    admin.py            # dashboard del founder /admin (login, lista, approva/pausa/riattiva, reset password, campagne dei negozi)
    consumer/           # pagina carta /c/{token}, carta di prova /carta-di-prova, /privacy
    merchant/           # api + auth + pagine merchant
    webhooks.py         # POST /webhooks/zernio/{hook_id}
  templates/            # Jinja2 (consumer/, merchant/, admin/, partials/ condivisi: pwa, toast, levels, service_banner)
  static/               # PWA merchant: manifest.webmanifest, sw.js (servito anche da GET /sw.js), icone
migrations/             # script SQL a mano numerati (0001_campagne.sql), idempotenti: si applicano su Neon, non dall'app
scripts/                # reset_db, seed_db, close_period, ecologi_check, zernio_check, replay_webhook, run_collaudo, smoke_test_prod
tests/                  # pytest + conftest (SQLite in-memory); tests/unit/ = core puro senza DB
```

## Regole di lavoro

1. **Semplicità prima di tutto**: è una micro-SaaS, non un'architettura enterprise. Niente dipendenze o astrazioni non necessarie.
2. **Layer separati**: route → service → crud → modello. La business logic NON vive nelle route.
3. **Functional core / imperative shell, dentro lo stesso modulo**: ogni service è un *deep module* per funzionalità, diviso in due sezioni:
   - `# --- Core puro ---` in alto: funzioni deterministiche (calcoli, regole, trasformazioni). Possono dipendere **solo da Pydantic e dalla standard library**: niente `Session`, `httpx`, `fastapi`, niente `datetime.now()` (il tempo si passa come argomento). Sollevano **errori di dominio** (vedi `app/core/errors.py`), mai `HTTPException`.
   - `# --- Shell ---` in basso: I/O (DB, rete, orologio). Carica i dati, chiama il core, salva. Il più sottile possibile.
   - Le route traducono gli errori di dominio in risposte HTTP (handler globale).
   - I test del core stanno in `tests/unit/` e non usano DB né mock.
4. **Docstring in italiano** su ogni modulo, classe e funzione aggiunta o modificata: cosa fa, parametri non ovvi, cosa ritorna/solleva.
5. **Imita il codice esistente**: naming, stile dei template Tailwind, struttura dei test e delle fixture.
6. **Il progetto deve restare funzionante dopo ogni modifica**: gira `python -m pytest` prima di ogni commit.
7. **Branch**: si parte da `develop` (`feature/<nome>`; v0.3.0 su `feature/instagram-cards`), mai direttamente su `main`. Il push su `main` **deploya automaticamente in produzione**. Dettagli: [.agents/workflows/development.md](.agents/workflows/development.md).
8. **Niente segreti nel codice**: tutto passa da `.env` (locale) / env vars DigitalOcean (prod). `.env.example` documenta le variabili obbligatorie.
9. **Prima di una release**: segui [.agents/checklists/pre-release.md](.agents/checklists/pre-release.md).
10. **Decisioni architetturali importanti**: fermati e chiedi conferma all'utente prima di implementare.
11. **Aggiorna il planner**: a inizio lavoro leggi [.agents/planner/current.md](.agents/planner/current.md) (blocco «Harness»: versione, fase, ticket, prossimo comando) e aggiornalo a fine sessione.
12. **Collaudo manuale per feature**: ogni feature (o ticket) che cambia ciò che vede un utente aggiunge i suoi passi (URL, azione, atteso) in fondo a [.agents/workflows/collaudo.md](.agents/workflows/collaudo.md). Il founder li esegue in locale, su Neon `development`, prima del merge su `main`.
13. **Processo a skill**: il ciclo di una feature (grilling → spec → contract e ticket → TDD → review → release) segue le skill in [`.claude/skills/`](.claude/skills/), con ordine e gate in [CLAUDE.md](CLAUDE.md). Un agente diverso da Claude Code le legge come procedure in markdown.

## Vincoli e trade-off accettati (non "sistemarli" senza chiedere)

> **Dal 2026-11-11 le decisioni nuove non si aggiungono qui**: vanno in [`.agents/decisions/`](.agents/decisions/README.md) (una scheda per decisione) e le regole vigenti per area in [`.agents/specs/`](.agents/specs/README.md). Le voci sotto restano valide finché non vengono migrate nelle schede.

- **Chiave Ecologi unica di piattaforma** (decisione 2026-10-09, sostituisce quella per-merchant del 2026-07-09): sta in env (`ECOLOGI_API_KEY`), il founder paga tutti gli alberi. I merchant non hanno account Ecologi.
- **Ecologi: due chiavi, un solo URL, nome del negozio pubblico** (2026-10-14): non esiste un sandbox, la prova è il flag `"test": true` sullo stesso `ECOLOGI_BASE_URL`; `ECOLOGI_TEST_MODE` sceglie tra `ECOLOGI_TEST_API_KEY` e `ECOLOGI_API_KEY` (nessun fallback, nessun blocco legato a `ENVIRONMENT`). Il `name` mandato a Ecologi è `<negozio> · <mese> <anno>` e compare nella foresta pubblica **senza gestione del consenso** (i merchant sono pochi e informati a voce). Si salva solo `treeUrl` in `TreePlanting.ecologi_ref`.
- **Piantumazione solo a fine periodo, lanciata a mano** (2026-10-09): `scripts/close_period` con anteprima, conferma e idempotenza (un negozio non può essere chiuso due volte per lo stesso mese). Il cron/endpoint admin arriverà più avanti riusando lo stesso core.
- **Cap globale sforato → blocco, non ripartizione** (2026-10-09): lo script mostra lo sforamento e chiede al founder se procedere.
- **Gli errori Ecologi non bloccano mai lo scan**: lo scan non chiama più Ecologi. Durante la chiusura, un errore su un negozio non blocca gli altri; il negozio resta non chiuso e si ritenta.
- **Auth merchant: interfaccia con provider** (2026-10-09): la verifica del token è dietro `AuthProvider` con provider `dev` (locale/test). ~~Supabase in un rilascio successivo, niente password nel nostro DB~~ — **superato il 2026-10-27**: provider `local` nel pilota (voce sopra), Supabase più avanti. Dal 2026-10-22 l'auth serve solo ai merchant.
- **Auth merchant nel pilota: provider `local`** (2026-10-27, ticket 11 — **implementato**; **sostituisce** «niente password nel nostro DB»): `AUTH_PROVIDER=local` (ammesso in produzione), email+password (8-128 caratteri) con hash `scrypt` (stdlib, N=2^14 r=8 p=1, salt per password, formato `scrypt$n$r$p$salt$hash`) in una tabella `AuthCredential` **separata** dai dati del negozio (nessuna FK: `Merchant.auth_user_id == AuthCredential.user_id`), sessione JWT con `ver` = `token_version` (un reset o un cambio password invalida le sessioni; `verify_token` legge la credenziale a ogni richiesta). Stesso errore «Credenziali non valide» per email sconosciuta e password errata (con hash fittizio per tempi simili). **Freno ai tentativi** sul login (deciso il 2026-10-27, solo **per email**: niente freno per IP, dietro il proxy di DO sarebbe globale o falsificabile): dal 3° errore la risposta avvisa («dopo 5 errori l'accesso si ferma per 15 minuti»), al 5° dice che l'accesso è sospeso, dal 6° tentativo 429 con `Retry-After` e l'invito a chiedere al founder il reset; controllato prima di ogni verifica, il successo azzera il contatore. Il contatore è **in memoria**: vale con un solo processo (oggi così), si azzera al riavvio e con più processi il limite si moltiplica (punto aperto in roadmap). Il cookie è `Secure` con `ENVIRONMENT=production`. Il merchant cambia la password da `/merchant/settings` (`POST /api/merchant/me/password`); se cancelli un merchant dall'API admin se ne va anche la credenziale. Nessun OTP, nessun invio di email, **nessun link di invito o a scadenza**: il merchant si registra da solo da `/merchant/register` (il founder gli manda quel link) e il founder lo avvia dalla dashboard `/admin` (ticket 13, **implementato**); se dimentica la password la reimposta il founder dalla dashboard con una password temporanea (`set_password`; il reset azzera anche il freno di quell'email), che il merchant cambia dalle impostazioni. Il DB resta **Neon**; Supabase (Auth e/o DB) si valuta più avanti, oltre ~100 merchant.
- **Stato del servizio: in attesa / attivo / in pausa** (2026-10-27, ticket 12 — **implementato**): derivato da `Merchant.is_approved` e `Merchant.is_paused` (nessun enum in DB; `ServiceState` e `card_service.service_state`; un non approvato è sempre «in attesa», la pausa conta solo se approvato). **In attesa** (iscritto, non approvato): può collegare Instagram e fare il DM di prova, ma a un cliente nuovo la card (e l'eventuale testo di ripiego) porta a `<PUBLIC_BASE_URL>/carta-di-prova` (carta fittizia, nessun dato, nessuna riga `Card`, nessun indice cieco salvato); un cliente che ha già una carta riceve il link vero. **In attesa o in pausa** (prova finita o abbonamento non pagato, deciso a mano): lo scanner può solo **togliere** cashback e tree points (403 per ogni aggiunta, prima di scrivere; delta 0 resta ammesso), nessun accredito e **nessuna conversione** (nemmeno togliendo: il merchant può abbassare la soglia dalle impostazioni); l'avviso sta solo nello scanner e nelle pagine del merchant (banner e pulsanti di aggiunta disattivati), **il cliente non vede nessuna differenza** (`/c/<token>` identica in ogni stato, verificato a byte). La chiusura mensile non cambia (conta `is_approved`): un negozio in pausa partecipa con i punti raccolti prima. Nessuno stato «sospeso dal merchant»: per fermarsi usa «Scollega» e chiede la pausa. Il cambio di stato è manuale, dalla dashboard `/admin` (ticket 13: «Avvia» approva e toglie la pausa; «Metti in pausa» e «Riattiva» valgono solo per un negozio già approvato, 409 su uno in attesa; anche `POST /api/merchant/{id}/approve` toglie la pausa); nessun pagamento in app.
- **Dashboard admin `/admin`** (2026-10-27, ticket 13 — **implementato**): accesso con `ADMIN_SECRET_KEY` (nessun account admin, nessuna modifica allo schema). `POST /admin/login` confronta la password in tempo costante e imposta il cookie `admin_session` (JWT `role=admin` firmato con `JWT_SECRET_KEY`, httpOnly, SameSite=Strict, **12 ore**, valido solo sotto `/admin`, `Secure` in produzione); le API `/admin/api/*` accettano anche l'header `X-Admin-Key` (curl, smoke test), mentre `require_admin_key` e `/api/merchant/*` restano com'erano. Una `ADMIN_SECRET_KEY` vuota non fa entrare nessuno. Pagine HTML senza sessione → 303 al login, API → 401. **Freno**: lo stesso del login merchant con chiave fissa `admin` (5 errori in 15 minuti → 429, in memoria: stessi limiti). Il contatore è globale, quindi chiunque può fermare il *form* per 15 minuti con 5 tentativi sbagliati: l'header `X-Admin-Key` non ha freno (chiave casuale lunga) ed è la via di ripiego. **CSRF**: i POST con sessione a cookie (login compreso) devono avere `Origin` (o `Referer`) uguale all'header `Host`, altrimenti 403 (`Origin: null` vale come estraneo; con un `X-Admin-Key` corretto il controllo non serve); le risposte admin hanno `Cache-Control: no-store`, `noindex` e `Referrer-Policy: same-origin` (con `no-referrer` il browser manderebbe `Origin: null` e ogni azione darebbe 403). La sessione non è revocabile: il logout cancella solo il cookie e il JWT scade da solo in 12 ore (cambiare `ADMIN_SECRET_KEY` non la annulla; cambiare `JWT_SECRET_KEY` sì, ma chiude anche le sessioni dei merchant). **Lista** (`GET /admin/api/merchants`, al massimo 200 righe dalle più recenti): nome attività, email, telefono, iscrizione, stato del servizio, stato Instagram («Collegato con Zernio» e non «Attivo», per non confonderlo con lo stato del servizio), `@username` pubblico, carte e punti del mese; mai chiavi, secret, `hook_id`, hash o id del provider. Filtro per stato e ricerca per nome/email lato client; la pagina costruisce il DOM solo con `textContent` (i nomi li scrivono i merchant). **Azioni** (`POST /admin/api/merchants/{id}/approve|pause|resume|reset-password`): `approve` imposta `is_approved` e toglie la pausa (da ogni stato); `pause` e `resume` valgono solo per un negozio approvato (409 su uno in attesa); un'azione ripetuta non cambia nulla; id inesistente 404. `reset-password` genera una password temporanea di 12 caratteri (alfabeto senza caratteri ambigui), la imposta con `set_password` (le sessioni aperte del merchant decadono), **azzera il freno del login di quell'email** (il 429 del merchant dice di chiedere il reset) e la mostra **una sola volta** nella risposta (mai nel DB in chiaro né nei log; 409 se il negozio non ha una credenziale, cioè creato dall'API admin; 400 con un provider diverso da `local`). Il founder non crea profili, non elimina e non modifica i dati del negozio dalla dashboard (restano nell'API admin con `X-Admin-Key`).
- ~~**Iscrizione cliente obbligatoria, niente carte anonime né WhatsApp** (2026-10-09)~~ — **ANNULLATO il 2026-10-22**: la carta nasce da un DM Instagram, il cliente non ha account né autenticazione e vede la carta con un link segreto. Spariscono OTP cliente, wallet, QR `/join/{negozio}` e `Customer`. WhatsApp resta escluso.
- **Carta via DM Instagram con Zernio** (2026-10-22): trigger = DM con la parola chiave **unica di piattaforma** (`INSTAGRAM_CARD_KEYWORD`, default `CARTA`; maiuscole, accenti, punteggiatura ed emoji ignorati, corrispondenza esatta) oppure voce del menu persistente "🌳 La mia carta" (impostata all'onboarding solo se il menu del negozio è vuoto). Gli altri messaggi sono ignorati in silenzio. Commenti e risposte alle storie sono **in v0.4.1** (campagne pilota: risposta privata al commento, DM alla parola chiave di una campagna): regole in `.agents/specs/carta-instagram.md` e `.agents/specs/campagne.md`, in produzione dal 2026-11-25 (non follower e storie non provati dal vivo).
- **Risposta = una sola card** (2026-10-22): un invio per azione, generic template con titolo = nome del negozio (≤ 80 caratteri, validato anche in registrazione), sottotitolo fisso, un bottone "Apri la carta". **Nessun dato dinamico** nel messaggio: punti, livello e cashback solo nella pagina carta. Limiti di caratteri verificati nel core. Unico ripiego: testo fisso con il link se Meta rifiuta la card a un non follower (errore 2/1545133). La card **non si vede su Instagram desktop** (limite Meta): accettato, l'uso è in negozio da telefono.
- **Carta solo a chi segue il negozio** (2026-10-23, modifica la regola "card a tutti"): `message.sender.instagramProfile.isFollower` del webhook decide. `true` → card; `false` → **nessuna carta**, solo un testo fisso "per avere la carta segui @negozio, poi riscrivi CARTA" (`outcome` `follow_requested`, nessuna riga `Card`); `null` (dato non disponibile) → card, da rivedere nel collaudo finale con un profilo che segue e uno che non segue. Chi non segue non ha i vantaggi (cashback, punti, alberi). Il ripiego "testo con il link" resta solo come rete di sicurezza se Meta rifiuta comunque la card (2/1545133). Il blocco vale per tutti i negozi; opzione per singolo negozio e testo scelto dal merchant sono in roadmap.
- **QR "apri la chat" in negozio** (2026-10-23): link `https://ig.me/m/<username>` stampato come QR, fatto **a mano dal founder** su richiesta del merchant. Fuori dall'app. Nelle istruzioni ai merchant basta una riga: *per stampare un QR che apre la chat, contatta il founder* (lo prepara a mano da `https://ig.me/m/<username>`).
- **Identità del cliente** (2026-10-22): una carta per coppia (negozio, IGSID). Dell'IGSID si salva solo l'**indice cieco** HMAC-SHA256 (`IGSID_HMAC_KEY`, chiave **non ruotabile** senza scollegare le carte); per rispondere si usa il `conversation.id` di Zernio. Nessuno username, nome, foto o testo dei messaggi salvato. Niente tabella `Customer`: l'IGSID è diverso per ogni account Instagram, un cliente "trasversale" tra negozi non esiste (si potrà aggiungere quando ci sarà un dato che vale tra negozi).
- **Link della carta** (2026-10-22): `/c/<token>` con token = HMAC(`CARD_LINK_KEY`, id carta + versione), mai salvato (nel DB solo l'hash); stesso link a ogni messaggio, revoca = versione +1. Mai l'IGSID nell'URL. Il token nel percorso è mascherato nei nostri log; i log di DigitalOcean sono accettati (il "segreto dopo #" è in roadmap per quando l'app cresce).
- **QR della pagina carta = id della carta** (2026-10-22), distinto dal token: lo legge solo lo scanner del merchant del negozio, una foto del QR non apre la carta. In chat non si manda nessun QR.
- **Zernio: chiave del merchant nel pilota** (2026-10-22): ogni merchant ha il suo account Zernio gratuito, incolla la sua chiave (validata con una chiamata reale, salvata cifrata AES-GCM con `ENCRYPTION_KEY`, mai restituita né loggata, cancellata allo scollegamento). Webhook configurato in automatico, **uno per negozio** con id opaco nel path e secret per negozio. `zernio_service.zernio_credentials_for(merchant)` è l'**unico** punto che sa da dove arriva la chiave: la migrazione alla chiave unica del founder (un `profileId` per negozio) cambierà solo quella funzione e l'onboarding.
- **Webhook sincrono e idempotente** (2026-10-22): dedup su `X-Zernio-Event-Id` (riga inserita per prima, conservata 7 giorni), risposta entro 5 s, timeout 4 s verso Zernio (misurato 2026-10-26: 1,2-3,1 s per invio; con 3 s scadeva a freddo), **nessun nuovo tentativo** sugli invii (un 5xx può aver già consegnato: il cliente riscrive la parola chiave). Si risponde solo entro **24 h** dal `sentAt` del messaggio del cliente; nessun invio proattivo.
- **Standby (ManyChat o altra app proprietaria della conversazione)** (2026-10-22): nessuna carta né invio, solo rilevamento e avviso nel pannello del merchant perché scolleghi l'altra app.
- **Quota Zernio: contatore e avviso, nessun blocco nostro** (2026-10-22): `ZernioSendCounter` per ambito di quota (= team Zernio; oggi Zernio non espone l'id del team, quindi l'ambito è `account:<id>` dell'account Instagram del negozio) e mese UTC, avviso al `ZERNIO_SEND_WARN_PERCENT` (75%) di `ZERNIO_MONTHLY_SEND_LIMIT` (10.000); oltre, è Zernio a fermare gli invii (403 gestito).
- **Errori Zernio** (2026-10-22): 401/403 chiave → stato "chiave non valida" nel pannello; 429/5xx → solo log.
- **Privacy** (2026-10-22): informativa in `/privacy` (bozza da far verificare al founder), linkata in fondo alla pagina carta. Conservazione: finché il cliente non chiede la cancellazione al negozio (che elimina la carta) o il negozio esce. DPA con i merchant, comando di cancellazione via DM e pulizia automatica in roadmap.
- **PWA solo merchant** (2026-10-22): manifest con `start_url` `/merchant/scanner` e scope `/merchant/`; la pagina carta del cliente non ha manifest né service worker.
- **`cryptography` torna** (2026-10-22, tolta in v0.2.0): serve la cifratura autenticata della chiave Zernio. Chiavi solo da env, l'app non parte se mancano.
- **Un solo modello di negozio** (2026-10-09): niente campo `mode`; "solo alberi" = conversione disattivata.
- **Modello dati: denaro, tempo, pool** (2026-10-12): soldi in **centesimi interi** (`*_cents`, mai float; euro solo ai bordi); timestamp **UTC aware** e mese **UTC** deciso in scrittura (`period` 'YYYY-MM'; niente fusi orari, lo scarto di 1-2 ore col mese italiano è accettato); il pool del mese è il contatore **`MerchantPool`** aggiornato a ogni scan nella stessa transazione (cache del registro `PointTransaction`, che resta fonte di verità; `close_period` si ferma se divergono); `TreePlanting` unica per `(merchant, period, test)` con snapshot `pool_points` ed `ecologi_ref`.
- **Provider `dev` e password dei merchant del seed** (2026-10-13): il provider `dev` tiene le password in memoria del processo, ma il seed gira in un processo separato dal server; per questo `DEV_AUTH_PASSWORD` (env, default `dev-password`) vale per ogni merchant non registrato in memoria. Solo locale/test: con `ENVIRONMENT=production` il provider `dev` non parte; la variabile non va impostata in produzione.
- **Merchant creato dall'admin senza `auth_user_id`** (2026-10-13): non può accedere né registrare la stessa email (409). Limite accettato fino a Supabase; "adottare" la riga alla registrazione senza email verificata sarebbe un buco di sicurezza (vedi roadmap).
- **Niente Alembic**: lo schema è gestito da `create_all()` all'avvio; il DB si resetta con gli script. Alembic tornerà quando i dati di produzione andranno preservati.
- **Modifiche allo schema = migrazione preparata prima** (2026-10-29, decisione del founder): `create_all()` non altera le tabelle esistenti, quindi **qualsiasi** modifica alla struttura del DB (anche una sola colonna o un valore di enum) richiede **prima** uno script SQL o Alembic preparato e provato su un branch Neon (rifare `development` da `production`, applicare, provare l'app), **poi** applicato in produzione con un branch di backup. Vale dal giorno in cui in produzione ci sono dati veri; fino al primo deploy il reset è ammesso. Nota: i valori degli enum in Postgres sono i **nomi** dei membri (es. `SEND_UNCERTAIN`) e un valore nuovo richiede `ALTER TYPE ... ADD VALUE`. La produzione usava Alembic con il prototipo precedente (tabella `alembic_version`, azzerata al primo deploy).
- **Ambienti** (2026-10-29): **nessuno staging** (niente seconda app DO: una micro-SaaS senza ancora pilota). Locale = app avviata direttamente (non in Docker) con `.env` che punta al branch Neon **`development`** (fisso, mai a `production`); i test (`pytest`) forzano un SQLite temporaneo da `tests/conftest.py` e non toccano mai Neon. Produzione = app DO `fidelitree` (branch `main`, dominio `fidelitree.app`) con il branch Neon **`production`**. Prima di un rilascio si prova in locale con tunnel `cloudflared` e Neon `development`; in caso di errore grave si torna indietro con git (e, se lo schema è cambiato, col branch Neon di backup).
- **Dipendenze fissate** (2026-10-30): `requirements.txt` con versioni `==`. Senza versioni il build Docker prendeva l'ultima release e SQLAlchemy 2.1 ha rotto il primo deploy (per `postgresql://` usa psycopg 3, qui c'è psycopg2): SQLAlchemy resta nella serie 2.0 finché il driver è psycopg2. Un aggiornamento passa da pytest, pip-audit e un avvio vero su Neon `development` (la CI usa SQLite). Procedura in `deploy.md`.
- **DB di produzione: endpoint diretto di Neon** (2026-10-30), non il pooler: un solo processo con il suo pool SQLAlchemy; il pooler servirà con più istanze. Le password dei branch sono diverse (un branch nato da `production` ne eredita la password: va reimpostata).
- Il vecchio prototipo in `feature/trees` è archivio, non mergiare.

## Approfondimenti

| Documento | Contenuto |
|---|---|
| [.agents/tickets/v0.3.0/README.md](.agents/tickets/v0.3.0/README.md) | Ticket con cui è stata costruita v0.3.0 (carta via DM Instagram) |
| [.agents/tickets/v0.2.0/README.md](.agents/tickets/v0.2.0/README.md) | Ticket con cui è stata costruita v0.2.0 (storia e decisioni) |
| [.agents/architecture/overview.md](.agents/architecture/overview.md) | Architettura, modello dati, segreti, flussi (webhook, onboarding, scan), punto di aggancio Zernio, endpoint |
| [.agents/architecture/zernio-notes.md](.agents/architecture/zernio-notes.md) | Vincoli Zernio e Meta con le fonti (limiti, firma, retry, quota, standby) |
| [.agents/workflows/development.md](.agents/workflows/development.md) | Git flow, ciclo di sviluppo di una feature |
| [.agents/workflows/deploy.md](.agents/workflows/deploy.md) | Deploy DigitalOcean + Neon, env vars, procedura di release, rollback (codice e schema), dipendenze |
| [.agents/workflows/collaudo.md](.agents/workflows/collaudo.md) | Collaudo manuale in locale prima del deploy: parte fissa e passi per feature |
| [.agents/checklists/pre-release.md](.agents/checklists/pre-release.md) | Checklist prima del merge su main |
| [.agents/planner/roadmap.md](.agents/planner/roadmap.md) | Backlog e feature future |
| [.agents/planner/current.md](.agents/planner/current.md) | Stato corrente del lavoro |
| [.agents/specs/](.agents/specs/README.md) | Come funziona oggi ogni area del sistema (spec vive) |
| [.agents/decisions/](.agents/decisions/README.md) | Decisioni architetturali e di business, una scheda ciascuna |
| [.agents/glossario.md](.agents/glossario.md) | Vocabolario del dominio, unico per spec, codice e test |
| [.agents/fuori-scope.md](.agents/fuori-scope.md) | Idee valutate e scartate, con il motivo |
