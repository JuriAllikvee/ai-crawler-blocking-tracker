# Columns

One row per site and check. Empty cell = not applicable (usually: the site didn't answer).

| column | meaning |
|---|---|
| `check_date` | date of the check (YYYY-MM-DD) |
| `site_id` | random id, W0001 to W1200. Same site keeps the same id in every check |
| `country` | US, CA, UK, AU |
| `category` | `shop` (OpenStreetMap `shop=*`, includes hairdressers and beauty salons), `food` (restaurants, cafes), `service` (dentists, vets, lawyers, accountants, real estate, architects, insurance) |
| `osm_tag` | the OpenStreetMap tag the site came from, e.g. `amenity=restaurant` |
| `outcome` | `found` (robots.txt returned), `none` (404/410, no file), `robots_unreadable` (the server answered, but not with a robots.txt file: a 403, or an HTML page instead of a file), `robots_unavailable` (no answer for robots.txt: timeout, 5xx, 429), `unreachable` (the site itself didn't open) |
| `answered` | yes if `outcome` is `found` or `none`. Only these sites are counted |
| `closed_to_google` | yes if the file blocks Googlebot from the whole site |
| `bot_<name>` | one column per crawler: `named` = the file names this crawler and blocks it, `all` = the crawler isn't named but a rule for all crawlers (`User-agent: *`) blocks it, `no` = not blocked |
| `gptbot_blocked_by` | for sites open to Google that block GPTBot, which rule does it: `cloudflare_managed_block` (only Cloudflare's managed block), `own_rule`, `rule_for_all_crawlers`, `squarespace_setting`, `cloudflare_file` |
| `cloudflare_managed_block` | yes if the file contains the block Cloudflare adds with its managed robots.txt (`# BEGIN Cloudflare Managed content`) |
| `platform_marks` | platform signatures found in the file: `wordpress`, `squarespace`, `shopify`, `cloudflare-file`, joined with `+` |

Crawlers in the file: Bingbot, OAI-SearchBot, Claude-SearchBot, PerplexityBot, Applebot (search); GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, meta-externalagent, Amazonbot, CCBot (training); ChatGPT-User, Claude-User, Perplexity-User, meta-externalfetcher (fetchers acting for a person).
