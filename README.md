# AI crawler blocking on small-business websites

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24919386.svg)](https://doi.org/10.5281/zenodo.24919386)

I keep reading the robots.txt of the same 1,200 small-business websites and write down which crawlers each file blocks, a new row set each time I check. Mostly I'm watching GPTBot and the other AI crawlers: do local shops, restaurants and dentists actually shut them out, or is it something else doing it?

So far it's mostly something else. On 5 December 2026, **42 of 939 sites (4.5%) blocked GPTBot, and on 31 of those the only rule doing it was the block Cloudflare adds when a site turns on its managed robots.txt.** That's a setting in the Cloudflare dashboard, not a line anyone typed into the file. Only 2 of 939 blocked ChatGPT search (OAI-SearchBot).

The tables, the change between checks and the full method are on the tracker page: **[How many small-business websites block AI crawlers: a tracker](https://www.vibrantmedia.com/blog/ai-crawler-blocking-tracker/)**

## Files

```
data/ai_crawler_blocking.csv   one row per site and check (1,200 sites x 2 checks so far)
COLUMNS.md                     what every column means
```

New checks get appended as new rows with a new `check_date`. The `site_id` stays the same across checks, so you can follow one site over time.

Quick start:

```python
import pandas as pd
df = pd.read_csv("data/ai_crawler_blocking.csv")
last = df[df.check_date == df.check_date.max()]
open_to_google = last[(last.answered == "yes") & (last.closed_to_google == "no")]
gpt = open_to_google[open_to_google.bot_gptbot != "no"]
print(len(gpt), "of", len(open_to_google))          # 42 of 939
print(gpt.gptbot_blocked_by.value_counts())          # cloudflare_managed_block 31
```

## Where the sites come from

OpenStreetMap: shops, restaurants, cafes, dentists, vets, lawyers, accountants and similar places with a `website` tag in 20 large cities, five per country:

- US: New York, Los Angeles, Chicago, Houston, Phoenix
- Canada: Toronto, Vancouver, Calgary, Edmonton, Ottawa
- UK: London, Birmingham, Manchester, Glasgow, Leeds
- Australia: Sydney, Melbourne, Brisbane, Perth, Adelaide

To count as a small business a site had to appear only once in the whole export (two or more locations usually means a chain), the tag had to point to a home page, and the site had to be on its own domain. Points tagged `brand` were left out. Then 100 sites per country and category (shops, food, services), 1,200 in total.

## How a site is counted

- **Answered:** the site returned a robots.txt file, or a 404/410. Under RFC 9309 a missing file blocks nothing. Sites that timed out, answered with a 403 or sent back a page instead of a file don't count as answered.
- **Blocked:** the file closes both the home page and a deeper page to that crawler. A rule that only covers the home page doesn't count.
- **AI crawler shares** are out of the sites that answered and are open to Googlebot. A file that closes the whole site to everyone says nothing about AI.

## Things to keep in mind

- It's robots.txt only. A firewall can still turn a crawler away while the file lets it in.
- A file shows the rule, not whether the owner knew it was there.
- These are firms in 20 cities of four English-speaking countries that list a website in OpenStreetMap, not all small businesses.
- Some user-triggered fetchers (ChatGPT-User and similar) may not follow robots.txt at all, according to their owners.
- Domains are left out on purpose. The point is the pattern, not the businesses.

## Using it

Data is CC BY 4.0. Use it however you like, just link back to the [tracker page](https://www.vibrantmedia.com/blog/ai-crawler-blocking-tracker/) as the source ("AI crawler blocking tracker, Vibrant Media").

For a paper or a report, you can cite the archived copy on Zenodo instead: https://doi.org/10.5281/zenodo.24919386 (this DOI always points to the latest version).

The first check is written up separately: [We checked 945 small-business sites. 42 block GPTBot, 2 block ChatGPT search](https://www.vibrantmedia.com/blog/small-business-sites-blocking-gptbot/). If you want to see what your own robots.txt allows, there's a free [robots.txt checker](https://www.vibrantmedia.com/robots-txt-checker/).

Questions or something looks off: hello@vibrantmedia.com

Juri
