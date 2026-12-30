# AGENTS

## Purpose

One self-contained page, with no dependencies or build step, for board-game purchase decisions:

- **`index.html`** — a ranked wishlist with weight, playtime, overlap with the collection, and verdicts. Games outside the current shortlist appear at the end.

GitHub Pages publishes the files from the root of `main`: <https://aagrjr.github.io/boardgames-analysis/>. A push to `main` republishes the site, usually in under a minute.

The page, `README.md`, and this file are in English. Keep the public README brief and free of personal decision history.

## Source of truth for collection data

The user's BGG collection export (`collection.csv`) is the source for personal ratings, play counts, `own`/`prevowned`, and weight. **Check the export before making claims about the collection.** Earlier claims made from memory needed correction.

Useful fields: `rating`, `numplays`, `avgweight`, `average`, `usersrated`, `rank`, `own`, `prevowned`, `bggbestplayers`, `bggrecplayers`, and `itemtype` (filter for `standalone`).

- `own=0` and `prevowned=0` with recorded plays means the game was played but never bought. Do not confuse this with a game that was bought and sold.
- The export contains duplicate rows for some `objectid` values, sometimes with different ratings. Deduplicate by `objectid` before adding play counts.
- **An expansion's `numplays` is always wrong — plays log against the base game.** Every `itemtype: expansion` row in the export reads 0 or near 0 whether or not it has hit the table: the user has played SETI: Space Agencies twice and both Galactic Cruise expansions, and all of them show 0. **Never call an expansion unplayed, never count expansion rows in a play-count statistic, and never recommend one as "still in the box".** Filter to `itemtype == 'standalone'` for any measurement, and ask the user about an expansion rather than reading the export. Ignoring this produced the false claim that 11 of 21 heavy games were unplayed; the real figure over base games was 4 of 15.
- **Personal ratings are stale first impressions, not maintained judgements.** The user does not revisit them, so a rating records how a game felt on the day it was logged and drifts from what he thinks now: he re-played Vantage on 2026-11-14 and said 8.5 against the 8.0 in the export. Treat `rating` as weak, noisy evidence. **`numplays` is the behavioural signal and carries the argument**; use a rating only as a tiebreaker or colour, never as the basis of a verdict, and never read a gap of a few tenths between two games as meaningful.
- For scale when a rating is used anyway: across 145 games with exactly one play the median rating is 8.0 and the mean 7.81, and only 12% reach 9.0. The "9+ after one play is his baseline" claim is false in general — it holds only for the heavy-Euro slice, where 38% of 29 such games reached 9.0.
- Purchases can be newer than the export. `EXCLUIDOS` in `index.html` records later purchases with reasons beginning `owned` or `already bought`. Entropy was one such case.

## BGG data

`xmlapi2` returns **401 Unauthorized** without a session. The site's internal API has been used from an already open `boardgamegeek.com` tab:

- `/api/geekitems?objectid=<id>&objecttype=thing&subtype=boardgame` — designers, artists, mechanics, player counts, and playtime. Credits are in `item.links.boardgamedesigner` and `.boardgameartist`.
- `/api/geekitem/linkeditems?ajax=1&linkdata_index=boardgamedesigner&objectid=<person>&objecttype=person&pageid=<n>&showcount=50&sort=rank&subtype=boardgamedesigner` — a person's catalogue. It returns at most 50 items per page; paginate with `pageid`. For artists, replace both instances of `boardgamedesigner` with `boardgameartist`.
- `/api/dynamicinfo?objectid=<id>&objecttype=thing` — rating, rating count, and weight (`item.stats.average`, `.usersrated`, `.avgweight`), rank (`item.rankinfo`), and the best-player-count poll (`item.polls.userplayers.best`). The poll works for games outside the collection export too.

As checked on 2026-10-01, `api.geekdo.com` responded to `curl`, while name search (`/geeksearch.php`) encountered Cloudflare. To find a person's ID, follow the designer link from a known game; to find games, use that person's `linkeditems`. Recheck current access before relying on this observation. Creator credits collected on 2026-09-30 are in `designers.html`.

## Ludopedia

- `/jogo/<slug>` pages did not respond to `curl` when checked; they were accessible through an open `ludopedia.com.br` browser tab.
- **Search works, at `/search?search=<name>`** — server-rendered, so a `fetch` from an open Ludopedia tab returns the results. (`/busca?...` is a 404; that wrong path is why search was previously recorded as unusable.) Each result anchor gives the title with its year and the `/jogo/<slug>` link.
- **A game can have a separate entry for its Brazilian edition, and the derived slug finds the foreign one.** `/jogo/jamaica` lists only foreign publishers; the Galápagos release lives at `/jogo/jamaica-revised`, titled "Jamaica (Edição Revisada)". Deriving the slug from the English name and reading one page is therefore not enough to conclude a game has no Brazilian edition — **search the name and check every entry whose title starts with it.**
- The site rate-limited after roughly 90 requests, returning HTTP 429 with a short body. **Check response status before parsing.** Mark a Brazilian edition as unverified after a 429; do not interpret it as absent. Avoid large scans.
- The HTML marks a Brazilian publisher with `<img class="ludo-fh-br" title="Editora nacional">` inside `.ludo-fh-cred`, immediately before the first Brazilian publisher.
- The publishers popup is grouped by country, and its content is already in the fetched HTML. A Brazilian publisher is reliably marked by `img.ludo-fh-br` inside the publishers `.ludo-fh-cred`, and it is the first publisher anchor there.
- **The page shows only the first two publishers and hides the rest behind a `.ludo-fh-mais` (`+N`) button.** Reading only the visible group produces false negatives: that is how Jamaica, published here by Galápagos, was recorded as having no Brazilian edition. **No flag in the visible portion does not mean no Brazilian edition.** Read every publisher before concluding absence; when in doubt set `brUnknown`.
- General rule for this page: given a choice between asserting something unverified and saying "unchecked", say unchecked. A false "no Brazilian edition" can make the user import a game that is on sale locally.

## Collection benchmarks

These figures were calculated from the export and underpin the page's verdicts. Recalculate before changing them.

| Weight | Owned standalone games | Mean plays |
|---|---:|---:|
| < 2.0 | 44 | 7.66 |
| 2.0–2.5 | 23 | 4.48 |
| 2.5–3.0 | 12 | 4.42 |
| 3.0–3.5 | 10 | 4.40 |
| 3.5+ | 13 | 2.54 |

**Use the user's own Chrome for boardgamegeek.com, not the built-in browser.** He asked for this on 2026-12-30. The built-in pane gets Cloudflare 403 ("Just a moment...") on BGG game pages; his Chrome carries his BGG session and passes. Load the tools in one ToolSearch call (`mcp__claude-in-chrome__tabs_context_mcp,navigate,computer,read_page,tabs_create_mcp,tabs_close_mcp,javascript_tool,get_page_text`), open a new tab rather than reusing one of his, and close the tabs you opened when done. If the extension reports it is not connected, retry once, then tell him and fall back — do not loop. The `api.geekdo.com` endpoints (`dynamicinfo`, `geekitems`) are not behind Cloudflare and still work from plain curl, so use those for stats and keep Chrome for what only the page has, such as the player-count poll breakdown.

**The player-count poll has a full breakdown, and it is NOT in the API.** `dynamicinfo` returns only the summary (`polls.userplayers.best` / `.recommended`). The per-count table — Best / Recommended / Not Recommended with vote counts — lives on the BGG game page behind the player-count "Results" link. In November 2026 I told the user no such data existed because the API was silent; he sent screenshots of it. **API silence is not evidence of absence — say "I could not retrieve it", never "it does not exist".**

**Read that breakdown before recommending anything as a solo game.** A game can carry the "Solo / Solitaire Game" mechanic and the "Games with Solitaire Rules" family and still have its worst approval at one player. Measured 2026-11-19: Dune: Imperium is 98.0% positive at three players and **61.7% at one**, with 437 of 1,141 voters marking it not recommended solo; Inferno is 97.3% at three and 67.4% at one. Both were designed for 3–4 and had solo added. Compare the solo column against the game's own other counts, not against other games.

**Thin polls need an interval, not a percentage.** Inferno's one-player column rests on 46 votes (95% CI 53–79%) against Dune's 1,141 (59–64%). Those overlap, so the nominal 67.4% vs 61.7% gap means nothing. Never rank two games on poll percentages without checking the vote counts.

**BGG mechanic and family tags lag reality.** Inferno carries no solo tag at all yet has a full solo mode in its rulebook ("A Journey into Infamy", a beat-your-own-score ladder with three challenge levels). Check the rulebook before concluding a game has no solo support.

**RETRACTED (2026-12-30): solo play is NOT a large share — it is 2%.** On 2026-11-16 I wrote that solo was a large share of the plays and that solo support was a value multiplier. That came from the user mentioning that two Sanctuary plays and two Vantage plays had been solo; I generalised four plays into a pattern. His BG Stats export (1,396 plays, the same total BGG reports) settles it: **28 solo plays in all, 2.0%**, and 7 of 243 in 2026. The whole solo framing was wrong, and so was the Skara Brae recommendation that leaned on "best at 1 player". Never build a rule from an anecdote when a measurement is obtainable — ask for the BG Stats export instead.

**What he actually plays: short two-player games at home.** Measured over 2026 (243 plays): **two players 153 (63%)**, four 36, three 34, solo 7, five or six 13. One regular partner accounts for 193 of the 243 plays (79%), with two others well behind. Median session length at two players is **30 minutes**; three players runs to 83. Nearly every play is logged at home.

**That is the real mechanism behind the 3.35 line.** A heavy game does not fail because group nights are scarce — he plays constantly. It fails because the typical session is half an hour with one other person, and a three-hour four-player Euro has nowhere to go. **Judge a candidate on how it plays at two and how long it takes, not on solo support and not on its best player count.** The BGG poll's "best at 3-4" is a warning for this collection, not a neutral fact.

**His BG Stats export is the source of truth for plays, not the BGG collection CSV.** The CSV carries only cumulative `numplays` with no dates, and misses plays for games with no collection status (1,387 against BGG's 1,396). The JSON has every play with `playDateYmd`, `playerScores`, `durationMin` and location, which is how solo share, player counts and session length became measurable at all. Ask for it rather than inferring any of this. Keep other people's names out of this repo: refer to co-players by role, never by name.

**The best predictor is real duration at two players, and the cliff is 75 minutes.** Measured over 149 games he has played at two with a logged duration:

| Real median duration at 2 | Games | Median plays | Played once and never again |
|---|---|---|---|
| up to 25 min | 45 | 3 | 29% |
| 25-45 min | 36 | 2 | 50% |
| 45-75 min | 37 | 2 | 43% |
| **over 75 min** | **31** | **1** | **71%** |

**Among games of weight 3.4 and above played at two, 13 of 16 were played exactly once and never again.** The only repeats are Ark Nova (5), Unconscious Mind (5) and Inferno (2). This is the sharpest result in the project and it is behavioural, not a rating.

**Predict a candidate's real duration before judging it: multiply the BGG maximum playing time by the ratio for its weight band.** His sessions run shorter than the box says, but only for lighter games — heavy ones do not compress at all:

| Weight | real / BGG max | n |
|---|---|---|
| under 2.0 | 0.53 | 33 |
| 2.0-2.8 | 0.74 | 31 |
| 2.8-3.4 | 0.62 | 13 |
| **3.4+** | **0.93** | 3 |

So a 90-minute box at weight 2.8 is really about 56 minutes for him and survives; the same 90 minutes at weight 3.9 is about 84 and lands past the cliff. **Never quote the box time as if it were his time, and never assume a heavy game will play faster at two.**

**BGG "best at two" is a weak secondary signal, not a veto.** Among games he has played at two: best-at-two games have a median of 2 plays with 44% played once; the rest have a median of 1 with 56% once. Real enough to break a tie, far weaker than duration. This supersedes the older "best with two does not predict plays" note, which was computed from the collection CSV without play-level data.

**The 3.35 weight line:** games from 3.00 to 3.35 have a median of four plays; above 3.35, the median is two. Recomputed over the 97 owned standalone games in the 2026-12-30 export: below 2.5 → median 5 plays (n=63), 2.5–3.35 → 4 (n=19), above 3.35 → **2** (n=15). The light band's median rose from 3 because the purge removed its dead games; the heavy band's median did not move.

**The "long cooperative games fail" rule was wrong about the mechanism — treat it as a weak prior, never a veto.** The record it was built on: six long coops tried, none past three plays, four of six sold (Mansions of Madness 180min, Robinson Crusoe 120min, Spirit Island 120min, Chronicles of Crime 90min sold; Deep Regrets 150min, Sherlock Holmes Consulting Detective 120min owned). Short coops thrive by contrast — Hanabi 10 plays, Pandemic Legacy: Season 1 9, Sherlock 13 7, Pandemic 6, Just One 5. **But Vantage breaks it.** At 180 minutes it is the longest of the lot, and the user played it three times in the first days of owning it (2026-11-09, -14 and -16; the export still shows 1, see the lag rule). So duration is not what killed the others, and the failures do not share a weight either (Spirit Island 4.0 and Chronicles of Crime 2.1 both died). What the six do share is a scripted campaign or scenario book that has to be resumed; Vantage resets to a fresh planet every session. Until that is measured, say "long coops have a bad record here, with one clear exception" and let play counts decide — do not argue a purchase down on length alone.

**Cooperative games have a different weight profile.** The active cooperative games sit at weight 2.66 or below. Above 2.5, every purchased coop had one or two plays except Pandemic Legacy: Season 1, a campaign meant to be finished, and Vantage (2.35 average weight, so not a counterexample to this one).

**Best with two does not predict plays.** Rechecked against the 2026-10-01 export over every owned game with a weight and a `bggbestplayers` value: below weight 2.5, games best with two have a median of 3 plays against 4 for the rest; at 2.5 and above both sit at a median of 2. The earlier reading of 6.5 versus 2.0 came from one narrow slice (nature/science engine builders) and does not generalise. Weight — the 3.35 line — is what predicts plays; the duration effect once claimed for cooperative games did not survive Vantage (see above). Treat the BGG player-count poll as a description of how a game plays at two, never as evidence that the user will play it more.

**Competitive deckbuilders have seen more play than cooperative ones.** Competitive examples include Clank!, Dune: Imperium, Clank!: Catacombs, Star Wars: The Deckbuilding Game, and Lost Ruins of Arnak. Aeon's End and Marvel Champions were played once each and were not purchased.

## Editing data

In `index.html`, `JOGOS` holds one game per line; `EXCLUIDOS` holds games outside the shortlist as `["name", "reason"]`.

For scripted replacements, assert that the old text occurs exactly once before replacing it. Take care to read a complete game record: a previous edit cut off part of one by assuming it occupied only one line.

Do not hard-code counts in subtitles. The page computes them from its data, and the self-test compares rendered text to the calculation.

## Self-tests

Open the page with `#test` appended to the URL and check the console for `Board-game checks passed`. Run this check after manual data edits. Existing tests have caught stale expected purchase order and BGG rank values.

For a local preview, serve the directory with `python3 -m http.server 8731` and open `http://127.0.0.1:8731/index.html#test`. Add `?v=N` before `#test` when reopening after an edit to avoid a cached copy.

## Recommendation guidance

Support recommendations with collection data rather than a poll of options. Check direct evidence about a specific game before applying category averages. Distinguish liking a game from repeatedly playing it, and lead with play counts rather than ratings (see the ratings caveat above). When the user decides against a recommendation, record that in the game's evidence and move on without reopening the decision.
