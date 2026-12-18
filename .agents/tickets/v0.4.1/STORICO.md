# Storico di v0.4.1 (campagne pilota: promo via DM e commenti Instagram)

> Registro breve del lavoro svolto, spostato qui da `planner/current.md` alla chiusura della versione (2026-12-18).
> La spec è nel [README](README.md), il modello nel [domain-model](domain-model.md), il contract congelato in
> [contracts.md](contracts.md), i ticket nei file `NN-*.md`, le decisioni in `.agents/decisions/0001-0005`.
>
> **Esito**: **in produzione dal 2026-11-25** su `https://fidelitree.app` (merge della PR #9 su `main`, deploy
> automatico), **tag `v0.4.1`** il 2026-12-18 su `2640ad4`. 1140 test verdi. Collaudo su Instagram vero il 2026-11-25
> (con riserve), verifiche in produzione il 2026-12-18 ([pre-release.md](pre-release.md)).

## Cronologia

- **2026-11-12** — la v0.4.0 completa (adesioni, pagina `/p/`, secondo QR) viene **archiviata** su `feature/campagne`
  (non mergiare). Il founder la riduce per i pilota: nasce v0.4.1 su `feature/campagne-pilota`, con il processo a skill.
  Grilling, **gate 1** (spec: 30 criteri AC-01..30, schede 0001-0005) e **gate 2** (modello e contract congelati,
  ticket 01-06, 7 scostamenti accettati).
- Ticket **01 (modello `Campaign`, script SQL, core) — 2026-11-12**: versione 0.4.1, `app/core/text.py`,
  `migrations/0001_campagne.sql`, core puro di `campaign_service`; 1066 test.
- Ticket **02 (dashboard admin: campagne e pausa che archivia) — 2026-11-13**: API admin e sezione «Campagne»; 1074 test.
- Ticket **03 (webhook: parola chiave in DM e risposte alle storie) — 2026-11-13**: `_reply_with_campaign`, contatore
  atomico; 1098 test.
- Ticket **04 (commenti: risposta privata) — 2026-11-13**: `comment.received`, `WEBHOOK_EVENTS`,
  `zernio_check send-private-reply`; 1123 test.
- Ticket **05 (scanner: «Applica») — 2026-11-13**: campagne nella gestione della carta; 1137 test.
- Ticket **06 (documentazione e strumenti di collaudo) — 2026-11-13**: `deploy.md`, `collaudo.md`,
  `replay_webhook --comment`; 1139 test. Il vecchio 06 «misto» era stato diviso in 06 (agente) e 07 (founder).
- **2026-11-25** — Ticket **07 (script SQL su `development` e collaudo su Instagram vero) ✅ con riserve**: dashboard,
  DM, commenti, scanner e log ok; rinviati i non follower (passo 14), le storie (22) e il negozio in attesa (20).
  Ticket **08** (log della risposta privata senza id, 1140 test). Ticket **09** e **10** **superati**: rischi accettati
  (F-02 b-c, F-03). **Review di gate 3** approvata con rischi in F-01 e F-04. Merge su `develop` (PR #8).
- **2026-11-25** — **Release**: branch di backup di `production` (`backup-2026-11-25`), script SQL applicato a mano su
  Neon `production` (12 colonne, indice `ix_campaign_merchant_id`), PR #9 `develop` → `main`, deploy attivo.
- **2026-12-18** — la `ADMIN_SECRET_KEY` di produzione non si ritrovava: sostituita dal console DO (resta cifrata
  `SECRET`; il valore sta solo nel password manager del founder). Smoke test su `https://fidelitree.app` tutto ok.
  Verifiche in produzione (tabella `campaign`, campagna `NATALE` in DM e da commento, «Applica» dalla PWA) fatte dal
  founder; log di DigitalOcean senza segreti né testi. Tag `v0.4.1` e riallineamento di `develop` a `main`.

## Rischi accettati e cosa resta aperto

Vedi la sezione F-01..F-04 della spec e la sezione «Rinviato dalla review di v0.4.1» della [roadmap](../../planner/roadmap.md).
In breve: AC-22 e AC-23 senza test automatici, atomicità di «Applica» e pulsante dopo errore di rete, test mancanti su
AC-10, AC-11, AC-15 e AC-17, bug del commento con testo non stringa; non follower, risposte alle storie e negozio in
attesa con campagne mai provati dal vivo; «Applica» senza limite per carta (scelta per l'MVP).
