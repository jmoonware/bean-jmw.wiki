#### Some general thoughts on why I did any of this.

I have had many conversations with my (similarly educated and successful) friends along the lines of:

Me: "Do you use any kind of software to track your personal finances?"

Them: "Not really - I just look to make sure my bank account isn't getting too low."

Me: "Oh wow. I used Quicken for a long time but now use Beancount. I have over 25 years of transactions in my ledgers."

Them: [often a surprised look] "Why?"

Me: "Well..."

So here are some reasons, some more rational than others:
 
  1. I really wanted to see if I was making enough money to ever meet my long term financial goals (the big three: pay off mortgage, send kids to college, eventually retire.) How could I know this if I didn't track my income and expenses fairly closely?
  2. Over time, as I went through a bunch of start-up companies with varying success, my finances became more complex (especially with the necessary cost-basis tracking of stocks and mutual funds.) It just became impossible to track this with pen and paper (or even a spreadsheet) easily. At this point it was important to track if I was ever going to get to where my expenses would be about 4% of assets. I also wanted to know how much of my net worth was in broad asset classes like stocks, bonds, and real estate.
  3. Financial transactions are like pictures to me - you might as well ask me if I threw out pictures of my kids when they were little. Of course not! It is cool that I can see I spent $40.95 on Toys on November 2, 2000 at Sears. To me that is a memory I wouldn't have otherwise (OK, I don't actually remember what I bought, but I do remember that Sears, now long closed.) I also see that I sent my mom flowers ($54.95) on her birthday in 2001 - she died suddenly later that year. So these aren't just numbers in a computer file. These transactions are a memory of my life.

But I kind of understand many of my friends decision to *not* track. I didn't bother tracking until it made sense. Before I had kids, my wife and I basically had nothing besides what was in our bank accounts. We accumulated a mortgage and car payments, but it was pretty easy to tell if we were spending too much, since there was only really one place to keep our money. 

Still, I think when most people lay out exactly where their money is going, it's often pretty shocking.  Usually people see that the real drivers of expense (rent or mortgage, auto expenses, and maybe health-care related items) are by far the biggest levers to lowering expenses. But these are also the hardest to change, involving real and often painful trade-offs. 

There are also the "long tail" things (for some people this is spending on food, usually nice restaurants.) Without detailed tracking, it is hard to see just how much each month is being spent. So tracking expenses is one of the best tools to get a financial house in order.

#### Updating ledgers and reporting - why so many steps?

Now, one would _think_ that in this day and age, tracking financial information should be more or less trivial. Just send your agentic AI out with your account info and _viol&#224;_, our information is consolidated and reported upon without error. 

OK, back here on Planet Earth, there are a couple of problems with this.

1. Am I giving an AI (let alone an 'agentic' AI) the keys to my financial kingdom? Hell to the no! At least for now.
2. Can I even use ChatGPT to answer simple questions correctly, like what is the asset breakdown of some fund? Usually, I have found, also, unfortunately at present, no (unless you want a confident hallucinatory response.)
3. How about helping to write code at least? Like really spoon-feed the AI to get it to write a function to scrape a particular URL for a pre-specified table? This can be kind of helpful actually, but I have found this is also hit-or-miss too at the moment. Although some of the information is valuable, usually it fails to understand exactly what I am asking for (no matter how clear I try to make it, and how many times I iterate.)

So, we are stuck with visiting multiple websites to manually download our latest info, using regex (not machine learning) assignment rules, and some amount of bespoke web scraping to get asset information.  

At least one [project](https://reds-rants.netlify.app/personal-finance/the-five-minute-ledger-update/) has made a lot of progress for the first item in that last list (visiting multiple websites for manual download vs. a Quicken-like "One Step Update".) But there is a real trade-off between security and convenience - I don't like leaving account access tokens laying about on my hard drive (I guess if I was paranoid I could encrypt them until ready for use each time - that's kind of what a password manager does anyway.) I certainly didn't like trusting a third party (like Quicken) with all these keys either.

For me, though, entering credentials (and using at least two factor authentication each time) makes me feel better about security. Maybe it's an illusion, but that is how it is. I sure don't want anyone to get access to my accounts if they get access to my browser (which, if you store passwords and check "trust me bro" on the web interface, is a possibility.) So I would rather be a little inconvenienced. 

Regarding machine learning vs. regex for rule assignment, this is an area I plan to tinker a little more. I don't have much hope that an AI can figure out that "WOC" means "Williams Oil Company" and is thus an Expense under Utilities:Oil without already training it on an explicit rule somewhere. A regex rule will have to match EXACTLY, but maybe an AI will decide that "WAC" is close enough and confidently mis-assign my accounts. Stay tuned.
