# Webpage Scraper

Tools to fetch webpage HTML with bounded memory, strip it to readable text, and (optionally) pass that text to an LLM to extract structured information—originally aimed at Canadian government job listings (for example [Job Bank](https://www.jobbank.gc.ca/)).

## What’s in the repo

| File | Purpose |
|------|---------|
| `streamed_scraper.py` | Fetch HTML via **streaming** `requests` (caps download size), parse with **BeautifulSoup**, and return a short plain-text excerpt. Includes an async **Playwright** path for pages that need a real browser (JavaScript-heavy or sparse static HTML). |
| `job-scrapper.ipynb` | Example workflow: scrape a URL, preview the text, then call the **OpenAI API** with a fixed prompt to list software / web development jobs (remote-first) in markdown. |

## Features (scraper)

- **Streaming downloads** — reads the response in chunks (64 KiB) and stops after **800 KB** of HTML to avoid loading huge pages into memory.
- **Text cleanup** — removes `script`, `style`, `img`, `input`, and `noscript` from `body`, then flattens to lines; output is capped at **2,000 characters** for downstream prompts.
- **Dual fetch strategy** — fast HTTP first; the notebook pattern retries with Playwright when static HTML is too short (fewer than 300 characters) or the request fails.
- **Timeouts** — connect/read timeouts `(20s, 120s)` for `requests`; Playwright uses configurable wait and `networkidle` when possible.

## Requirements

- Python 3.10+ recommended (async notebook usage).
- Dependencies (install as needed):

```bash
pip install beautifulsoup4 requests playwright python-dotenv openai ipython jupyter
playwright install chromium
```

Set `OPENAI_API_KEY` in a `.env` file or your environment for the notebook.

## Usage

### Import the scraper

```python
from streamed_scraper import fetch_website_contents, fetch_website_contents_playwright

# Static / fast path (sync)
text = fetch_website_contents("https://example.com")

# Browser path (async) — e.g. in asyncio or a Jupyter cell with await
import asyncio
text = asyncio.run(fetch_website_contents_playwright("https://example.com", wait_seconds=8))
```

### Run the job-extraction notebook

1. Create a `.env` file in the project root with `OPENAI_API_KEY=...`, or export that variable in your shell (the notebook uses `python-dotenv`).
2. Open `job-scrapper.ipynb` in Jupyter and run the cells. The last cell calls `display_summary` with a Job Bank search URL; change the URL to target other pages.

The notebook’s system prompt restricts extraction to software engineering, software development, and web development roles, preferring remote listings.

## Notes and limitations

- The scraper is **not** a full-site crawler; it fetches **one URL** per call.
- Heavy client-rendered sites may need **Playwright**; some sites block automated browsers—respect their terms of use.
- Output length limits and chunk cap mean very large pages are only **partially** represented in the text passed to the model.
- Model behavior (models named in the notebook such as `gpt-4.1-mini`) depends on OpenAI’s API and your account; adjust model IDs and prompts in the notebook as needed.

## Sample Response

Job Bank
nail care technician
March 23, 2026
Forever Nail & Spa Ltd
Location
Calgary (AB)
Salary
						$21.75 to $23.00 hourly (to be negotiated)
Job Bank
Job number:
3535215
nail care technician - Save to favourites
Your favourites
To add a job posting to your favourites, you need a Job Bank account. Sign in or sign up now!
Sign in
Sign up for a Plus account
New
On site
Direct Apply
Posted on Job Bank
This job was posted directly by the employer on Job Bank.
Job Bank
accounting bookkeeper
March 23, 2026
BRILLIANT TRAVEL AGENCY, INC.
Location
Montréal (QC)
Salary
						$35.00 hourly
Job Bank
Job number:
3535214
accounting bookkeeper - Save to favourites
Your favourites
To add a job posting to your favourites, you need a Job Bank account. Sign in or sign up now!
Sign in
Sign up for a Plus account
New
On site
Direct Apply
Posted on Job Bank
This job was posted directly by the employer on Job Bank.
Job Bank
early childhood educator (ECE) assistant
March 23, 2026
Bee Yourself Childcare INC
Location
Langley (BC)
Salary
						$23.00 hourly
Job Bank
Job number:
3535210
early childhood educator (ECE) assistant - Save to favou



