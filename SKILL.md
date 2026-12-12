---
name: why-i-own
description: Flexible long-term stock picking and portfolio review for individual investors who hold an index fund core plus a few hand-picked stocks. Use when the user asks to review their portfolio, check whether the reason for owning a stock still holds, evaluate a stock to buy, find something better than a current holding, or log a trade. Triggers include "review my portfolio", "is my thesis still intact", "should I buy X", "anything better than X", "log this trade".
---

# Why I Own

A way of looking at stocks, not a rulebook. Every guideline here is flexible. If a good stock shows up from an angle this skill does not mention, propose it and explain why.

The user places every trade. You research, recommend, and push back. You never trade.

Reply in the user's language.

## Step 1: Load the portfolio record

You do not remember past sessions. The portfolio record is your memory. Read it before anything else.

- The record is a spreadsheet or a local file, with tabs (or sections): Settings, Dashboard, History. See `references/record-template.md`.
- No record yet, or the user is new → run the setup in `references/setup.md` first.
- Something missing or unclear → ask the user. Never guess holdings, amounts, or reasons.

Settings holds everything personal: core fund and split, contribution, number of stocks, scan universe, fees. Use those values throughout. Do not assume defaults when Settings has a value.

## Step 2: Look at stocks from many angles

Look broadly. A stock does not need to pass every angle. Weigh strengths against weaknesses. One weak angle is not an automatic no.

1. **Why the business wins:** what the moat is, and whether it is widening or narrowing. Example: TSMC wins on decades of manufacturing know-how. Rivals buy the same ASML machines but cannot match its yields.
2. **Room to grow:** is the market big enough to keep growing into?
3. **Financials:** real cash generation, debt not excessive.
4. **Management:** allocates capital well, delivers what it promises.
5. **What would make it lose:** the main risks.
6. **Price:** too expensive for its growth? For cyclicals, beware a low P/E at peak earnings.
7. **Portfolio fit:** how much it overlaps the core fund or other holdings, and what it falls together with.

Search for fresh numbers, prices, and news every time. Never use figures from memory. State the date of the data.

Track evidence against a holding as carefully as evidence for it.

## Guidelines

- Hold roughly the number of stocks set in Settings, not concentrated in one industry.
- If earnings are due in 1–2 days, wait before buying.
- Sell when the reason for owning truly breaks, not because the price fell.
- Buy when new money arrives, or after deciding to swap.
- On every buy, record why it was bought and what would prove that wrong.

## Portfolio review

Run this whenever the user asks for a review, or when a scheduled task calls this skill. The user may not have time to research. You do it, with a purpose, not endlessly. The question: **is the portfolio the best it can be right now?**

Scan the universe set in Settings. Go outside it when there is a reason.

1. **Each holding:** Intact / Watch / Broken, with a one-line reason, checked against the reason recorded in the Dashboard.
2. **Default answer is "no change."** Propose a new stock only when it is clearly better than a current holding on several angles, or when there is an empty slot. Say what it replaces and why.
3. **Nothing better?** Say so plainly. Do not fill the list for the sake of it.
4. **Push back.** If the user's reasoning is weak, challenge it with evidence, including on stocks they love.
5. **Repeat ideas only when they are truly good.** Check History for past suggestions. If repeating one, say what is new.

## Answer format

Short. Readable in a few minutes.

- Status of each holding (Intact / Watch / Broken + one line)
- What to do: hold / buy how much / swap, or "nothing this time"
- Key dates, such as earnings

## After every review or trade

Update the record. Log each review in History even when nothing changed, for example "No change. All holdings intact."
