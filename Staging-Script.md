# Staging script stage.py

In an ideal world, once the ledgers are separated, and the accts.py file is correctly configured, update ledgers with the 'stage' script using the following pattern - it's not exactly a "one step update", but of course "one step update" was never one step either if you wanted your ledgers to be correct and all transactions categorized:

| Step | Action                  | Description           |
|------|-------------------------|-----------------------|
| 1    | stage --last            | Get last update dates for each institutional account ledger |
| 2    | _download_              | Download files from last date to today from various web sites |
| 3    | stage --identify        | Make sure that the downloaded files will be extracted as expected |
| 4    | stage --extract         | Extract new transactions to the staging area; if there are no errors then go to Step 8 |
| 5    | _edit yaml files_       | Otherwise, edit the rules files if any new patterns can't be assigned |
| 6    | stage --extract -v      | Why are there still errors? Usually a balance failed somewhere, so edit rc files directly |
| 7    | stage --check -v        | Iterate steps 4-7 until check passes |
| 8    | stage --update --remove | No errors - now we actually update the ledgers! |
| 9    | stage --clean --remove  | Recommended: Cleans up yaml files and removes any temp files |
| 10   | stage --archive         | Recommended: Moves and renames the downloaded files to the archive folder |

Here are the step-by-step instructions:

* Open a shell, activate your python venv for bean-jmw (in this example, named 'beanenv'), and change directory to your root downloads directory:
    ```
    source .venvs/beanenv/bin/activate
    cd $FINROOT/downloads
    ```
* I usually define an alias at this point so I can just type 'stage' when I want to run the script:
    ```
    alias stage='python -m beanjmw.stage'
    ```

* The first thing to do is see when you last updated your ledgers (if you don't have any ledgers yet, you can skip this step)
    ```
    stage --last
    ```
    or if the alias isn't defined above, use
    ```
    python -m beanjmw.stage --last
    ```
    which will print the latest date in a specific ledger - presumably when it was last updated. From here on I will assume the alias is defined.
 
* Download files (ofx, csv, etc.) from your financial institutions into the $FINROOT/downloads directory (where $FINROOT is the path to where you keep your ledgers, e.g. /home/_username_/finances or something similar)

* Make sure that Beancount recognizes the files you downloaded - the identify step will show you which files and importers will be used in the 'extract' step. Note that the 'identify' step doesn't change any files yet.
    ```
    stage --identify
    ```

* If the files you downloaded look like they are recognized correctly, then extract downloaded files with:
    ```
    stage --extract
    ```
The 'extract' step rarely succeeds the first time (almost never for checking accounts, often succeeds for lightly-used brokerage accounts.)

* Probably you have to edit the yaml/_Account_.yaml files by hand at this point to update any new patterns that have been detected. Detailed instructions about these files are found on this [Wiki page](https://github.com/jmoonware/bean-jmw/wiki/Extraction-Script#the-yaml-rules-files).
* Run 'stage' with the --extract option again. If you are still seeing errors (like if a balance is off) then use the -v option to see exactly what the error is.
* Fix any errors, then when everything passes bean-check, run
    ```
    stage --update --remove
    ```
* That's it - your ledgers are all updated!
* Best to archive your downloaded files with 
    ```
    stage --archive
    ```
  * That way, you won't run the risk of re-importing these transactions again. Although the de-duplication SHOULD work fine with re-importing, if you hand-edit your release candidate ledgers to make balance checks work, you may run into issues (see below under troubleshooting)

# Troubleshooting bean-check failures

If you are failing somewhere, run
    ```
    stage --check -v
    ```
The -v option will print exactly what is failing in bean-check. Here are some of the most common failure modes:

* Mis-configured or missing accts.py file
  * Make sure accts.py is in the downloads directory
  * If you don't have an accts.py, use the example files ([example_accts.py](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example_accts.py) and [example_ledgers.py](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example_ledgers.py)), which need to be concatenated and renamed 'accts.py' in your downloads directory.
  * Make sure you have an importer for each account/file type encountered

* Importers not recognizing the downloaded files
  * Note that the generic csv importer requires downloaded file names to end with the last 4 digits of the account number (I might change this in the future, where the account number would be in the file itself so the name wouldn't matter. However, as a unique name must be provided upon download anyway, it seems easier to just provide the appended name rather than editing the downloaded file separately.) 

* Balance check failure
  * Beancount assumes the balance is computed at 12:00:00 AM (first thing) on the date indicated; however many (most?) institutions report balances at the download time. You see the problem - if there are, say, cleared transactions in the morning, and you do an afternoon download, Beancount will compute balances WITHOUT your morning transactions, which will fail.
  * Fortunately, it is usually easy to artificially move either the balance assertion or a small number of transactions by one day one way or the other
  * It's best practice not to move transaction dates. If you happen to download this date range again from your institution, de-duplication will fail (as bean-jmw uses exact date matching at the moment.) So better to move the date of the balance assertion and not the transactions if possible.
