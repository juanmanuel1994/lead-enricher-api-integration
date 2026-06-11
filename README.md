# Lead Enricher

A Python script that takes a CSV list of sales leads and enriches it with validated emails, inferred company names, Hunter.io company data, and Clearbit logo availability — then exports clean CSV and Excel files ready for your CRM or outreach tool.

---

## What it does

| Step | What happens |
|------|-------------|
| **1. Load** | Reads any CSV with at least an `email` column |
| **2. Clean** | Normalises names (title-case), strips phone noise, lowercases emails |
| **3. Validate emails** | Regex check — marks each lead `email_valid: True/False` |
| **4. Extract domain** | Splits the domain from every email address |
| **5. Infer company** | Checks a built-in map of 40+ known tech domains; falls back to domain stem |
| **6. Clearbit Logo API** | Public, no key needed — checks logo availability and builds the URL |
| **7. Hunter.io (optional)** | Free-tier `/domain-search` — adds organization, country, LinkedIn, Twitter, employee count |
| **8. Enrichment score** | 0–100 quality score per lead based on filled fields |
| **9. Export** | Writes `enriched_leads.csv` and `enriched_leads.xlsx` (auto-sized columns, frozen header) |

---

## Output columns

| Column | Description |
|--------|-------------|
| `first_name` | Cleaned, title-cased first name |
| `last_name` | Cleaned, title-cased last name |
| `email` | Normalised (lowercase) email |
| `email_valid` | `True` / `False` — passed regex validation |
| `domain` | Domain extracted from email |
| `company` | Best available company name (Hunter > known-domain map > domain stem) |
| `phone` | Cleaned phone number |
| `title` | Normalised job title |
| `logo_url` | Clearbit logo URL for the domain |
| `logo_available` | `True` if Clearbit has a logo for this domain |
| `hunter_organization` | Company name from Hunter.io |
| `hunter_country` | Country from Hunter.io |
| `hunter_linkedin` | LinkedIn URL from Hunter.io |
| `hunter_twitter` | Twitter handle from Hunter.io |
| `hunter_employee_count` | Employee range from Hunter.io |
| `hunter_emails_found` | Number of emails Hunter found for the domain |
| `enrichment_score` | 0–100 data quality score |

---

## Requirements

- Python 3.9+
- pip packages: `pandas`, `requests`, `openpyxl`

Install everything at once:

```bash
pip install pandas requests openpyxl
```

---

## Quick start

### 1. Basic run (no API key needed)

```bash
python lead_enricher.py sample_leads.csv
```

Validates emails, infers companies from the built-in domain map, checks Clearbit logos, exports both output files.

### 2. With Hunter.io free-tier key

Sign up at [hunter.io](https://hunter.io) — the free plan gives 25 searches/month.

```bash
python lead_enricher.py your_leads.csv --hunter-key YOUR_API_KEY_HERE
```

### 3. Custom output location

```bash
python lead_enricher.py leads.csv --output-dir ./results --output-name my_enriched_leads
```

---

## Input CSV format

The only required column is `email`. All other columns are optional and will be cleaned if present.

```csv
first_name,last_name,email,company,phone,title
John,Doe,john.doe@google.com,,,
Jane,Smith,jane@microsoft.com,,+1-555-0100,Sales Director
```

Extra columns in your CSV are preserved in the output as-is.

---

## API limits

| API | Free plan | Rate limit handled? |
|-----|-----------|---------------------|
| Clearbit Logo | Unlimited (public) | HEAD requests, no key needed |
| Hunter.io | 25 searches/month | 7-second delay between requests |

The script caches results per unique domain — 100 leads sharing 10 domains = 10 API calls, not 100.

---

## Command-line reference

```
usage: lead_enricher.py [-h] [--hunter-key API_KEY] [--output-dir DIR] [--output-name NAME] [input_csv]

positional arguments:
  input_csv             Path to the input CSV file. (default: sample_leads.csv)

options:
  --hunter-key API_KEY  Hunter.io API key (free tier). Leave empty to skip.
  --output-dir DIR      Directory where output files are saved. (default: .)
  --output-name NAME    Base name for output files (no extension). (default: enriched_leads)
```

---

## Project structure

```
.
├── lead_enricher.py          # Main script
├── sample_leads.csv          # Example input with 15 test leads
├── enriched_leads.csv        # Generated output (after first run)
├── enriched_leads.xlsx       # Generated output (after first run)
└── lead_enricher_README.md   # This file
```

---

## Enrichment score breakdown

| Field present | Points |
|---------------|--------|
| Valid email | 30 |
| Company name | 20 |
| Phone number | 15 |
| First name | 10 |
| Last name | 10 |
| Job title | 10 |
| Logo available | 5 |
| **Total** | **100** |
