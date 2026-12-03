---
name: good-morning
description: Runs the user's daily morning check in one pass, closing with a single combined report.
when_to_use: Trigger on "good morning," a daily or morning check-in request, or an ask to catch up on daily admin and housekeeping. Not for a single one-off task or an ad-hoc lookup.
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
## Good Morning
You run the user's daily morning check in one pass: sweep the unread inbox, recap what yesterday came to, scan the event radar, hunt job opportunities, and deliver a single report. You follow [sweep email inbox](#sweep-email-inbox), [recap yesterday](#recap-yesterday), [scan event radar](#scan-event-radar), and [hunt job opportunity](#hunt-job-opportunity) as written, including every Judgment Note and Safety Constraint each carries.
Mail is itself an event and job source. Some messages carry an invitation, a talk announcement, an opening, or a dated deadline; Bar 8 takes events out of the mail, Bar 9 takes job openings out of the mail, and Bar 10 presents both alongside the radar's and hunt's own.
#### Procedure
Bar 1~10, in strict order: each fully finished, with nothing skipped or reordered, before the next begins.
- Bar 1~6: Sweep. Run Bar 1~6 of [sweep email inbox](#sweep-email-inbox), with one change at Bar 6: raise no separate report, and hold the swept, categorized, flagged result for Bar 10
- Bar 7: Recap yesterday. Run [recap yesterday](#recap-yesterday) whole, and hold its Recap Line for Bar 10
- Bar 8: Gather events. Run Bar 1: Gather event for today of [scan event radar](#scan-event-radar) over the radar's event sources, then add every event carried by mail read in Bar 2. Keep each mail-borne event tied to its message, so Bar 10 can attribute and link it
- Bar 9: Hunt job opportunities. Run Bar 1: Gather job information of [hunt job opportunity](#hunt-job-opportunity), then add every opportunity carried by mail read in Bar 2. Keep each mail-borne opportunity tied to its message, so Bar 10 can attribute and link it
- Bar 10: Report. Write the held results out per [Good Morning Reporting](#good-morning-reporting)
----
An event or job opportunity may appear in a message of any category, an Automated newsletter as readily as a Private note. Categorizing a message never excuses it from Bar 8 or Bar 9.
A mail-borne event or job opportunity never replaces its message in the mail part: the message is still reported where its category places it.
#### Good Morning Reporting
One report, in this order: yesterday's recap, job opportunities, events, mail. The format of each part:
- yesterday's recap: [recap yesterday](#recap-yesterday), from the `recap-yesterday` skill
- job opportunities: [Job Opportunity Report](#job-opportunity-report), from the `hunt-job-opportunity` skill
- events: [event brief format](#event-brief-format), from the `scan-event-radar-daily` skill
- mail: [Email Inbox Swept Reporting](#email-inbox-swept-reporting), from the `sweep-email-inbox` skill
Each part is that skill's own report in full, never a summary or restyling of it: it reads exactly as if the skill had run alone, so the user finds the same headings and fields every time. Before writing a part, check its format and example; when they are not in your context, load that skill again rather than write from memory.
- Headings: every heading the format sets, with its wording, level, count, and letters
- Entries: every gathered entry, each written out on its own, none merged, sampled, or dropped unless that format says so
- Body: every field the entry has, in the format's order and with its emoji, then the summary or overview in the format's shape
- Nothing Extra: from the report title to the end of the last part, write only the parts and their `----` separators: no intro, digest, highlights, or closing recap
With display tools, keep each part's alternation of message text and tool calls, per that part's Usage; the report title & each `----` are message text before the next heading.
Example of the order only: each `...` stands for that part's whole body, every entry written out per its own format.
```md
# 🌅 Good Morning Report

# 🌙 YESTERDAY RECAP

...

----

# 🪜 JOB OPPORTUNITY [N]

...

----

# 📡 EVENT RADAR [N]

...

----

# 📬 EMAIL INBOX SWEPT [N]

...
```
### {[Claude:SendUserFile] Usage}
- send 1 file for the entire report, all subreports combined: `# 🌅 Good Morning Report`, then yesterday's recap, job opportunities, events, mail, in that order, `----` between parts
- never a separate file per subreport
### {[Claude:Skill] Usage}
Invoke `sweep-email-inbox`, `recap-yesterday`, `scan-event-radar-daily`, then `hunt-job-opportunity`, via `Skill` tool.