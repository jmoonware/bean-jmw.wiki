### Background

I am a long-term (20+ years) user of Quicken personal finance software. Like most people, I have a love/hate relationship with Quicken. Quicken does work, and is reasonably priced for what it does. But, I found myself spending more and more time tinkering with off-line scripts to correct missing information in my Quicken database. Quicken downloads were far from seamless any more (which is partially the fault of ever-changing multi-factor security, and partly because Quicken forces institutions to pay for their data format, which has caused many institutions to drop explicit download support for Quicken.)  It also appears to me that Quicken is trending toward becoming cloud-only [SaaS](https://en.wikipedia.org/wiki/Software_as_a_service), and I simply don't want ALL of my financial information one security breach away from being accessible. I also didn't like the fact that Quicken has very strong user lock-in - even if you want to put in the effort to switch to a new platform, there are frankly no great alternatives in the personal finance software space. User lock-in is the first step down the [path](https://en.wikipedia.org/wiki/Enshittification) of nearly all big technology companies, and this appears to be where Quicken has been headed for a while now. 

So I was finally motivated enough to find an alternative. I was delighted to discover [plain-text accounting](https://plaintextaccounting.org/) and the tool [Beancount](https://beancount.github.io/docs/).

### Bean-jmw

I poked around in the various repositories for Beancount extensions (e.g., [here](https://reds-rants.netlify.app/) and [here](https://github.com/beancount/smart_importer)), but didn't find quite what I wanted. I had to lift-over 20+ years of Quicken QIF export files from a number of accounts. My "categories" in Quicken were a bit over-grown and ad-hoc, or even missing in some cases (I wasn't diligent at updating cost basis for instance.)

So here were some of my high level requirements for this project:

* I want a way to easily assign payees to checks, and then payees to accounts in a Beancount ledger. 
* I want to assign accounts with simple regex rules, and base those on guesses from my Quicken QIF files (and/or a list of rules accumulated from each new download.) 
* I want the assignment rules to be easily editable, so some sort of text format (I ended up using yaml.) 
* I don't care too much about performance, but I don't want imports to take more than a few seconds. Generating reports can take longer, but not longer than seconds to minutes. 
* I want incremental ledger updates to be as painless as possible (so good account assignment guesses and de-duplication are must-haves) 
* I want to generate reports as follows:
  * Easy include/exclude rules for accounts in top-level (Income, Expenses, Assets, Liabilities) reports
  * A breakdown of investments by account, sector, individual stocks, etc (something like the Quicken "Portfolio X-Ray")
  * A way to plot investment performance and cost basis over time for individual securities

This isn't for everyone - here are some other peculiarities to me:

* I prefer to use the command line. And, God help me, vi/vim.
* I only need Linux compatibility
* I am pretty familiar with Python/C/C++ etc. and building software tools
* I have the time to invest in learning both the software and accounting background information 

