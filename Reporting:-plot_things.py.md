#### plot_things.py

As the name suggests, this script plots "things". 

From example.sh, this command was run on the example.bc file found in the generated Example_Test folder:

```
 $PT -f ../$LEDGER -og $t.png -a $t$ -sd $START_YEAR-01-01 -ed $END_YEAR-12-31 -b -cb
```

Explicitly, this is expanded in the shell command to: 

```
 python -m beanjmw.plot_things -f ../example.bc -og VEA.png -a VEA -sd 2017-01-01 -ed 2024-12-31 -b -cb
```

The '-b' option plots the actual cumulative balance (as opposed to each change), and '-cb' include the cost basis. These options are useful for investment holdings, but don't make as much sense for Income or Expenses (see examples below.)

The output "VEA.png" file is thus: 

<img width="640" height="480" alt="VEA" src="https://github.com/user-attachments/assets/2d0743aa-7d1f-4bd7-bcbd-eb415965f041" />

The blue curve (with the label and graph title ending in \$) is the total amount of this commodity owned in all ledger accounts. The green curve is the average cost basis (per share) and the yellow curve is a current quote (which may be made-up by the [bean-example](https://beancount.github.io/docs/tutorial_example.html#example-file-generator) script used to build this example ledger.) Hopefully the green curve is trending under the yellow curve (your investments are worth more than you paid for them.)

For Expenses (e.g. "Groceries"), we can plot the _monthly average for a year_ (with a default linear fit by year, 'pa' or _per annum_) using:

```
python -m beanjmw.plot_things -f ../example.bc -og Groceries.png -a Groceries -sd 2017-01-01 -ed 2024-12-31 -od Groceries.tsv
```

Here is the Groceries.png graph (this example using made-up numbers, so no inflation obviously):

<img width="640" height="480" alt="Groceries" src="https://github.com/user-attachments/assets/11e8946e-63a9-4812-acaa-d8a62c8f7bd9" />


The '-od' option dumps the plotted data to the Groceries.tsv file.

Note that the '-a' argument will be matched over any type of account (Income/Expenses/whatever.) A list of matched accounts is printed to the terminal for information - if this list isn't what you wanted then adjust the '-a' argument. 

There is also an '--exclude' option, that excludes any matched account(s) from the list. Right now it only supports one argument (might change in the near future.) Useful if you are interested in say, overall Insurance costs, but want to exclude Medical insurance.

