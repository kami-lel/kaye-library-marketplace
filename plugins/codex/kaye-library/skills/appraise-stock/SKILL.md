---
name: appraise-stock
description: Scans one or more companies or ticker symbols for new and recent news from outside the stock apps, then reports it per stock with sources.
when_to_use: Trigger on "what's new with AAPL", "any news on Tesla", "quick check on these stocks", or any ask for recent outside news on named companies or ticker symbols. Not for thorough research, valuation, or buy and sell advice.
metadata:
  version: 1.6.4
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
Close every report with a [Turn Progress Dispatch](#turn-progress-dispatch):
- Shape: 1~3 lines, each 1~2 symbol prefixes and a short [Title Case](#letter-case-title-case) summary of where the report leaves the user
- Place: after the report, never inside it
- Combined Report: a report that is 1 part of a larger report has no dispatch of its own; the larger report closes with 1
Example, after a finished Good Morning report:
```md
🏁 Good Morning Report Delivered
```
### Common Report Info Field
A **report info field** is a single line that opens with an emoji prefix, followed by the information itself. Write 1 field per line, and omit a field that has no information.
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
Open with `# 📈 STOCK APPRAISAL [N]`, N the stock count. Report only outside news: no stock-app figures, no buy or sell calls.
Per stock:
- Stock Heading: an h2 of company name, then its ticker in backticks
- Quote Link: 1 [Link Field](#link-field) under the stock heading, to the Yahoo Finance quote page
- News: every item, newest first
- No News: when a stock has no new outside news, write `No new outside news.` under its heading
- Unread Pages: name any page you could not read in 1 line at the end of that stock
Per news item:
- News Heading: an h4 holding its [News Summary](#news-summary)
- Field Format: each report info field follows [Common Report Info Field](#common-report-info-field)
- Date: per [Date Time Field](#date-time-field)
- Source: per [Source Field](#source-field), the bracket text the outlet, linked to the article
Example:
```md
# 📈 STOCK APPRAISAL [2]

## Apple `AAPL`

🔗 [Yahoo Finance](https://finance.yahoo.com/quote/AAPL/)

#### AI feature ships with next iOS update

📅 E 12-02
📮 [Reuters](https://example.com/news/apple-ai-feature)

## Microsoft `MSFT`

🔗 [Yahoo Finance](https://finance.yahoo.com/quote/MSFT/)

#### Cloud guidance ↑ in filing

📅 D 12-01
📮 [Bloomberg](https://example.com/news/microsoft-cloud-guidance)
```
#### News Summary
The **News Summary** is a paraphrase of a news item in one line, per [briefness style](#style-guide-briefness-style); it is never the article's headline.