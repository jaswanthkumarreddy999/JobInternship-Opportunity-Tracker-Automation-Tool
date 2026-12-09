# Job & Internship Opportunity Tracker

A Python automation tool that checks company career portals for new job and internship postings, filters them by your keywords and locations, and emails you only the openings you haven't seen yet.

## Features

- **Pluggable scrapers:** each career site is a class in `scrapers/` that extends `JobScraper`; new scrapers are discovered automatically.
- **Google Careers scraper** built with Playwright (handles JavaScript-rendered pages).
- **Keyword and location filters** configured through environment variables.
- **No duplicate alerts:** jobs already emailed are remembered in `sent_jobs.json`.
- **Email notifications** through Gmail SMTP using an App Password.

## Tech stack

Python 3.10 · Playwright · python-dotenv · smtplib

## Setup

```bash
pip install playwright python-dotenv
playwright install chromium
cp .env.example .env   # then fill in your own values
python core.py
```

`.env` settings:

| Variable | Example | Purpose |
|---|---|---|
| `EMAIL_USER` | you@gmail.com | Gmail account that sends the alerts |
| `EMAIL_PASS` | 16-character App Password | Create one at Google Account → Security → App passwords (needs 2-Step Verification) |
| `KEYWORDS` | python,developer,intern | Comma-separated job title keywords |
| `LOCATIONS` | india,hyderabad | Comma-separated locations |

> `.env` holds your credentials and is ignored by git – never commit it.

## Adding a career site

1. Create `scrapers/<site>.py` with a class that extends `JobScraper` and implements `scrape()`, returning a list of jobs with `title`, `location` and `link`.
2. Run `python core.py` – the new scraper is picked up automatically.

If job links in emails are incomplete, make sure the scraper prefixes relative links with the site's base URL.

## Contributors

- [jaswanthkumarreddy999](https://github.com/jaswanthkumarreddy999)
- [arifshaik11](https://github.com/arifshaik11)
