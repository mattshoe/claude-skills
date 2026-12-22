# The MTG collection API

One Cloudflare D1 database behind a REST API. It is **the** collection — not a
copy of one, not a cache in front of one.

| | |
|---|---|
| API | `$MTG_API_URL` |
| Web UI | `$MTG_WEB_URL` |
| Code | `$MTG_API_REPO` |
| Backups | ``$MTG_BACKUP_DIR``, nightly, plus D1 Time Travel for 30 days |

Reads are open. Anything that writes needs an admin token.

## Config

Nothing about a deployment is hardcoded. Every skill reads it from
`~/.mtg-api.env`, loaded with `set -a; . ~/.mtg-api.env; set +a`:

| Var | What |
|---|---|
| `MTG_API_URL` | the Worker, no trailing slash |
| `MTG_WEB_URL` | the web UI |
| `MTG_OWNER_ID` | your owner id, `owner_id` on every table and view. Filter on this |
| `MTG_ADMIN_PASSWORD` | mints write tokens, never commit it |
| `MTG_API_REPO` | local checkout of the API code |
| `MTG_BACKUP_DIR` | where backups land |

If the file or a var is missing, stop and ask for it. Never guess a URL.
Keep the file `chmod 600`.

## Start here, every time

```bash
curl -s $MTG_API_URL/schema | head -c 3000
```

That returns every table and view with its columns, row counts and the join
keys. **Never state a number about the collection from memory or from a
document — query it.** Counts change daily and a stale number in a doc gets
believed.

## Reading: `POST /query`

Arbitrary read-only SQL. One statement per call.

```bash
curl -s -X POST $MTG_API_URL/query \
  -H 'content-type: application/json' \
  -d '{"sql":"SELECT name, qty FROM cards WHERE owner_id = ? AND cmc <= 2 LIMIT 20","params":[$MTG_OWNER_ID],"fmt":"objects"}'
```

- `fmt`: `rows` (default — `cols` once, rows as arrays, cheapest to read),
  `objects`, or `tsv`.
- `limit` caps the result, default 5000.
- `GET /query?sql=...` exists for callers that can only fetch a URL. It is
  **read-only by design**; POST is not restricted.
- Errors come back as `{"error":"near \"SELEC\": syntax error"}` with a 400.

Set a real `User-Agent`. Cloudflare answers some default agents with a 403.

## Writing

Every write needs a bearer token. Get one with the password in
`~/.mtg-api.env`:

```bash
set -a; . ~/.mtg-api.env; set +a
TOKEN=$(curl -s -X POST $MTG_API_URL/admin \
  -H 'content-type: application/json' \
  -d "{\"password\":\"$MTG_ADMIN_PASSWORD\"}" | python3 -c 'import json,sys;print(json.load(sys.stdin)["token"])')
```

Tokens do not expire — rotating `ADMIN_PASSWORD` is what revokes them.
Then send `-H "authorization: Bearer $TOKEN"`.

That token is the operator, and the operator has no collection of its own.
`/cards/add`, `/cards/remove` and `/decks/create` must say whose collection
they mean with `collection`, the account's public key, which is `users.key`:

```bash
COLLECTION=$(curl -s -X POST $MTG_API_URL/query -H 'content-type: application/json' \
  -d "{\"sql\":\"SELECT key FROM users WHERE id = $MTG_OWNER_ID\"}" \
  | python3 -c 'import json,sys;print(json.load(sys.stdin)["rows"][0][0])')
```

Leave `collection` out and the operator gets a 400. An `owner` field in the
body is refused with a 400 too, it is gone.

A deck is addressed by its `key`, the `decks.key` column. Never by slug,
`decks.slug` is null on every deck made in the app.

**Always dry-run first.** Every write endpoint takes `"dry_run": true`, returns
exactly what it would do, and writes nothing. Show the user that before applying.

| Endpoint | What it does |
|---|---|
| `POST /cards/add` | `{collection, list, dry_run}` — a decklist in, cards added |
| `POST /cards/remove` | same shape, cards taken out |
| `POST /decks/create` | a new deck from the wizard: `{collection, name, format, commander, bracket, list}`, the reply carries the new deck's `key` |
| `POST /decks/list` | `{key, commander, list}` — replaces a deck's list wholesale |
| `POST /decks/rename` | `{key, name}` — the name and nothing else |
| `POST /decks/disassemble` | `{key}` — deletes the deck, its cards go back to bulk |
| `GET /decks/formats` | the formats a deck can be |
| `POST /query` | read-only for everybody, admin included: only SELECT, WITH, VALUES and EXPLAIN run |
| `GET`/`POST /fetch-lists` | an account's saved Fetch lists, the whole set; the admin token names the account with `?user=<id>` to read and `"user": <id>` to write |
| `GET|POST /maintenance` | the daily job; `{"only":"orphans","wait":true}` |
| `GET /logs`, `GET /logs/stats` | the request log — admin, because it holds IPs |

`list` takes whatever an exporter produces — bare names, `4 Sol Ring`,
`1 Sol Ring (M3C) 409 *F*`, Archidekt categories, MTGO `SB:` prefixes, section
headings, and CSV from ManaBox / Moxfield / Deckbox. Format is detected, not
declared. A set code plus collector number pins an exact printing and **wins
over the name**, so check the preview: `1 Sol Ring (M3C) 409` resolves to
whatever M3C 409 actually is.

## The shape of the data

One row in `cards` per **(owner, printing, finish)**, with `qty` for how many of
that stack they have. So "how many Sol Rings" is `SUM(qty)`, never `COUNT(*)`.

Join keys:
- `cards.name_norm` = `lower(trim(name))`. `deck_cards.name_norm` and
  `totals.name_norm` match it.
- `cards.id` ← every `card_*.card_id`.
- `cards.oracle_id` ← `legalities`, `rulings`.

Useful views: `totals` (per owner+name), `card_usage` (owned / in_decks /
**free**), `bulk_cards` (`card_usage` where free > 0), `deck_gaps`,
`deck_conflicts`, `decks_not_built`, `card_prices`.

**Bulk is not a table.** It is `card_usage.free` — owned minus what decks have
claimed. Nothing moves a card "into bulk"; a deck letting go of it is what makes
it free.

## Gotchas that have each caused a real bug

- **Owner.** A database can hold several owners and the collections are never
  merged. Always filter `WHERE owner_id = $MTG_OWNER_ID`. Never filter on the
  `owner` name column: it was left blank on everything written from 2026-10-08
  until migration 0016, and that miss has hidden decks more than once. Views
  like `card_usage`, `totals` and `deck_gaps` only have `owner_id`.
- **Colour identity is stored alphabetically.** Azorius is `'UW'`, not `'WU'`;
  Golgari is `'BG'`. Sort the letters before comparing, or exact-match returns
  nothing.
- **Absence in `legalities` means not legal.** Only legal/banned/restricted are
  stored. Use `NOT EXISTS`; treat NULL as illegal, not unknown.
- **FTS**: `SELECT ... FROM card_search WHERE card_search MATCH 'proliferate'`.
  `card_search.rowid` = `cards.id`. Hyphenated tag slugs need double quotes —
  `-` is an FTS operator.
- **Basic lands and tokens are not tracked at all.** They were deliberately
  deleted from `cards`. A deck listing 20 Forests is not short 20 cards, and
  nothing will buy them.
- **D1 caps a statement at 100 bound parameters.** Chunk, or inline values you
  have validated.
- **Grouping fans out across printings.** `GROUP BY owner_id, name_norm` and take
  `MIN(id)` for a representative row.
- **`deck_cards` dedupes by name with `qty`** — always `SUM(qty)`.

## Editing a deck moves real cards

`POST /decks/list` and `POST /decks/create` reconcile the collection with the
list. Cards the deck drops go back to bulk; cards it gains come out of bulk;
and **anything bulk cannot cover is bought** — it goes through `/cards/add`
with full Scryfall enrichment so a real row exists. The reply carries
`returned` and `acquired`, and a dry run shows the shopping list first.

Proxy and PROPOSED decks buy nothing, because `card_usage` does not count them
as consuming anything.

**Read `acquired` in every dry run, even for cards the edit does not touch.**
The whole list is re-sourced on each edit. If another deck already claims
every copy of a card this deck holds, `card_usage.free` is below zero for it
and the edit buys one more copy, although that card was not part of the
change. There is no option to leave it short. If the user does not own the
extra copy, apply the edit, then take the copy back out with `/cards/remove`.
That leaves the collection as it was and the over-claim in place, and the
next edit of the deck will want to buy it again.

`sources` in the body, `{name_norm: 'bulk' | 'transfer' | 'buy'}`, picks where
copies come from when bulk cannot cover them. `transfer` takes spare copies
from the other collection, `buy` skips bulk and adds new copies.

## Maintenance and backups

A Worker cron runs daily at 08:10 UTC: prune prices, prune logs (7-day TTL),
sweep orphans, repair the search index, health check. Prices, tag backfill and
the backup run on the Mac at 03:00 (`scripts/nightly.sh`), because Scryfall rate-limits Cloudflare's shared egress
IPs after about twenty batches.

`python3 scripts/backup.py` writes a verified `.sql.gz` that restores into
plain SQLite. Run it before anything destructive.

## Working on the code

`$MTG_API_REPO`. Plain JavaScript ES modules, no framework, no build step.
`src/` is the Worker, `frontend/` is the site, `test/` runs the real Worker
against a real local D1 in workerd.

```bash
npm test          # eslint + the full suite, no network
npx wrangler deploy
```

The frontend deploys itself from `main` via GitHub Actions. Pages serves
everything with `max-age=600`, so the deploy stamps an import map with the
commit — do not remove that, or an edit takes ten minutes to reach a browser
and can arrive half-applied.

## The old system is gone

The Google Drive pipeline — five `collection-*.db` shards, `collection.py`,
`query.py`, `build_collection_db.py`, the `mobile-requests/` queue — is a
**frozen rollback**. Read it if you must; never write to it. Anything it says
about the collection is a snapshot from before the migration.

That folder's own `deckpool.py`, `deckcheck.py` and `deckchart.py` read those
shards, so their card pool is frozen too. Their scoring logic is still worth
reading; their data is not.
