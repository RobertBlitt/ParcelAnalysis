# n8n Cost Data Pipeline — Workflow Design

## Goal
Replace the slow Python pre-screener/extractor scripts from The Matrix project
with an automated n8n workflow that:
1. Ingests PDFs (cost reports, permits, bid documents)
2. Triages for relevance (is this a Hawaii IWS cost document?)
3. Extracts structured cost data
4. Normalizes costs to a common unit ($/system, $/gpd, etc.)
5. Loads into the Matrix cost model

---

## Workflow Architecture

### Workflow 1 — Ingest & Triage (Trigger → Pre-screen)

```
[Watch Folder / Webhook]
        ↓
[Read Binary File]
        ↓
[Extract Text — PDF Extract node or HTTP to Tika/pdfplumber]
        ↓
[AI Agent — Relevance Triage]
  System prompt: "You are screening cost documents for Hawaii IWS systems.
  Return JSON: { relevant: bool, doc_type: string, confidence: float, reason: string }
  doc_types: permit_application | bid_document | installed_cost_report |
             vendor_quote | engineering_estimate | unknown"
        ↓
[IF relevant == true]
  → Workflow 2 (Extraction)
[ELSE]
  → Move file to /rejected/, log reason
```

**Trigger options:**
- Local folder watch: use n8n's `Local File Trigger` node
- Drop zone: HTTP webhook + file upload form
- Google Drive / SharePoint watch for remote PDFs

---

### Workflow 2 — Structured Extraction

```
[Receive from Workflow 1 (text + metadata)]
        ↓
[AI Agent — Cost Extraction]
  System prompt: "Extract all cost data from this Hawaii IWS document.
  Return a JSON array of cost_records. Each record:
  {
    technology_type: string,    // e.g. 'drip_irrigation', 'mound', 'AWTS', 'cesspool_upgrade'
    cost_item: string,          // e.g. 'installation', 'permit', 'maintenance_annual', 'total'
    amount_usd: number,
    unit: string,               // 'per_system' | 'per_gpd' | 'per_sqft' | 'per_year'
    system_size_gpd: number | null,
    county: string | null,      // Honolulu | Hawaii | Maui | Kauai | null
    year: number | null,        // year of cost data
    source_confidence: string,  // 'quoted' | 'estimated' | 'bid' | 'actual'
    notes: string | null
  }"
        ↓
[Code node — Validate schema]
  Reject records missing technology_type, cost_item, or amount_usd
        ↓
[Workflow 3 (Normalize)]
```

---

### Workflow 3 — Normalize & Load

```
[Receive cost_records array]
        ↓
[Code node — Normalize]
  - Convert all costs to 2024 USD using ENR Construction Cost Index
  - Standardize technology names to Matrix taxonomy
  - Fill county = 'statewide' if null
  - Convert per_sqft → per_system using median system footprint lookup
        ↓
[Merge with source metadata]
  { source_file, doc_type, extraction_date, workflow_run_id }
        ↓
[Write to cost_model.json / PostgreSQL / Google Sheets]
        ↓
[HTTP Request — notify webhook or log to n8n execution log]
```

---

## Node-by-Node Implementation Notes

### PDF Text Extraction
n8n doesn't have a native PDF-to-text node. Options:
1. **n8n Community node `n8n-nodes-pdf`** — install via n8n UI (Settings → Community Nodes)
2. **HTTP Request to local Tika server** — most reliable for scanned PDFs
3. **Claude API directly** — send PDF as base64, Claude can read PDFs natively

Recommended: start with the community PDF node; fall back to Claude vision for
scanned/image PDFs.

### AI Agent Configuration (Claude)
In n8n, use the `AI Agent` node with:
- Provider: Anthropic
- Model: claude-sonnet-4-6 (best cost/quality balance for extraction)
- Temperature: 0 (deterministic extraction)
- Set API key in n8n credentials (Settings → Credentials → Anthropic API)

### Cost Normalization Reference
ENR Building Cost Index values to store in a Code node constant:
```javascript
const ENR_BCI = {
  2018: 5549, 2019: 5783, 2020: 5765, 2021: 6388,
  2022: 7277, 2023: 7635, 2024: 7890  // update annually
};
// Normalize: adjusted = raw * (ENR_BCI[2024] / ENR_BCI[source_year])
```

### Technology Name Taxonomy (Matrix-aligned)
```javascript
const TECH_MAP = {
  // normalize common aliases to canonical names
  'cesspool':           'cesspool',
  'septic':             'conventional_septic',
  'drip':               'drip_irrigation',
  'drip irrigation':    'drip_irrigation',
  'mound':              'mound_system',
  'AWTS':               'aerobic_treatment',
  'aerobic':            'aerobic_treatment',
  'lagoon':             'lagoon',
  'composting':         'composting_toilet',
};
```

---

## Data Output Schema

Final records loaded into cost model:

```json
{
  "record_id": "uuid",
  "source_file": "2023_Maui_IWS_Costs.pdf",
  "doc_type": "installed_cost_report",
  "technology_type": "drip_irrigation",
  "cost_item": "total_installed",
  "amount_usd_nominal": 28500,
  "amount_usd_2024": 30210,
  "unit": "per_system",
  "system_size_gpd": 400,
  "county": "Maui",
  "year_nominal": 2022,
  "source_confidence": "actual",
  "extraction_date": "2026-04-10",
  "workflow_run_id": "n8n-exec-12345",
  "notes": "Single family home, standard lot"
}
```

---

## Implementation Order

1. **Set up n8n credentials** — Anthropic API key in n8n Settings → Credentials
2. **Build Workflow 3 first** (normalize + load) — easiest, no AI needed, validates schema
3. **Build Workflow 2** (extraction) — wire AI agent, test with 3-5 sample PDFs manually
4. **Build Workflow 1** (ingest + triage) — add the watch folder trigger last
5. **Connect all three** using n8n's `Execute Workflow` node

## Sample PDFs to test with
- Hawaii DOH IWS permit applications (public records)
- County engineering estimates from capital improvement project reports
- Vendor quotes from IWS installers (if available)
