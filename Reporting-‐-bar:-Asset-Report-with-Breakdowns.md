### bar.py

The script 'bar.py' is used to break down assets by sector, underlying holdings, account, etc.

It needs a list of assets as input. The asset list can be generated from the output of the [bcr](https://github.com/jmoonware/bean-jmw/wiki/Reporting-%E2%80%90-bcr:-Cash-Flow,-Balance-Sheet) script. 

In the example.sh script, this works in two steps (assuming a report date of 2025-10-31) 'bcr' generates the asset list (Assets.tsv) and bar does the breakdown:

```
python -m beanjmw.bcr -f ../example.bc -t Assets -np -ed 2024-12-31  > Assets.tsv
python -m beanjmw.bar -f ../example.bc -f Assets.tsv > Assets_Report_2025-10-31.txt
```
#### How it works

The script reaches out to various sources (yfinance, Zacks, etc.) to attempt to find the sector and holding breakdown of the securities in the asset list. Since some of this comes from scraping web sites, it is somewhat fragile and has broken a couple times on me already. Eventually I hope this will become more robust, but for now it is what it is. I tried fooling with ChatGPT, etc., but as of this writing (late 2025) I mostly just get hallucinations or useless generic information.

The script generates a 'yaml' sub-directory with cached information about each security. That makes running 'bar' slow the first time if you have a lot of different holdings. Right now the cache files don't explicitly expire, so if you want the information to be exactly up-to-date delete the appropriate yaml file so it is regenerated (it's probably not necessary to do this very often, as holdings breakdowns don't change that much over time necessarily.)

Most of the scraping work is done in [dissect.py](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/dissect.py) Sometimes, the script fails to find the sector or holdings information needed - so there is a mechanism to hand-enter these in auxiliary '_holdings.csv' and '_sectors.csv' in the corresponding yaml directory for each security. 

#### Example output

In the example.sh output, the commands given above produce a text file 'Assets_Report_2025-10-31.txt' that looks like:

[Assets_Report_2025-10-29.txt](https://github.com/user-attachments/files/23266424/Assets_Report_2025-10-29.txt)

It imports well into a spreadsheet where you can use the plotting tool of your choice (even [pie charts](https://theconversation.com/heres-why-you-should-almost-never-use-a-pie-chart-for-your-data-214576) if so inclined.)

