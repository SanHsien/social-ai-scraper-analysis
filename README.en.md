English | [中文版](README.md)

# Multi-Platform Social AI Scraper & Viral Topic Analysis Pipeline

Inspired by the Threads discussion (Source: `https://www.threads.com/share/_jV5NQ2xs/`, by `@aistart_up`).

Core Objective: **"Not limited to X, expanded across all mainstream social platforms including Threads, Instagram, Facebook, YouTube, and Reddit; supporting both targeted account monitoring and broad trending discovery across platforms to identify top-performing viral themes, hook styles, and actionable imitation guides."**

**`postlens`** turns social post data into engagement scores, topic and hook-style reports (offline, zero dependencies). Data can come from official APIs, platform data exports, or the collectors in `scrapers/` (technical details in [section 3](#3-core-scraping-tools)).

---

## 1. Architecture

```
       ┌─────────────────────────────────────────────────────────┐
       │ Dual Operational Modes:                                 │
       │  A. Monitored Accounts (targets.json: X, Threads, YT...)│
       │  B. Broad Trending Discovery (Query / Topic / Hashtags) │
       └────────────────────────────┬────────────────────────────┘
                                    │
                                    ▼ Collection layer (scrapers/, see section 3)
                             【Scrapling】
                                    │  - Headless browser collection
                                    │  - Adaptive Locators (self-healing DOM element selectors)
                                    ▼
                             【Agent Reach】
                                    │  - Zero-API-cost social data gateway (X / Reddit / YouTube / Threads)
                                    │  - Integrates local sessions, RSS feeds, and multi-route fallback
                                    ▼
                            【ScrapeGraphAI】
                                    │  - Prompt-based scraping (semantic graph extraction)
                                    │  - Supports local Ollama (Llama 3, Qwen 2.5) or cloud LLMs
                                    ▼
    [Cross-Platform Viral Topic Analyzer & Reporting Engine (analyzer.py / postlens)]
       │  - Platform-weighted scoring (X/Threads: Likes+RT*2.5+Rep*1.5 | YT: Views+Likes+Comments | Reddit: Upvotes+Comments)
       │  - Filter top 10%–20% viral posts and extract: Category, Hook Style, Viral Factors, Imitation Guide
       ▼
[Output: results.json & viral_insights.csv / postlens Markdown Report]
```

---

## 2. Supported Platforms & Scraping Modes

### Supported Platforms
| Platform Code | Platform Name | Supported Modes | Core Metrics |
|---|---|---|---|
| `x` | X (formerly Twitter) | Accounts / Trending Search | Likes, Retweets, Replies, Views |
| `threads` | Instagram Threads | Accounts / Trending Search | Likes, Reposts, Replies |
| `instagram` | Instagram (IG) | Profiles / Explore Hashtags | Likes, Comments, Shares |
| `facebook` | Facebook (FB) | Public Pages / Group Topics | Likes/Reactions, Shares, Comments |
| `youtube` | YouTube | Channels / Trending Keywords | Views, Likes, Comments, Transcripts |
| `reddit` | Reddit | Subreddits / Global Trending | Upvotes, Comments, Shares |

### Operational Modes
1. **Target Account Monitoring (`--mode accounts`)**:
   Monitors a curated list of top creators across platforms specified in `targets.example.json`.
2. **Broad Trending Discovery (`--mode trending`)**:
   Not restricted to specific accounts. Searches broadly across platforms for any keyword, topic, or hashtag (e.g. "AI Tools", "Solopreneurship", "Automation") to discover breakthrough viral content.

---

## 3. Core Scraping Tools

> ⚠️ **Usage risk**: Collecting data from a platform with scrapers may violate that platform's terms of service; the account or IP doing the collecting may be rate-limited, blocked, or banned. Users judge and bear that risk themselves. Where an official API or a platform data export is available, prefer it and hand the result to `postlens`.

### 1. Scrapling
- **Role**: High-resilience, adaptive Python web scraping framework.
- **Key Features**:
  - **StealthyFetcher**: Built-in browser fingerprint spoofing to bypass modern anti-bot protections (Cloudflare Turnstile, AWS WAF).
  - **Adaptive Locators (`adaptive=True`)**: Stores element fingerprints to relocate elements dynamically when layouts change.
  - **Resource Blocking**: Speeds up scraping 3–5x with `block_ads=True` and `disable_resources=True`.

### 2. Agent Reach (`agent-reach`)
- **Role**: Unified social data gateway for AI coding agents (Claude Code, Cursor, Windsurf, etc.).
- **Key Features**:
  - **Zero Official API Cost**: Combines local authenticated cookies (`browser-cookie3`), RSS feeds, and lightweight crawlers.
  - **Cross-Platform**: Covers X (Twitter), Reddit, YouTube transcripts, GitHub, and more.

### 3. ScrapeGraphAI
- **Role**: LLM-driven knowledge graph scraper ("Scrape by asking").
- **Key Features**:
  - **Declarative Extraction**: Provide a natural language prompt (e.g. *"Extract all post texts, likes, retweets, and categorize the topics"*).
  - **Local Privacy**: Runs with local Ollama models (Llama 3, Qwen 2.5) for free, private extraction.

---

## 4. Directory Structure

```
social-ai-scraper-analysis/
├── scrapers/                     # Web scraper modules
│   ├── __init__.py
│   ├── multi_platform_scraper.py # Multi-platform orchestrator (X, Threads, IG, FB, YT, Reddit)
│   ├── scrapling_scraper.py      # Scrapling StealthyFetcher & adaptive parser
│   ├── agent_reach_scraper.py    # Agent Reach zero-API social interface
│   └── scrapegraph_analyzer.py   # ScrapeGraphAI declarative extraction
├── analyzer.py                   # Scoring, hook classification & viral analysis
├── workflow_example.py           # End-to-end executable pipeline
├── targets.example.json          # Multi-platform accounts & search queries
├── requirements.txt              # Scraping and AI dependencies
├── postlens/                     # Zero-dependency local reporting engine
│   ├── __init__.py
│   ├── analysis.py               # Statistics, grouping, percentile calculations
│   ├── loaders.py                # CSV, JSON, X Archive loaders
│   └── report.py                 # Markdown report generator
├── examples/                     # Sample datasets
├── tests/                        # Test suite (including multi-platform tests)
└── README.md
```

---

## 5. Installation

```bash
# Install Python dependencies
pip install -r requirements.txt

# Install Scrapling stealth browser binaries
scrapling install

# Install Playwright drivers
playwright install
```

---

## 6. Usage

### Mode A: Broad Trending Discovery
Search across social platforms for viral content around any keyword or topic:
```bash
# Search across all platforms for "Solopreneurship"
python workflow_example.py --mode trending --platforms all --query "Solopreneurship"

# Search specific platforms for "AI Tools"
python workflow_example.py --mode trending --platforms threads,youtube,reddit --query "AI Tools"
```

### Mode B: Monitored Accounts Mode
Scrape specified target creators from `targets.example.json`:
```bash
# Scrape all configured platforms
python workflow_example.py --mode accounts --platforms all

# Scrape specific platforms
python workflow_example.py --mode accounts --platforms x,threads --max-posts 5
```

### Mode C: Offline Dataset Analysis (`postlens`)
If you have an exported CSV, JSON, or X account archive (`tweets.js`), analyze it offline with zero external dependencies:
```bash
python -m postlens analyze examples/sample_posts.csv --rules rules.example.json --out out
```

---

## 7. Testing & Quality Verification

Run the test suite and dev checks:
```bash
python -m unittest discover -s tests -v
python tools/check_links.py
python workflow_example.py --mode accounts --platforms all
python workflow_example.py --mode trending --query "AI"
```

Windows check:
```powershell
pwsh -File tools/dev_check.ps1
```

---

## 8. Project Governance & Agent Rules

- **Core Mission & Developer Authority**: This repository is dedicated to public web scraping across multiple social platforms, anti-bot bypass mechanisms, and automated viral topic extraction.
- **No Rewriting the Project Purpose Without Consent**: See [AGENTS.md](AGENTS.md). No AI Agent may rewrite, downgrade, or narrow the project's core positioning and goals without the developer's explicit consent.

---

## 9. License

[MIT](LICENSE)

### Position on AI training

This project is MIT-licensed, and anyone may use it under that license. What follows is the author's wish, not a license condition.

AI companies that train on public knowledge should give the public fair access to the results. I object to training on public work while restricting legitimate public research, or offering the most capable models only to a select few. I ask companies that do this not to train on this project, or to change their practices first.

Inspired by [MITNC 1.1](https://github.com/the-shop/mitnc). This project does not use that license.
