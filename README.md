# Pokemon GO PvP Safe Trash

[Leia em portugues do Brasil](README.pt-BR.md)

Monorepo for a Pokemon GO PvP ETL and dynamic safe transfer string app.

The backend extracts PvPoke rankings, models released Pokemon GO families in SQLite, and exposes a FastAPI endpoint that calculates a safe transfer search string on demand. The frontend is a mobile-first Next.js app with rank sliders for Great League, Ultra League, and Master League.

## Tech Stack

- Backend: Python, pandas, requests, SQLite, FastAPI, Pydantic, pytest
- Frontend: Next.js, React, TypeScript
- CI: GitHub Actions

## Architecture

This root README gives only the monorepo overview. Architecture details live in:

- [Backend architecture](backend/README.md)
- [Frontend architecture](frontend/README.md)

```text
.
|-- backend/
|   |-- README.md                 # Backend architecture notes
|   |-- requirements.txt
|   |-- pytest.ini
|   |-- cache/                    # Local SQLite output, ignored by git
|   |-- config/
|   |-- tests/
|   `-- src/
|       |-- constants.py          # URLs, league cutoffs, region rules, transfer suffix
|       |-- database.py           # SQLite schema and persistence
|       |-- etl.py                # Extract -> Transform -> Load orchestration
|       |-- transform.py          # Family rank propagation and transfer string helpers
|       |-- api/main.py           # FastAPI app
|       `-- data_sources/
|           `-- pvpoke_client.py  # PvPoke rankings and gamemaster client
|-- frontend/
|   |-- README.md                 # Frontend architecture notes
|   |-- package.json
|   `-- app/
|       |-- page.tsx              # Dynamic safe trash UI
|       `-- globals.css
`-- .github/workflows/ci.yml
```

## Business Rule: Regional Isolation

Regional forms and base forms are separate PvP families. The backend propagates rank utility with this key:

```text
family_id|regional_form
```

For example, `FAMILY_VULPIX|alola` and `FAMILY_VULPIX|base` are independent. Alolan Ninetales can protect Alolan Vulpix, but it never protects Kanto Vulpix.

This rule is implemented in `backend/src/transform.py` and covered by unit tests.

## Dynamic Ranking Model

The SQLite `pokemon_dimension` table stores exact nullable ranks:

- `rank_gl`
- `rank_ul`
- `rank_ml`

Pokemon outside a league cutoff have `NULL` for that league. The API receives active cutoffs from the frontend and treats a Pokemon family as protected when any active league rank is within the selected top N.

## Backend API

For backend architecture and planned reuse boundaries, see [backend/README.md](backend/README.md).

Start from `backend/`:

```powershell
python -m pip install -r requirements.txt
python -m src.etl
uvicorn src.api.main:app --reload
```

Endpoints:

- `GET /health`
- `POST /trash-string`

Request:

```json
{
  "gl_top": 50,
  "ul_top": null,
  "ml_top": 40,
  "lang": "en",
  "max_length": null
}
```

Response:

```json
{
  "ids": [1, 3, 7],
  "query_string": "1,3,7&!shiny&!lucky&!shadow&!purified&!legendary&!mythical&!costume&!4*&!3*&!@special",
  "chunks": ["1,3,7&!shiny&..."],
  "mixed": [{ "pokedex_id": 38, "nome": "Ninetales", "protected_forms": ["alola"], "trash_forms": ["base"] }],
  "mixed_strings": [{ "label": "Base/Kanto", "pokedex_ids": [38], "chunks": ["!alola&!galar&!hisui&!paldea&38&!shiny&..."] }]
}
```

Safety rules:

- `ids` / `chunks` only contain Pokedex numbers where **no** form is protected. The in-game number search matches every form of that number, so a number such as 38 (Kanto Ninetales useless, Alolan Ninetales useful) is excluded from the main string and listed in `mixed`.
- `mixed_strings` are experimental region-scoped strings (e.g. `alola&26,52&...`). They only work if the in-game `alola`/`galar`/`hisui`/`paldea` search also returns regional forms. Check the result on screen before transferring.
- `lang` (`en` or `pt`) picks the search terms. In-game terms only work in the game's own language. The `pt` terms are **not verified in-game** (compiled from third-party lists).
- `compress` (default `false`) collapses runs of 3+ consecutive Pokedex numbers into ranges (`10-20`), cutting the string by about 63% with today's data (2,735 -> 1,014 characters) without changing which Pokemon are listed. The range syntax is **not verified in-game**, so it is opt-in: search `1-3` alone first and check it returns Pokemon #1 to #3.
- The safety suffix excludes shiny, lucky, shadow, purified, legendary, mythical, costume, favorite, background, dynamax and gigantamax (plus 4*, 3* and special moves). **A term the game does not recognize is ignored silently**, so a protected Pokemon would still match. Before relying on a term, search it alone (without `!`) and check that the list shows your Pokemon of that kind: `brilhante`, `sortudo`, `sombroso`, `purificado`, `lendário`, `mítico`, `traje`, `@especial`, `favorito`, `fundo`, `dinamax`, `gigamax`.
- `max_length` splits the output into self-contained chunks (each with the full safety suffix) in case the game truncates long searches. The game's real limit is not documented.

## Frontend

For frontend architecture and planned component/hook boundaries, see [frontend/README.md](frontend/README.md).

Start from `frontend/`:

```powershell
npm install
npm run dev
```

The frontend expects the API at `http://localhost:8000`. Override with:

```powershell
$env:NEXT_PUBLIC_API_BASE_URL="http://localhost:8000"
```

Open:

```text
http://localhost:3000
```

## Running Tests

```powershell
cd backend
python -m pytest
```
