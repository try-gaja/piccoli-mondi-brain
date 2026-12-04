---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | the site, the YouTube About page, Instagram, the founder's LinkedIn posts, press | Exa search 8, Exa fetch 5, Firecrawl scrape 4 | TikTok timed out and the scraper refused it; the YouTube videos tab rendered its footer only; Playwright locked by a parallel chat |
| 2026-11-26 | competitors | the three confirmed, their partnership pages, sponsor lists, the alternatives' rate pages | Exa search 8, Firecrawl search 2, Exa fetch 9, Firecrawl scrape 1 | the YouTube About page of Marcello Ascani and startupitalia.eu/advertising failed; Ctrl+Cash lost its tiers |
| 2026-11-26 | audience | the founder's posts, job ads, the buyers' press, the company register | Exa search 9, Exa fetch 3 | the YouTube videos tab answered 401 to Firecrawl |
| 2026-11-26 | audience, deeper pass | Italian job ads for the seats, surveys, LinkedIn posts of seat holders, G2 reviews | Exa search 19, Exa fetch 2 | Reddit unreachable through Exa and refused by Firecrawl |
| 2026-11-26 | narrative | the Lexroom episode, the Fondatori channel, the founder's posts, both ad libraries | Exa search 9, Exa fetch 1, Firecrawl scrape 2, Playwright 4 loads, Chrome 3 loads | the LinkedIn Ad Library refused the headless browser with Cloudflare 403, read in Chrome |
| 2026-11-26 | voice | the compiled stylesheet and the home HTML by curl, the branding cross-check, the founder's posts | curl 2, Firecrawl scrape 2, Exa search 5 | the scraper's secondary colour #FF996B is in no file; no press kit exists |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
