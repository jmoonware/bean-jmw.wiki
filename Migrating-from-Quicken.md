Here is the basic outline of steps:

* Export Quicken accounts in QIF format, including transactions and security lists (prices, etc. don't need to be included) to the downloads directory
* Hand-edit each QIF file to include a couple header lines identfying the account for the Beancount importer (examples can be found in the QIF files in the tests directory.)
* Make sure you have a properly configured accts.py file in the same downloads directory as the QIF file(s)
  * I keep separate ledgers, so only have one QIF importer uncommented at a time in the accts.py file
* Import QIF file using 
  ```
  python -m beanjmw.bci extract
  ```
Note that output goes to stdout, so redirect to a file name of your choice. Until you have all your yaml rules in order, the contents of this file are basically not that useful (and will most likely fail bean-check.)

* Hand-edit resulting yaml rules (in the 'yaml' subdirectory) to map Quicken 'categories' to beancount Accounts.
* Iterate with 'extract' until satisfied with the account assignments 
* Run bean-check and clean up transactions (probably with a combination of cost-basis info from your brokerage and hand-editing)
* Run and enjoy reports from your new beancount ledger!