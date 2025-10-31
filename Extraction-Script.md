#### The extraction script bci.py

You will probably not need to use the extraction script bci.py directly - use the [staging](https://github.com/jmoonware/bean-jmw/wiki/Staging-Script) script instead, which invokes bci.py under the hood.

However, some of the files bci.py uses and generates are important to the overall workflow, so here is a brief description of what it does. You can skip to the next section if you don't want to read about some of the Beancount internals, which you won't need unless you are writing scripts.

The bci.py script essentially calls a single function [ingest](https://github.com/beancount/beancount/blob/v2/beancount/ingest/scripts_utils.py#L45) from the [script_utils module](https://github.com/beancount/beancount/blob/v2/beancount/ingest/scripts_utils.py) from the Beancount library at the very bottom of the [bci.py file](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/bci.py#L150):
    ```
    scripts_utils.ingest(CONFIG, hooks=[process_extracted_entries])
    ```
All the auto-assign mojo is found in the "hook" function _process_extracted_entries_ (defined in the bci.py script and various importers/filters.) 

Diving into the Beancount [ingest](https://github.com/beancount/beancount/blob/v2/beancount/ingest/scripts_utils.py#L45) function, we see that the [argparse](https://docs.python.org/3/library/argparse.html) lib (along with sub-parsers) is used extensively. This library can be used for programs (e.g. _prog_) that follow this sort of pattern for "actions" (which are basically other programs/modules):

    ```
    prog action1 <action1 args> 
    prog action2 <action2 args> 
    etc.
    ```

Here, each "action" is a different sub-program, with potentially different arguments. Beancount invokes one of the specified actions from the modules [extract](https://github.com/beancount/beancount/blob/v2/beancount/ingest/extract.py),[identify](https://github.com/beancount/beancount/blob/v2/beancount/ingest/identify.py), or [file](https://github.com/beancount/beancount/blob/v2/beancount/ingest/file.py). It does this by calling [command](https://github.com/beancount/beancount/blob/v2/beancount/ingest/scripts_utils.py#L148) on the [added command for sub-parsers](https://github.com/beancount/beancount/blob/v2/beancount/ingest/scripts_utils.py#L116). The chosen sub-parser then calls a default [run](https://github.com/beancount/beancount/blob/v2/beancount/ingest/scripts_utils.py#L133) function.

Personally, I don't like using a library called "argparse" to do anything other than actually, you know, parsing arguments (as opposed to invoking sub-programs), but that is just my wacky take. Beancount didn't invent this pattern so I can't blame them too much, other than choosing to use it.

Anyway, one of the side-effects of invoking the extract module (as a sub-command of argparse) is that it gets handed a complete list of importers and files each time it is invoked. If I only want to update entries for a particular account ledger (say, my checking account), then the returned, pre-hook transactions contain _all the transactions extracted from every downloaded file_, not just the file I downloaded for that particular institution. The hook function takes care of filtering out only the transactions I want (using the 'ledgersbyacct' <account_name>:<ledger prefix> dict supplied in your custom accts.py). If this dict isn't found in accts.py then all the transactions come out each time, which only works for the "one big ledger" case.  

Beancount was designed to use "one big ledger" approach, and that has some advantages. I decided, though, not to use this approach for a number of reasons that can be found [here](https://github.com/jmoonware/bean-jmw/wiki/Structuring-your-ledgers-and-accts.py#one-big-ledger-or-account-specific-sub-ledgers).

#### The yaml rules files

The yaml rules files will reside in the downloads/yaml directory. These are iteratively constructed over time, and usually need to be updated each time new transactions are downloaded (unless you have an unusually repetitive financial life.) They are mostly needed for checking/credit card accounts, although they may be needed for other types of accounts on occasion. One yaml file is used for each ledger (usually an account at a particular institution, e.g. for each credit card, checking, and savings account.)

Parenthetically, the yaml files support starting a comment (in-line or otherwise) with the '#' character.

The yaml files are created and used by the process_extracted_entries function described above. The bci.py script runs the  process_extracted_entries function for each sub-ledger indicated in the ledgersbyacct dict in accts.py.

On each invocation, the following things happen:

  1. De-duplicates any entries based on matching the exact dates and amounts in the existing sub-ledger. In practice I have found this to be pretty robust.
  2. Checks to make sure the transaction is "balanced" (i.e. for Income/Expense, that the source and destination accounts are properly assigned. 
  3. If the transaction is not balanced, then the function compares the narration of the transaction to a regex "rule" (for that particular ledger), and attempts to assign an account based on a match.

Each rule is a single line in the yaml file, and a "rule" is simply this:
    ```
    <regex pattern>: <account>
    ```

Here is an example (from the example.sh script):

[Assets_US_BofA_Checking.yaml](https://github.com/user-attachments/files/23269939/Assets_US_BofA_Checking.yaml)


If a regex matches, then <account> gets assigned. If multiple rules match, then the function checks to make sure these are all getting assigned to the same account. If they aren't, then an error is generated (which account should be used?) One of the yaml-processing [utility scripts](https://github.com/jmoonware/bean-jmw/blob/main/beanjmw/yaml_util.py) checks for this as a separate tool.

Whenever a narration appears that _doesn't_ regex match one of the rules for that account, an error is generated and a new rule is added to the yaml/<Account Name>_unassigned.yaml file. The generated rule attempts to make a new regex pattern based on the narration, assigns the rule target to "Expenses:UNASSIGNED" by default. 

Append the unassigned rules to your existing rule file for that account (I use vim, so run a ':r <Account name>_unassigned.yaml' command), and then edit and hand-assign each new unassigned rule. I use the [CoC](https://github.com/neoclide/coc.nvim) plug-in for vim, which works well for me to make this process less painful and error prone. It isn't quite "chart of accounts aware" unfortunately, so the auto-completion isn't as good as it could be. That's because each auto-complete token is broken into the individual strings between the ":"'s in the account names, but it generally helps me avoid egregious typing mistakes. 

It's on my "to do" list to make this better - until then I just have to remember e.g. "is it Expenses:Auto:Insurance, or is it Expenses:Insurance:Auto?". The yaml utils will also print out a chart-of-accounts for all the yaml file rules, so if you make a silly error then you can go in and fix the rules (and your ledgers) with a simple text editor and search/replace of your choosing.

#### Special consideration for checking accounts  

Often the only information in a hand-written check narration is the check number. It's hard to understand why major banks only provide (low resolution) images of checks, as opposed to the actual payee information in this day and age (come on, you know that their pattern recognition software has the payee in character form...) Yet this is the case as of this writing for some major banks, e.g. Bank of America.

So I solved this problem using a special yaml/{Account Name}\_payees.yaml file. Each line of this file consists of:

  _checknumber_: _payee_

Each time you download new transactions from your checking account, for every check written you will get a new entry (with an in-line comment that contains the date and amount) in the yaml/{Checking Account Name}\_payees\_unassigned.yaml file consisting of:

  _checknumber_: UNASSIGNED



Right now I have to log into my checking account, look at each check individually and hand-enter the payee name (I guess if I kept a thorough written check-book I could just look at that as well.) But there is no avoiding entering the payee by hand for these types of accounts. Sucks if you use a lot of hand-written checks.

Anyway, append the new _checknumber: payee_ rules to the existing yaml/{Account Name}\_payees.yaml using your favorite text editing tool. I use vim, so I usually edit this file, then do a ':r {Checking Account Name}\_payees\_unassigned.yaml' command, which appends all the unassigned payee rules to my existing file, then edit the lines one-by-one.

Maybe in the push-button world of tomorrow, checking account institutions will include text payee information. Until then vim it is.

The next time transactions are extracted, every "Check #" narration gets appended by the payee in the yaml/{Checking Account Name}\_payees.yaml file, which then allows the normal yaml/{Checking Account Name}.yaml file rules to be assigned. This means we are stuck with multiple iterations of "extract" for checking accounts, but again, there is no avoiding this until the downloads include the payees in text readable form.