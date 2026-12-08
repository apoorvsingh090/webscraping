# webscraping — two early scraper notebooks (2020)

First scraping experiments (requests + BeautifulSoup + lxml):

| Notebook | Target | Output |
|---|---|---|
| `9gag_imgscraper.ipynb` | 9GAG India feed page — extracts the embedded JSON payload and downloads meme images | image list in memory |
| `Fighterrecordwebscraper.ipynb` | Wikipedia fighter-records table | `Fighter_record.csv` |

## Run

Open in Colab (badge in the fighter notebook) or install
`requests beautifulsoup4 lxml pandas pillow` and run top to bottom.
**Check each site's Terms of Service and robots policy before re-running**
— page markup from 2020 will have drifted, and scraping at scale against
ToS is not fine. Scraped data is git-ignored here on purpose.

Modern, responsible successor: [india-law-radar](https://github.com/apoorvsingh090/india-law-radar)
(source-verifiable document monitoring with polite polling + validators).

MIT licensed (notebook code; scraped content belongs to its sources).
