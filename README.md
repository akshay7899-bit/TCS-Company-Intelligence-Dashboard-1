# TCS Company Intelligence Dashboard

A student project prototype for exploring Tata Consultancy Services (TCS) company information, leadership records, and selected company-network information.

## Dashboard preview

The screenshots below are captured from the project's local dashboard. They are stored in the repository under `screenshots/` and use relative paths so GitHub can display them automatically.

### Full dashboard

![TCS Company Intelligence Dashboard](screenshots/dashboard-overview.png)

### Leadership intelligence

![Leadership search, category filters, and people table](screenshots/leadership-section.png)

### Company network

![Company network section](screenshots/company-network.png)

## Features

- Company overview with founding year, headquarters, industry, and parent group.
- Key company figures section.
- Leadership table with text search and category filtering.
- Leadership category chart.
- Company network section covering parent-company information, selected acquisitions, and subsidiaries.
- Source links and methodology notes.
- CSV/JSON seed data and a SQLite database.

## Project structure

```text
TCS_Company_Intelligence_Project/
├── dashboard/
│   └── index.html                 # Standalone dashboard
├── data/
│   ├── company_profile.json       # Company profile data
│   ├── leadership.csv             # Leadership data in CSV format
│   ├── leadership.json            # Leadership data in JSON format
│   └── tcs.db                     # SQLite database
├── docs/
│   └── Methodology_and_Checklist.md
├── screenshots/
│   ├── dashboard-overview.png     # Full dashboard screenshot
│   ├── leadership-section.png     # Leadership section screenshot
│   └── company-network.png        # Company network screenshot
├── sql/
│   └── schema.sql                 # Database schema and sample queries
├── src/
│   ├── build_dashboard.py         # Builds/updates dashboard data
│   ├── load_db.py                 # Loads data into SQLite
│   └── scrape_tcs.py              # Demonstrative TCS scraper
└── README.md
```

## Run the dashboard

No web framework or build process is required. Open `dashboard/index.html` in a browser.

## Run the Python scripts

1. Install Python 3.9 or later.
2. Install the scraper dependencies:

   ```bash
   pip install requests beautifulsoup4
   ```

3. From the project root, run the scraper:

   ```bash
   python src/scrape_tcs.py
   ```

4. Load the leadership data into SQLite:

   ```bash
   python src/load_db.py
   ```

5. Rebuild/update the dashboard after changing the data files:

   ```bash
   python src/build_dashboard.py
   ```

## Screenshots and GitHub

Keep the `screenshots/` directory in the repository when pushing to GitHub. The image references in this README are relative paths, so they will render on the GitHub repository page without needing external image-hosting links.

To publish the project:

```bash
git init
git add .
git commit -m "Add TCS company intelligence dashboard project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the example GitHub URL with your own repository URL.

## Sources

- [TCS – Who We Are](https://www.tcs.com/who-we-are)
- [TCS – Leadership](https://www.tcs.com/who-we-are/leadership)
- [TCS – Corporate Governance](https://www.tcs.com/investor-relations/corporate-governance)
- [TCS – Investor Relations](https://www.tcs.com/investor-relations)

## Project status and verification notes

This is a working project prototype, not a claim that all company information has been independently verified or that the dashboard is deployed. The dashboard and SQLite loading scripts were executed in the preparation environment; the database output contained 39 leadership records across seven categories. The scraper has not been independently validated against the current TCS website, and the dashboard has not been deployed.

Before using this project as a final submission:

- Check that scraping is permitted by the target website's `robots.txt` and terms.
- Recheck names, roles, company figures, acquisition details, subsidiaries, and source dates against official sources.
- Add a source URL and a `last_verified` date for each record where possible.
- Validate and deduplicate the dataset, and flag missing information.
- Test the search/filter controls, links, responsive layout, and accessibility.
- Update screenshots after any dashboard changes.
- Add your actual GitHub repository and deployed website URLs to your final report.

## Disclaimer

This is an educational research prototype. Information may change and should be verified from the linked official sources before being relied upon.
