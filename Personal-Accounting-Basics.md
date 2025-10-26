#### Double entry bookkeeping cheat sheet

The goal of tracking personal finances boils down to these two things:

  * _\|Income\| - \|Expenses\|_: What I am taking in vs. what I am paying out. This is _cash flow_. Clearly you want your income to be greater than your expenses, on average.
  * _\|Assets\| - \|Liabilities\|_: What I own vs. what I owe. This is a _balance sheet_. Stocks/bonds in a retirement or brokerage are Assets. A mortgage or credit-card balance is a Liability.

The first equation measure how fast money is flowing into and out of your life (just like food eaten vs. calories burned.) The second equation is how much you have at the moment (like how much you weigh.) Over time, if the top equation is positive (eat more than you burn), then the value of the bottom will increase (you will gain weight.) 

Be careful with the signs of the terms in the above two equations - I put absolute values around the names above on purpose. Double-entry bookkeeping actually predates negative numbers (the [history](https://en.wikipedia.org/wiki/History_of_accounting) is some pretty interesting reading) so the language surrounding it is somewhat weird. When I first encountered double-entry bookkeeping I kept getting confused about the signs, and how credits and debits worked.

Here's my advice (for personal accounting) - forget about credits and debits. Remember these two things:
  1. Every _transaction_ has to balance.  Money/stuff flows between accounts, but the overall value must sum to zero (an equal value coming from A went to B.)
  2. Assets are positive. So any Income account (which will probably flow into an Asset account, e.g. a checking account) is thus negative to make the transaction balance. When something is taken out of Assets to pay an Expense, Assets go down (a negative value of the Asset in this transaction) to pay for your (now positive) Expense. So Expenses generally look positive. So remember: Assets are positive.

Most descriptions of double-entry bookkeeping start with the Accounting Equation (or Extended Accounting Equation, which is Assets = Liabilities + Equity + Income - Expenses.) Don't worry about this for now.

#### Bookkeeping vs. Accounting

Most of the effort in personal finance is in _bookkeeping_. That's where all the ledgers with transactions are up to date, accurate, and the transactions have sensible account assignments (i.e., everything isn't sent to the 'Misc' account.) 

Assigning accounts (i.e, the actual "Accounting" part) in transactions is somewhat of an art. Is my trip to a National Park a Vacation, or Travel? Or even Education, if I bring my kids? Do I need a separate category? Is a meal I bought on this trip part of said Vacation or Travel, or is it just what I spend on Restaurants/Dining? There are an infinite number of ways to break down accounts. What about Insurance? Is medical insurance rolled up under Insurance or is it an independent account? Similarly for Auto Insurance - is this Insurance or a sub-category of Auto expenses? And what do I do about Amazon? Just knowing how much I spend at Amazon isn't that useful now that pretty much anything can be bought there. So Amazon probably needs its own sub-ledger.

There isn't one right answer - but I do find myself, depending on the day, assigning accounts differently. One of the beauties of plain-text accounting is that it is easy to do search/replace to re-assign accounts if your preferred account organization changes over time. If the accounting isn't consistent, it usually becomes apparent in the reporting. I also have a script ( [yaml\_util](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/yaml_util.py) ) which spits out just account names from the auto-assign yaml files, which can be used to see if the accounts make sense. 

Once all the books are in order, then reports can be generated. This is where all the bookkeeping work pays off in a big way.

Personally, I generate four independent reports: one each for Expenses, Income, Assets, and Liabilities. Once I get the top-level number for each I can of course immediately see of my cash flow is positive or my net worth is negative, despite what signs are used in the top-level accounts. 

There is also the time aspect of reports. I usually report Expenses and Income for the most recent 12-month interval, then take monthly averages. For net worth (Assets-Liabilities), plotting year-over-year usually makes most sense.

