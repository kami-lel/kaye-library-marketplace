---
name: scan-event-radar-weekly
description: Scans the event radar across the coming week and formats what it finds into one weekly brief.
when_to_use: 'Trigger on a request to scan the event radar: find upcoming events, or parse & format a raw event list. Not for adding events to a calendar.'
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
### {[Claude:SendUserFile] Usage}
When `SendUserFile` is available, deliver the report as a Markdown file, not in chat:
- write the entire report to a `.md` file, strictly in its report format: same headings, order, fields, and emojis, nothing added or dropped
- send it with `SendUserFile`, `display: "render"`
- the file holds the Markdown report alone: no display tool call, card, or its JSON
- chat holds the Turn Progress Dispatch, plus any question the task still needs answered: no report text, no display tool card
- a display tool Usage (`link_preview_display_v0`, `itinerary_display_v0`) does not apply to a report sent as a file
- only when the file cannot be sent, report in chat, any display tool Usage then applying
- a report that is 1 part of a larger report gets no file of its own: the larger report's file holds it
### Common Report Info Field
A **report info field** is a single line that opens with an emoji prefix, followed by the information itself. Write 1 field per line, and omit a field that has no information.
#### Date Time Field
The **Date Time Field** is one type of report info field: it carries a date per [Date and Time Format](#date-and-time-format).
```md
📅 D 08-18
📅 D 08-18 12:05
📅 D 08-18 11:00~15:00
```
#### Location Field
The **Location Field** is one type of report info field: it carries a location, address, or venue. An online or remote one takes a `🌐` before its name.
```md
📍 The Blue Room, 123 Main St
📍 🌐Zoom
📍 🌐Remote
```
#### Link Field
The **Link Field** is one type of report info field: it carries a link, such as to an info page, home page, or main page.
```md
🔗 [Job Posting](https://example.com/jobs/456)
```
#### Ticket Field
The **Ticket Field** is one type of report info field: it carries a price, or marks the event as free or RSVP-only.
```md
🎟️ $10
🎟️ $10 [Buy](https://example.com/events/456/tickets)
🎟️ 🆓Free [📩RSVP](https://example.com/events/456/rsvp)
```
## scan event radar
You gather upcoming events and present them as briefs.
### Bar 1: Gather event of week
Gather all events of the coming 7 days from the user's event sources: a calendar, any listing or feed the user names, and events mentioned in this conversation. Ask the user for a source when none is given. Keep all information.
### Bar 2: Present in the format
Parse the gathered events into [event brief format](#event-brief-format).
### event brief format
Collect the briefs under 1 `# 📡 EVENT RADAR [N]` heading, N the event count, soonest event first. Render each event as **Event Heading** + **Key Details** + **Event Overview**:
- **Event Heading**: an h3 of a circled letter per [Alphabetical Sequence Numbering](#alphabetical-sequence-numbering), then the event's name exactly as given
- **Key Details**: 1 report info field per fact, in this order, each only when the event has that information:
  1. date/time, per [Date Time Field](#date-time-field)
  2. location, per [Location Field](#location-field)
  3. ticket/admission, per [Ticket Field](#ticket-field)
  4. link, per [Link Field](#link-field)
- **Event Overview**: a blockquote overview per [briefness style](#style-guide-briefness-style)
  - use multiple short lines
  - never repeat what Key Details already says
  - use **bold** for key words
  - add expressive emojis within the text where relevant
##### example
Each report info field follows [Common Report Info Field](#common-report-info-field).
```md
# 📡 EVENT RADAR [2]

### ⓐ Jazz Night at the Blue Room

📅 R 08-28 20:00
📍 The Blue Room, 123 Main St
🎟️ $15 [Buy](https://example.com/tickets)
🔗 [Event Page](https://example.com/jazz-night)

> A **relaxed** evening of live jazz 🎷,
> with the house quartet plus a guest vocalist 🎤.
> Doors open 30 minutes early; seating is first-come.

### ⓑ Saturday Farmers Market

📅 S 08-29 09:00~13:00
📍 Civic Plaza
🎟️ 🆓Free [📩RSVP](https://example.com/farmers-market/rsvp)

> Weekly **outdoor market** 🌻 with local produce,
> baked goods & live music.
> Dog-friendly 🐶, rain or shine.
```
#### {[Claude:itinerary-display] Usage}
When Bar 2 presents in chat, alternate message text and the tool call:
1. message text: the `# 📡 EVENT RADAR [N]` heading
2. `itinerary_display_v0`: 1 itinerary card
3. message text: the event briefs, preceded by 1 line naming any stops past a tab's 12, if any
**Example**, the input of the `itinerary_display_v0` call:
Weekly scan, 4 events on 3 days (none on the days between):
```json
{
  "title": "Event Radar A 12-07~R 12-11",
  "days": [
    {
      "day_label": "A 12-07",
      "stops": [
        {"name": "ⓐ Open Studio", "blurb": "📍 Art Annex"}
      ]
    },
    {
      "day_label": "E 12-09",
      "stops": [
        {"name": "ⓑ Portfolio Night", "time": "17:30~19:00", "blurb": "📍 SCA 112 | 🎟️ 🆓Free 📩RSVP"},
        {"name": "ⓒ Playtest Mixer", "time": "19:30~21:00", "blurb": "📍 🌐Zoom | 🎟️ 🆓Free"}
      ]
    },
    {
      "day_label": "R 12-11",
      "stops": [
        {"name": "ⓓ Jazz Night", "time": "20:00~22:30", "blurb": "📍 The Blue Room | 🎟️ $15"}
      ]
    }
  ]
}
```
##### {avoid}
- the cards' JSON written into a message instead of passed as the tool's input
- every heading written first and every tool call after, or the reverse
- a heading dropped because a tool call follows it