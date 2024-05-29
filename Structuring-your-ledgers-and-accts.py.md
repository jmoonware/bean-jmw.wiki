## About accts.py

The file accts.py (which should be edited to suit your needs) contains two main things:

* A Python list called CONFIG which is a list of importers
* A Python dict of 'account':'name' pairs, where account is the string account (e.g. Assets:US:BofA:Checking) and the name is the string name prefix (e.g. bofa_checking) where the transactions for this account live 

## One big ledger or account-specific sub-ledgers?

Beancount is written to most easily work with a single big ledger file. 

This project (bean-jmw) uses account-specific sub ledgers.