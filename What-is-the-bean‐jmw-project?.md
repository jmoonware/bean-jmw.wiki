# Background

I am a long-term (20+ years) user of Quicken personal finance software. Like most people, I have a love/hate relationship with Quicken. Lately, it was mostly hate.

So I was finally motivated enough to find an alternative. I was delighted to discover plaintext accounting and the tool Beancount.

# Bean-jmw

I poked around in the various repositories, but didn't find quite what I wanted. I had to lift-over 20+ years of Quicken QIF export files from a number of accounts. My "categories" in Quicken were a bit over-grown and ad-hoc, or even missing in some cases.

Here were my motivations for this project:

* I want a way to easily assign payees to checks, and then payees to accounts in a Beancount ledger. 
* I want to assign accounts with simple regex rules, and base those on guesses from my Quicken QIF files (and/or a list of rules accumulated from each new download.) 
* I want the assignment rules to be easily editable, so some sort of text format. 
* I don't care too much about performance, but I don't want imports to take more than a few seconds. Generating reports can take longer, but not longer than seconds to minutes. 
* I want incremental ledger updates to be as painless as possible (so good account assignment guesses and de-duplication are must-haves) 
* I want to generate reports as I could before in Quicken
  * Easy include/exclude rules for accounts in top-level (Income, Expenses, Assets, Liabilities) reports
  * A breakdown of investments by account, sector, individual stocks, etc (something like the Quicken "Portfolio X-Ray")
  * Plots of investment performance and cost basis over time for individual securities

This isn't for everyone - here are some other peculiarities to me:

* I prefer to use the command line. And, God help me, vi/vim.
* I only need Linux compatibility
* I am pretty familiar with Python/C/C++ etc. and building software tools
* I have the time to invest in learning both the software and accounting background information 

