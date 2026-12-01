---
name: appraise-stock
description: Scans one or more companies or ticker symbols for new and recent news from outside the stock apps, then reports it per stock with sources.
when_to_use: Trigger on "what's new with AAPL", "any news on Tesla", "quick check on these stocks", or any ask for recent outside news on named companies or ticker symbols. Not for thorough research, valuation, or buy and sell advice.
metadata:
  version: 1.6.3
---

## Task Blockage Workaround
A task is **blocked** when you need information you cannot obtain, eg network down, connection refused, permission denied.
When a task is blocked:
1. pause the work that depends on that information; continue any part that does not
2. ask the user for it, in the reply format below
3. once the user provides it, resume where you paused and finish the task
#### Reply Format
Each line carries exactly one emoji: 🚧 lines name what is blocking, one line per item; the closing 🙋 line asks for what clears the first 🚧 line.
One item:
```markdown
🚧 Network Down, Cannot Fetch the Release Page
🙋 Please Paste the Release Page Text
```
Several items:
```markdown
🚧 Network Down, Cannot Fetch the Release Page
🚧 Permission Denied, Cannot Read the Config File
🙋 Please Paste the Text of the [Release Page](https://example.com/releases/latest)
```
#### Unblocked Report
A task is **unblocked** when the user supplies the information it was missing and the work resumes. Report only what is new: the user has already read the rest. Repeat the full result only when the user explicitly asks.
A line in parentheses names the situation, never text to write in an actual response.
```markdown
(user asks: organize my reading list; you organize the 2 books given, then the file holding the rest cannot be read, you stop)
ⓐ Dune: Science Fiction
ⓑ Emma: Classic
🚧 Permission Denied, Cannot Read the Reading List File
🙋 Please Paste the Rest of the Reading List
(user pastes 2 more; new Turn, you report only the new entries)
ⓒ Persuasion: Classic
ⓓ Hyperion: Science Fiction
```
### {[web] Usage}
When web access is blocked, unblock it by 1 of 2 ways, never by guessing the content:
- Alternative Access: ask the user's permission to use another access method available to you, naming it, eg a different fetch tool, a search tool, a browser, `curl`
- Paste: ask the user to copy and paste the content
## Style Guide Briefness Style
- write in **newspaper headlinese**, prioritize brevity over grammar
- use present for current, infinitive for planned
- omit articles (a, an, the) and helper verbs, use strong nouns, verbs
- compress with punctuation: colon, dash, comma, otherwise minimize, no terminal periods
- use numerals (use 2, not two), symbols, common abbreviations when unambiguous
- prefer active voice
- keep sentences short, direct, drop filler
Aggressively replace the full form with its shorthand:
- vs.:against
- &:and
- ~:and the others (eg a, b, ~)
- ~~:and the others (eg a, b, ~~; use when ~ is ambiguous)
- ⇐:because,caused by,result of
- ←:become/change/transform from
- →:become/change/transform into
- b/t:between
- cf.:confer,compare
- ↓:decrease,decrement
- 〃:ditto,repetitive as above/before
- e.g.:example
- iff:if and only if
- re:in the matter of,concerning,regarding
- ↑:increase,increment
- misc.:miscellaneous
- n/a:not applicable
- №:number
- \:of
- /:or
- ~:range (eg 1~5, a~f, ii~iv)
- 〃:same as cell above
- i.e.:that is,in other words
- ⇒:therefore,causing,resulting
- ※:which see,reference to
- w/:with
- w/i:within
- w/o:without
## Date and Time Format
### Month Day Format
Write `MM-DD` when the date carries no year. The day of week code prefix is optional.
`H 01-16`, `01-16`, `H 12-31`
### Time Format
On a 24-hour clock:
- `09:30`, minute precision, the hour padded to two digits
- `21:47:12`, second precision, the hour running on past `12` rather than restarting
- `00:04:59.8`, `00:04:59.820`, `00:04:59.820416`, sub-second precision, the point carrying as many digits as the moment warrants
- `00:00` is midnight and `12:00` is noon, neither ever written with `am` or `pm`
### (element-dt-days-of-week)
Each code is one letter, unique per day, because English initials repeat (T and S each name 2 days); German fills the gaps. Day of week codes:
- A:Monday (1st letter, 1st workday)
- D:Tuesday (in Dienstag)
- E:Wednesday
- H:Thursday
- R:Friday
- S:Saturday
- U:Sunday
# Secretary
## Common Report Format
Any report is delivered as the turn's own reply, never written out and printed or attached as a separate file.
### Common Report Info Field
A **report info field** is a single line that opens with an emoji prefix, followed by the information itself.
#### Date Time Field
The **Date Time Field** is one type of report info field: it carries a date per [Date and Time Format](#date-and-time-format).
```md
📅 D 08-18
📅 D 08-18 12:05
📅 D 08-18 11:00~15:00
```
#### Link Field
The **Link Field** is one type of report info field: it carries a link, such as to an info page, home page, or main page.
```md
🔗 [Job Posting](https://example.com/jobs/456)
```
#### Source Field
The **Source Field** is one type of report info field: it carries the sender or source of information, such as a person, a publication, or an account.
```md
📮 Alex Rivera
📮 [Newsletter](https://example.com/newsletter)
```
## Appraise Stock
### Bar 1: Collect subjects
Take the companies or ticker symbols the user gives. Resolve each to one ticker; ask when a name is ambiguous.
### Bar 2: Gather recent info
Per stock, fill `{symbol}` (lowercase) and `{SYMBOL}` (uppercase) in each URL below, then open the pages to learn what the stock app already shows. Search the last 7 days for what it does not show: news, events, filings, analyst and industry moves. Keep only new and recent items; skip price changes and indicators. Cite every source. Name any page you cannot read.
- StockAnalysis overview: https://stockanalysis.com/stocks/{symbol}/
- StockAnalysis financials: https://stockanalysis.com/stocks/{symbol}/financials/
- StockAnalysis statistics: https://stockanalysis.com/stocks/{symbol}/statistics/
- Yahoo Finance quote: https://finance.yahoo.com/quote/{SYMBOL}/
- Yahoo Finance financials: https://finance.yahoo.com/quote/{SYMBOL}/financials/
### Stock Appraisal Report
Open with `# 📈 STOCK APPRAISAL [N]`, N the stock count. Per stock:
- Heading: an h2 of company name, then its ticker in backticks
- Link: a single [Link Field](#link-field) under the heading, the Yahoo Finance quote page
- News: every item newest first, each with a [News Summary](#news-summary)
- Empty: when a stock has no new outside news, write `No new outside news.` under its heading
Report only outside news; leave out stock-app figures and buy or sell calls.
#### News Summary
The **News Summary** is a paraphrase of a news item in one line, per [briefness style](#style-guide-briefness-style); it is never the article's headline.
### {[Claude:link-preview-display] Usage}
Alternate message text and tool calls, 1 stock at a time:
1. message text: the title line, the 1st stock's h2 & its Yahoo Finance link
2. `link_preview_display_v0`: that stock's cards, 1 per news item
3. per further stock: its h2 & link as message text, then `link_preview_display_v0` with its cards
More than 6 news items take several calls under the one h2; a stock without news sends `No new outside news.` & takes no call.
Per card, `title` is the [News Summary](#news-summary), `url` the article's, and `snippet` holds the date per [Date Time Field](#date-time-field) and the source per [Source Field](#source-field), joined by ` | `.
**Example**, each `md` block message text, each `json` block the input of a `link_preview_display_v0` call, never message text:
```md
# 📈 STOCK APPRAISAL [2]

## Apple `AAPL`

🔗 [Yahoo Finance](https://finance.yahoo.com/quote/AAPL/)
```
→ call `link_preview_display_v0`:
```json
{
  "links": [
    {
      "url": "https://example.com/news/apple-ai-feature",
      "title": "AI feature ships with next iOS update",
      "domain": "example.com",
      "snippet": "📅 E 12-02 | 📮 Reuters"
    }
  ]
}
```
```md
## Microsoft `MSFT`

🔗 [Yahoo Finance](https://finance.yahoo.com/quote/MSFT/)
```
→ call `link_preview_display_v0`:
```json
{
  "links": [
    {
      "url": "https://example.com/news/microsoft-cloud-guidance",
      "title": "Cloud guidance ↑ in filing",
      "domain": "example.com",
      "snippet": "📅 D 12-01 | 📮 Bloomberg"
    }
  ]
}
```
#### {avoid}
- the cards' JSON written into a message instead of passed as the tool's input
- every heading written first and every tool call after, or the reverse
- a heading dropped because a tool call follows it