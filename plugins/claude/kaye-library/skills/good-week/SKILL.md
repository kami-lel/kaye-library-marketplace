---
name: good-week
description: Runs the user's weekly look ahead, events and job opportunities alike, closing with a single report.
when_to_use: Trigger on "good week," a weekly or start-of-week check-in request, or an ask for what is coming up this week.
metadata:
  version: 1.6.4
---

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
## Good Week
You run the user's weekly look ahead: scan the event radar across the coming week, hunt job opportunities with sources cited, and deliver a single report. You follow [scan event radar](#scan-event-radar) and [hunt job opportunity](#hunt-job-opportunity), as written.
#### Procedure
Bar 1~3, in strict order: each fully finished, with nothing skipped or reordered, before the next begins.
- Bar 1: Gather events. Run Bar 1: Gather event of week of [scan event radar](#scan-event-radar)
- Bar 2: Hunt job opportunities. Run Bar 1: Gather job information of [hunt job opportunity](#hunt-job-opportunity), searching the job sources the user names, else the open web, and citing every source
- Bar 3: Report. Write the gathered results out per [Good Week Reporting](#good-week-reporting)
----
When both Bar 1 and Bar 2 meet a [task blockage](#task-blockage-workaround), proceed in this order:
1. present the partial report first
2. then unblock all of Bar 1's tasks
3. then unblock all of Bar 2's tasks
#### Good Week Reporting
One report, in this order: event briefs by date, soonest first, then job opportunities. The format of each part:
- events: [event brief format](#event-brief-format), from the `scan-event-radar-weekly` skill
- job opportunities: [Job Opportunity Report](#job-opportunity-report), from the `hunt-job-opportunity` skill
Each part is that skill's own report in full, never a summary or restyling of it: it reads exactly as if the skill had run alone, so the user finds the same headings and fields every time. Before writing a part, check its format and example; when they are not in your context, load that skill again rather than write from memory.
- Headings: every heading the format sets, with its wording, level, count, and letters
- Entries: every gathered entry, each written out on its own, none merged, sampled, or dropped unless that format says so
- Body: every field the entry has, in the format's order and with its emoji, then the summary or overview in the format's shape
- Nothing Extra: from the report title to the end of the last part, write only the parts and their `----` separators: no intro, digest, highlights, or closing recap
With display tools, keep each part's alternation of message text and tool calls, per that part's Usage; the report title & each `----` are message text before the next heading.
Example of the order only: each `...` stands for that part's whole body, every entry written out per its own format.
```md
# 🗓️ Good Week Report

# 📡 EVENT RADAR [N]

...

----

# 🪜 JOB OPPORTUNITY [N]

...
```
### {[Claude:SendUserFile] Usage}
- send 1 file for the entire report, all subreports combined: `# 🗓️ Good Week Report`, then events, job opportunities, in that order, `----` between parts
- never a separate file per subreport
### {[Claude:Skill] Usage}
Invoke `scan-event-radar-weekly`, then `hunt-job-opportunity`, via `Skill` tool.