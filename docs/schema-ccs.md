# CCS Case Bank Schema

The adapter value for CCS case banks is `ccs` (`type` is `ccs`).
One SQLite file holds many Step 3-style clinical case simulations plus a shared
order catalogue.

## Folder layout

```
local-databases/
  my-ccs-bank/
    manifest.json            <- required
    icon.png                 <- optional, shown on the resource card
    ccs.db                   <- primary database (declared by manifest.primaryDb)
```

## Manifest

```json
{
  "manifestVersion": 1,
  "resourceId": "my-ccs-bank",
  "displayName": "My CCS Cases",
  "type": "ccs",
  "publisher": "Example",
  "adapter": "ccs",
  "version": "1",
  "packagedAt": "2026-01-01T00:00:00Z",
  "sizeBytes": 123456,
  "tags": ["USMLE Step 3", "CCS"],
  "primaryDb": "ccs.db",
  "description": "Imported CCS case bank.",
  "icon": "icon.png"
}
```

Required routing fields: `type:"ccs"`, `adapter:"ccs"`, `primaryDb`.

## Database

- SQLite 3, single file.
- `PRAGMA user_version = 1`.
- `Meta.format = "mingming-ccs"`.
- `Meta.schema_version = "1"`.
- `case_count` / `order_count` must match actual row counts.

### `Meta` — required

| Key | Required | Value |
|---|---|---|
| `schema_version` | yes | `"1"` |
| `format` | yes | `"mingming-ccs"` |
| `case_count` | yes | decimal count of `Cases` rows |
| `order_count` | yes | decimal count of `Orders` rows |
| `title` | no | bank title |
| `exam_case_ids` | no | JSON array of case ids (max 20), exam-run order |
| `exam_minutes` | no | JSON array of real-time minutes per case (`10` or `20`) |
| `created_at` | no | ISO timestamp |
| `generator` | no | packager id |

```sql
CREATE TABLE Meta (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
) WITHOUT ROWID;
```

### `Cases` — required

One row per case. Indexed columns are a read model derived from `payload_json`.

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT | Primary key; matches payload `id`. |
| `rank` | INTEGER | Unique, `> 0`; display/exam order. |
| `system` | TEXT | System label (from payload `sys`). |
| `location` | TEXT | Start location: `office` or `ed`. |
| `start_minutes` | INTEGER | Simulated start minutes from midnight (`>= 0`). |
| `duration_minutes` | INTEGER | Case end minute on simulated elapsed clock (`> 0`). |
| `patient_name` | TEXT | From payload `pt[0]`. |
| `patient_age_years` | INTEGER | From payload `pt[1]` (`>= 0`). |
| `patient_age_days` | INTEGER | Nullable; from payload `ageDays`. |
| `patient_sex` | TEXT | `M`, `F`, or `O`. |
| `diagnosis` | TEXT | Debrief diagnosis (not exposed in case lists). |
| `vignette` | TEXT | Case vignette. |
| `search_text` | TEXT | Derived search text (must not leak diagnosis/dxk). |
| `payload_json` | TEXT | Canonical case object (JSON). |

```sql
CREATE TABLE Cases (
  id                TEXT PRIMARY KEY,
  rank              INTEGER NOT NULL UNIQUE CHECK (rank > 0),
  system            TEXT NOT NULL,
  location          TEXT NOT NULL CHECK (location IN ('office', 'ed')),
  start_minutes     INTEGER NOT NULL DEFAULT 480 CHECK (start_minutes >= 0),
  duration_minutes  INTEGER NOT NULL CHECK (duration_minutes > 0),
  patient_name      TEXT NOT NULL,
  patient_age_years INTEGER NOT NULL CHECK (patient_age_years >= 0),
  patient_age_days  INTEGER CHECK (patient_age_days IS NULL OR patient_age_days >= 0),
  patient_sex       TEXT NOT NULL CHECK (patient_sex IN ('M', 'F', 'O')),
  diagnosis         TEXT NOT NULL,
  vignette          TEXT NOT NULL,
  search_text       TEXT NOT NULL,
  payload_json      TEXT NOT NULL CHECK (json_valid(payload_json))
);
CREATE INDEX idx_cases_rank ON Cases(rank);
CREATE INDEX idx_cases_system ON Cases(system);
CREATE INDEX idx_cases_location ON Cases(location);
```

### `Orders` — required

Shared order catalogue used by cases.

| Column | Type | Notes |
|---|---|---|
| `id` | TEXT | Primary key. |
| `category` | TEXT | `L` Lab, `I` Diagnostic, `P` Procedure, `M` Therapy, `C` Consult, `N` Nursing, `X` Counseling, `F` Disposition. |
| `name` | TEXT | Display name. |
| `aliases` | TEXT | Search aliases. |
| `delay_minutes` | INTEGER | Result/availability delay (`>= 0`). |
| `is_iv` | INTEGER | `0` or `1`. |
| `is_invasive` | INTEGER | `0` or `1`. |
| `default_result` | TEXT | Default result text. |
| `payload_json` | TEXT | Canonical order object (JSON). |

```sql
CREATE TABLE Orders (
  id             TEXT PRIMARY KEY,
  category       TEXT NOT NULL CHECK (category IN ('L','I','P','M','C','N','X','F')),
  name           TEXT NOT NULL,
  aliases        TEXT NOT NULL,
  delay_minutes  INTEGER NOT NULL CHECK (delay_minutes >= 0),
  is_iv          INTEGER NOT NULL CHECK (is_iv IN (0, 1)),
  is_invasive    INTEGER NOT NULL CHECK (is_invasive IN (0, 1)),
  default_result TEXT NOT NULL,
  payload_json   TEXT NOT NULL CHECK (json_valid(payload_json))
);
CREATE INDEX idx_orders_category ON Orders(category);
CREATE INDEX idx_orders_name ON Orders(name);
```

### `CasesFts` — optional

FTS5 index over case search text (packager-generated). Adapter falls back to
`LIKE` when absent.

```sql
CREATE VIRTUAL TABLE CasesFts USING fts5(
  case_id UNINDEXED,
  search_text,
  tokenize = 'unicode61 remove_diacritics 2'
);
```

## Case payload (`payload_json`)

Required fields: `id`, `rank`, `sys`, `loc`, `st`, `pt`, `vig`, `v`, `hx`, `px`,
`r`, `k`, `pe`, `x`, `ok`, `bad`, `ev`, `end`, `dx`, `dxk`, `tp`.

Common optional fields: `dest`, `unsafe`, `reassessment`, `responseEvent`,
`responseCore`, `clinicalReview`, `hintSteps`, `pxAfter`, `seq`, `resultBefore`,
`serialTests`, `monitoringRules`, `repeatRules`, `repeatPenalties`,
`combinationRules`, `expectedRoutes`, `stopRules`, `stopOrderMap`, `initialMeds`,
`dischargeAfter`, `pef`, `vx`, `ageDays`, `focused`, `modelNote`, `expanded`,
`clinicalSources`, `clinicalReviewed`, `furtherReading`, `followupTeaching`,
`responseTeaching`, `caseCoverage`, `contentVersion`, `auditVersion`.

Notes:
- `pt` is `[name, ageYears, sex, ...]` where `sex` is `M`/`F`/`O`.
- `loc` start location is `office` or `ed`.
- `v` initial vitals has 5 strings; event vitals may have 4 or 5.
- `dest` may be omitted/null; `unsafe` may be omitted/empty.
- Result variants may be plain strings or objects with `x` plus condition keys.
- Order groups may include alternatives with `|` (`cta|chest_ct`).
- `vs`, `pef`, and `home_*` are engine literals (not required Orders rows).

## Order payload (`payload_json`)

Required: `id`, `c`, `n`, `al`, `d`, `iv`, `inv`, `def`.
Optional: `equivalents`, `administration`.

## Privacy / debrief boundary

Case-list/search responses must not expose diagnosis, dxk, scoring/rule fields,
or `payload_json`. Full payload is loaded only for the case being run.
`search_text` must not leak diagnosis keywords.
