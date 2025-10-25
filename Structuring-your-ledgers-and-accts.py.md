In order for the stage.py (and the bci.py) scripts to function correctly, a correctly structured 'accts.py' file must exist in the folder where the scripts are being executed. This needs to be done before anything sensible will be produced. 

#### About accts.py

The file accts.py (which should be edited to suit your needs) contains two main things:

* A Python list called CONFIG which is a list of importers ([Example](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example_accts.py))
* A Python dict named 'ledgersbyacct'. This contains a set of 'account':'name' pairs, where account is the string account (e.g. Assets:US:BofA:Checking) and the name is the string name prefix (e.g. bofa_checking) where the transactions for this account live ([Example](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example_ledgers.py))

The contents of these two example files should be concatenated and added as 'accts.py' in the downloads directory. Edit the actual names/values to reflect the use case, of course.

There could also be some column mappings for any of the generic csv interpreters.

See the [example script](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example.sh) for how this can be done the first time. 

#### One big ledger or account-specific sub-ledgers?

Beancount is written to most easily work with a single big ledger file. 

The [stage](https://github.com/jmoonware/bean-jmw/wiki/Staging-Script) script, which is how I recommend day-to-day use of the bean-jmw project, uses account-specific sub ledgers. I use the convention that there is a 'master' ledger file (called, unimaginatively 'master.bc') that merely includes all the sub-ledger files (often named, although these can be anything, as '<institution nickname+last4 of account>.bc')

Run the [example.sh](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/example.sh) script to see an example of how the mutli-ledger format is structured (including how to split an existing ledger file into multiple sub-ledger files.)

Why use sub-ledgers like this when Beancount really is designed for 'one big ledger'?

One big advantage of having a single file for a ledger is that any 'chart of accounts' plug-in is going to have all the information independent of which institutional account is being worked on. With multiple ledgers, when I edit my account for, say, a credit card, and I want to assign to an account that has only been in my, say, checking account file, then my auto-completion plug-in won't be able to give me a relevant hint (so I may not remember the precise spelling or hierarchy of the account.)  This can be solved with a separate 'chart-of-accounts' file and an appropriate plug-in (I don't know of one that actually exists unfortunately.)

But hand editing a single big file gets to be inconvenient in my experience. Imported transactions happen in fragments, so basically after every import the big ledger file needs to be re-sorted in a preferred order (say, by institution/account then date.) That's maybe not the end of the world either, but I don't like having to do this.

I think editing smaller, institution/account specific ledgers is kind of like breaking a computer program up into multiple files. It isn't strictly necessary, but everyone does this once a program gets beyond a relatively low level of complexity. In practice, it allows isolation of changes to a much smaller footprint than when editing a single big file. I really like being able to run 'bean-check' on a single sub ledger at a time. 

Also, if a source control system is used to track changes in the ledger files (like a local git repo for just handling ledgers) then multiple small files will probably be much more robust to roll-backs. 

I also think it's more natural to solve the next, bigger problem in multiple-ledger format, but again not strictly necessary.

#### The transfer de-duplication problem

De-duplication of transfers between accounts is a tricky problem.

In the 'one big ledger' format, there can be a single transaction that shows a transfer between two accounts (e.g. checking and savings at a bank.) So a single transaction with each 'leg' being 'Expenses:BoA:Checking' and 'Expenses:BoA:Savings'. Unfortunately, that's not what even a single institution will report to you - when you download the checking and savings transactions (separately, as these are separate accounts) you will get at least _two_ transactions, one for each account download. But these need to be combined into the above single transaction.

No biggie, right? "Just" have a de-duplication rule that uses the date and amount (with appropriate sign conventions of course) between accounts. Unfortunately, I've found in practice that this is often not as simple as it looks. Sometimes there is a different date between when a transfer is reported 'out' vs. 'received', especially when between different institutions. I also found that sometimes transfers are split in funny ways (i.e. the actual reported number of sends vs. receives are different even though the totals are correct, especially with stock for some reason.)  Also, maybe more of a corner case, but Beancount is only date-aware, so multiple (same amount) transactions on the same date may be ambiguous. 

Anyway, it makes de-duplicating transfers a tricky problem. The task seemed pretty daunting (and error-prone) to me. 

The solution is naturally solved in sub-ledger format, although this trick works in a single-ledger as well. Each ledger will have a transaction that goes either into or out of a dummy 'Transfer' account. So between a checking and savings account at Bank of America, the two accounts might be 'Expenses:BoA:Checking:Transfer' and 'Expenses:BoA:Savings:Transfer'. Then there needs to be a _third_ transaction, where it links the exchange between these two transfer accounts. If you are really anal, then you can create a separate ledger with only Transfers. I don't bother with this, and just exclude 'Transfer' accounts in my reporting of income and expenses. I can always bean-query the master and look for matching transfers to convince myself that everything is OK, since in my case there aren't usually very many of them. 
