THE QUOTE RE-PRICER — free giveaway from "Build It With AI" (Episode 16)

The quote you wrote in March is wrong by October. This tool reprices it line by line against
what your costs actually did, and drafts the letter your customer reads.

WHAT'S IN THIS FOLDER
- Quote_RePricer.html .... the tool. One file. Open it in any browser. No internet, no account,
                           nothing you paste leaves your machine.
- sample/quote.csv ....... the episode's sample quote (Kestrel Electric Co. — fictional)
- sample/costs.csv ....... the episode's sample cost changes
- PROMPTS.txt ............ the exact three prompts from the episode, word for word
- checker.py ............. the independent second implementation (Python) used to verify the
                           tool — run: python3 checker.py quote.csv costs.csv
- engine_v1.js ........... the first build, kept verbatim, bugs and all (averages everything)
- engine_v2.js ........... the second build, kept verbatim (the clamp, the round-up, the
                           silently skipped line)

HOW TO USE IT ON YOUR OWN QUOTE
1. Open Quote_RePricer.html. Click "Try the sample business" to see it work.
2. Make your quote a CSV with columns: Line, Item, Category, Qty, Unit Price, Unit Cost.
   (Unit Cost = what one unit cost YOU when you wrote the quote.)
3. Make a costs CSV with columns: Category, Then, Now — your supplier's unit cost for each
   category then and now. Ten minutes with your last two supplier invoices usually does it.
4. Drop in (or paste) both, pick what to hold (margin rate, or pass costs through), and read the letter
   before you send anything. The tool sends nothing.

If your export names its columns differently, hand your file and PROMPTS.txt's first prompt to
an AI assistant and tell it what your software calls things.

HONEST LIMITS
- It knows your costs, not your market. It tells you what the quote should be to hold your
  margin; whether your customer will wear it is judgement, and it stays yours.
- One cost basis per category. If one line's cost moved differently from its category, give it
  its own category row.
- The sample business is fictional. Any resemblance is coincidence.

Found a bug? Ask the AI to fix it — and make it show you the fix the way the episode does:
prove it on the numbers, not with reassurance.
