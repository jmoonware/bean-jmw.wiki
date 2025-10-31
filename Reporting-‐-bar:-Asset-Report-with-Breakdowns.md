### bar.py

The script 'bar.py' is used to break down assets by sector, underlying holdings, account, etc.

The main report gives a text-format set of tables that break down the asset list (as best it can figure) as:

* By institution (amount of each security held at each institution, e.g. Vanguard, Etrade, etc.)
* By Class (Stocks, Bonds, Cash, Real Estate)
* By Security (sums across all accounts and institutions)
* A Grand Total with estimates of yearly dividends, fees, and examples of safe withdrawal rates
* By Sector (Technology, Healthcare, etc.)
* By Instrument (each individual equity holding across all accounts and institutions.)

I have found the last one to be particularly eye-opening (most portfolios, despite attempts to "diversify", end up holding a lot of the FAANG companies in the top 10-20%.) Also the sheer number of different underlying stocks is pretty ridiculous (which is why the list cuts off at the top 75% of holdings - this is adjustable BTW.)

Another eye-opener can be fees (for mutual funds, it attempts to find sales loads, deferred loads, and ongoing expense ratios.) And you can provide a command line percentage for an advisor fee for 'assets under management' (yet another eye-opener if you use a financial advisor.)

It needs a list of assets as input. The asset list can be generated from the output of the [bcr](https://github.com/jmoonware/bean-jmw/wiki/Reporting-%E2%80%90-bcr:-Cash-Flow,-Balance-Sheet) script. 

In the example.sh script, the report is generated in two steps (assuming a report date of 2025-10-31): 'bcr' generates the asset list (Assets.tsv) and 'bar' does the breakdown:

```
python -m beanjmw.bcr -f ../example.bc -t Assets -np -ed 2024-12-31  > Assets.tsv
python -m beanjmw.bar -f Assets.tsv > Assets_Report_2025-10-31.txt
```
#### How it works

The script reaches out to various sources (yfinance, Zacks, etc.) to attempt to find the sector and holding breakdown of the securities in the asset list. Since some of this comes from scraping web sites, it is somewhat fragile and has broken a couple times on me already. Eventually I hope this will become more robust, but for now it is what it is. I tried fooling with ChatGPT, etc., but as of this writing (late 2025) I mostly just get hallucinations or useless generic information.

The script generates a 'yaml' sub-directory with cached information about each security. That makes running 'bar' slow the first time if you have a lot of different holdings (and I internally rate-limit the queries to the sites scraped to avoid getting blocked, which has happened to me a couple times.) Right now the cache yaml files don't explicitly expire, so if you want the information to be exactly up-to-date delete the appropriate yaml file so it is regenerated (it's probably not necessary to do this very often, as holdings breakdowns don't change that much over time necessarily.) Actual symbol quotes (although listed at yaml file generation time) are taken fresh if more than a day old. (Note: At some point I need to have an option where I trace where all this information comes from.)

Most of the scraping work is done in [dissect.py](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/dissect.py) Sometimes, the script fails to find the sector or holdings information needed - so there is a mechanism to hand-enter these in auxiliary '_holdings.csv' and '_sectors.csv' in the corresponding yaml directory for each security. 

#### Example output

In the example.sh output, the commands given above produce a text file 'Assets_Report_2025-10-31.txt' that looks like:

[Assets_Report_2025-10-29.txt](https://github.com/user-attachments/files/23266424/Assets_Report_2025-10-29.txt)

this is generated from the list of assets Assets.tsv generated from the bcr script:

[Assets.tsv](https://github.com/user-attachments/files/23266554/Assets.tsv)

The report imports well into a spreadsheet where you can use the plotting tool of your choice (even [pie charts](https://theconversation.com/heres-why-you-should-almost-never-use-a-pie-chart-for-your-data-214576) if so inclined.)


