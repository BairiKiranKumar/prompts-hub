# The 3 Claude prompts — SEO

Three prompts, run in order. One does keyword research, one writes the article, one finds the backlinks. That last one is the step almost nobody does, and it is the reason most good articles never get seen.

## How to use them

1. Open Claude. Use a model with **web search turned on** — prompts 1 and 3 depend on it.
2. Run them **in order**. Each one feeds the next.
3. Replace everything in `[SQUARE BRACKETS]` with your own details before sending.
4. Keep the whole thing in one conversation so Claude remembers your niche and your keyword.

| # | File | What it does |
| --- | --- | --- |
| 1 | `01-keyword-research.md` | Finds long-tail keywords you can actually rank for |
| 2 | `02-write-the-article.md` | Writes the article to match what Google is already rewarding |
| 3 | `03-backlinks-and-outreach.md` | Finds real sites that accept guest posts, and writes each pitch |

`all-three-prompts.txt` has all three in one plain-text file, ready to copy and paste.

## One honest note about the numbers

Claude is not a keyword tool. With web search on it can read the live results page and judge competition well, but it cannot see Ahrefs' or Semrush's private search-volume database. That is why prompt 1 tells it to label anything it could not verify as `ESTIMATE` instead of inventing a number.

Treat the volumes as directional. The ranking difficulty read — who holds the top 3 right now and whether you can realistically beat them — is the part that actually decides whether you rank, and that part Claude can check for real.

If you have a paid tool, paste its volume column back in and ask Claude to re-sort. The workflow stays the same.

## Why the third prompt matters

Ahrefs studied over 14 billion pages. **96.55% of them get zero traffic from Google.** Not low traffic. Zero.

A good article with nothing linking to it is in that 96.55%. Prompt 3 is the one that moves you out of it, and it is the one most people skip because it feels like work. It is. Claude just does the finding and the drafting for you.

---
