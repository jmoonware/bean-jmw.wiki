## About accts.py

The file accts.py (which should be edited to suit your needs) contains two main things:

* A Python list called CONFIG which is a list of importers ([Example](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example_accts.py))
* A Python dict of 'account':'name' pairs, where account is the string account (e.g. Assets:US:BofA:Checking) and the name is the string name prefix (e.g. bofa_checking) where the transactions for this account live ([Example](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example_ledgers.py))

The contents of these two example files should be concatenated and added as 'accts.py' in the downloads directory. Edit the actual names/values to reflect the use case, of course.


## One big ledger or account-specific sub-ledgers?

Beancount is written to most easily work with a single big ledger file. 

This project (bean-jmw) uses account-specific sub ledgers.