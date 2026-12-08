# Christmas gift budget tracker

A free, offline Christmas gift budget tracker for your phone. Set one total budget in Australian dollars, list the people you're buying for with gift ideas and prices, tick off each gift when it's bought, and always see what you've spent and what's left.

Built by MSTR BLDR on **AiRT Official**, to teach keeping a running total and counting money in whole cents.

**General guide only, not financial advice.** The app only adds up the amounts you type in.

## What it does

- **Your total budget.** Type it in dollars, with or without a dollar sign, cents or commas (for example `400`, `$400.50` or `1,250`), up to $1,000,000.
- **Spent and left.** Four boxes show your budget, what you've spent (gifts ticked as bought), what's left (budget minus spent) and what's still to buy (ideas not ticked yet), with a simple bar showing how much of the budget has gone.
- **Add a gift idea.** Who it's for (up to 30 characters; names you've used before are offered as you type), the gift (up to 40 characters) and the price (up to $100,000; a blank price counts as $0.00 until you know it). The same gift for the same person, in any mix of capitals, is refused. Up to 100 gifts.
- **People and gifts.** Gifts are grouped under each person, with a line like "2 gifts · $39.95 in ideas · $24.95 spent". Tick a gift when you've bought it; it's crossed out and counted as spent.
- **Warnings.** If buying every idea would go over budget, a gentle yellow note says by how much. If you've already spent more than your budget, a stronger red note says how much over you are, and "Left" becomes "Over by".
- **Edit and delete.** Edit fills the form and saves the gift in place. Delete and Clear everything each need two taps, and disarm after 5 seconds.
- Saved in this browser only (key `christmas-gift-budget-tracker-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, pictures, logos, trackers, bank details or Ai features. Anything you type is shown as plain text.

The names, gifts and amounts in the video are made up.

## The running total, in whole cents (today's skill)

- **Whole cents:** a price like `24.95` is split into dollars and cents and stored as 2495 cents, a whole number. JavaScript numbers are binary floating point, so `0.1 + 0.2` gives `0.30000000000000004`; whole cents always add up exactly, and are only turned back into `$24.95` for the screen.
- **One pass:** for every gift, add its price to *planned*; if it's ticked, add it to *spent* too. *Left* = budget minus spent. *Still to buy* = planned minus spent. *After every idea* = budget minus planned.
- **Per person:** the same pass adds each gift to its person's own total (names match in any mix of capitals).
- **Warnings:** spent more than the budget is "over budget"; planned more than the budget is "would go over".

## How it was tested

Checked in headless Chrome with the internet blocked (74 automated checks, all pass). 800 random gift lists (0 to 40 gifts, budgets from $0 to $1,000,000): planned, spent, left, still to buy, after every idea, both warnings and every person's total matched a separate Python calculation, and left plus spent always equalled the budget. 3,000 amounts (negatives too) showed as the right dollars and cents, like $1,234.50. Typed amounts with cents, commas, dollar signs and spaces read correctly; nonsense, negatives, three decimal places and badly placed commas were refused. $0.10 plus $0.20 came to exactly $0.30. A hand-checked list through the buttons ($400 budget, five gifts) matched at every step, including the bar, the gentle warning ($49.45 over), the strong warning and "Over by", and an edit bringing it back under. Also checked: adding with the button and Enter, a person typed in other capitals joining their group, empty names and gifts refused, the same gift twice refused, blank price as $0.00, the 100-gift limit, ticking and unticking, editing in place, Cancel, the two-tap delete and its 5-second disarm, a person's group going when their last gift goes, saved after a reload, the two-tap clear, odd names (like `<img ...>`, `<script>`, quotes, emoji and right-to-left text) shown as plain text, odd or broken saved data falling back safely, every visible button and field at least 44 px, no sideways scroll at 320 px, 390 px and 1280 px, no console errors and no network requests.

## How to run

**Use it free:** https://airt-gallery.github.io/christmas-gift-budget-tracker/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: Every Christmas I set a budget for presents, then lose track of what I've already spent and who I still have to buy for. I want one place to set my budget, list everyone's gift ideas, and see what I've spent and what's left.

ASTARR PROMPT

ACT AS: A friendly Australian app builder who keeps the family budget and explains money maths in plain words.

SPECIFIC TOPIC: A Christmas gift budget tracker. I set one total budget in Australian dollars, list the people I'm buying for with gift ideas and prices, tick off what I've bought, and always see what I've spent and what's left.

ACTIONS: Let me set the total budget, and add, edit and delete gift ideas, each with who it's for, the gift and the price. Group the gifts under each person with their own total. A tick marks a gift as bought. At the top, show the budget, spent, left and still to buy, with a simple bar. If buying every idea would go over budget, show a gentle warning with the amount, and a stronger one if I've already spent more than my budget. Count money in whole cents so the totals never drift. Then test it: random gift lists checked against separate sums, cents, commas and dollar signs, going over budget, edits, deletes, odd names and a reload.

RESULT&RULES: I want one mobile web page with big buttons, saved on this phone only. No connections to the internet or Ai tools, no bank details, and no outside fonts, pictures or logos. Plain summery colours. Show anything I type as plain text. Show money in Australian dollars, with a note that it's a general guide only, not financial advice. Australian English, family-friendly, no personal details.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code and wording: MIT. See [LICENSE](LICENSE).

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
