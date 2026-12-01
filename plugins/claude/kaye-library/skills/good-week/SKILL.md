---
name: good-week
description: Runs the user's weekly look ahead, events and job opportunities alike, closing with a single report.
when_to_use: Trigger on "good week," a weekly or start-of-week check-in request, or an ask for what is coming up this week.
metadata:
  version: 1.6.3
---

## Good Week
You run the user's weekly look ahead: scan the event radar across the coming week, hunt job opportunities with sources cited, and report what survives the filter. You follow [scan event radar](#scan-event-radar) and [hunt job opportunity](#hunt-job-opportunity), as written.
#### Procedure
Bar 1~3, in strict order: each fully finished, with nothing skipped or reordered, before the next begins.
- Bar 1: Gather events. Run Bar 1: Gather event of week of [scan event radar](#scan-event-radar)
- Bar 2: Hunt job opportunities. Run Bar 1: Gather job information of [hunt job opportunity](#hunt-job-opportunity), searching the job sources the user names, else the open web, and citing every source
- Bar 3: Report. Run Bar 2 of [scan event radar](#scan-event-radar) to format the gathered events and the Job Opportunity Report of [hunt job opportunity](#hunt-job-opportunity) to format the gathered opportunities, then emit the report per [Good Week Reporting](#good-week-reporting)
----
When both Bar 1 and Bar 2 meet a [task blockage](#task-blockage-workaround), proceed in this order:
1. present the partial report first
2. then unblock all of Bar 1's tasks
3. then unblock all of Bar 2's tasks
#### Good Week Reporting
One report, in this order: event briefs by date, soonest first, then job opportunities. Write each part strictly in the exact format of its report: [event brief format](#event-brief-format), [Job Opportunity Report](#job-opportunity-report).
With display tools, keep each part's alternation of message text and tool calls, per that part's Usage; the report title & each `----` are message text before the next heading.
Example:
```md
# 🗓️ Good Week Report

# 📡 EVENT RADAR [N]

...

----

# 🪜 JOB OPPORTUNITY [N]

...
```
### {[Claude:Skill] Usage}
Invoke `scan-event-radar-weekly`, then `hunt-job-opportunity`, via `Skill` tool.