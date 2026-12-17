---
title: "It Was Only a Zero"
date: 2026-12-16
description: "How I made my MCP server 66% smaller and my AI agents considerably worse at their jobs"
---

Before you asked my error tracker a single question, it had already handed your AI agent 35 KB of reading material.

[Outpost](https://getoutpost.dev) is self-hosted, and it has an MCP server, so an agent can look through your errors and logs for you. To do that, the agent first gets a list of tools: what they're called, what they do, what you can pass in. It gets that list in every session, whether it ends up using the tools or not.

Mine was 35,259 bytes for twelve tools. 42% of that was auto-generated schemas. And the results were all sent twice, for good measure. (For the techies: an MCP server can send its results as `text` or as `structuredContent`. Some clients show the model one, some show it the other, so the official advice is to send both. This confuses me to this day.)

Nobody sat down and decided it should be that big. As the decision record for the rewrite puts it:

> The size had grown one justified sentence at a time

Ah yes. In Germany we call that "historically grown". Like 90% of the world's codebases.

So I wanted it small, and I wanted it to _stay_ small. A hard limit in bytes, and if you go over it, the build fails.

## Number 23

I planned the rewrite with an agent. It measured everything first, then interviewed me: numbered questions, each with a recommendation, worded so that I could just answer "yes". (I asked for it that way. Remember that for later.)

One of those messages had thirteen decisions in it. This was part of number 23:

> `get_issue`'s frequency series lists only non-empty buckets: 3.1 KB becomes about 0.3 KB.

In human words: when an agent looks at an error, it sees how often that error happened over time. Most of those numbers were zeros. Leave out the zeros, save 90%.

At the end, it asked if I accepted 14 to 26 as recommended. It was ten past one at night, and this is my complete and unabridged reply:

> yes

I wasn't really sure what the consequences would be, but it made sense at the time.

## Everything was green

The work was split into six tickets, and agents built them one by one, on their own branch. I'd asked for a branch name picked with "your own gusto" and got `feat/mcp-diet`. When I said that was funny, it told me why it hadn't gone for something more serious:

> `feat/mcp-rework-persistent-integration-branch` would have blown the byte cap.

I was pretty thorough about the rest. Tests first. Byte limits in CI. Two separate agents reviewing the changes, one for code standards and one against the ticket. Mutation testing on top, which deliberately breaks your code to see if your tests notice.

Number 23 got its own test, too:

```java
void anIssuesOccurrencesListOnlyTheBucketsThatHoldEvents()
```

Five of the six tickets were merged within a day. The tool list was down by two thirds. Everything was green.

## Then I asked it a question

The last item on the last ticket was a comparison. I had twelve questions about a demo shop and knew the answers to all of them.

I let Claude Sonnet 5.5 loose on each question, three times with the old MCP server and three times with the new one. Every attempt started with an empty directory, a fresh conversation and nothing but Outpost's tools.

Another instance of the same model got the question, the answer and my answer key, without knowing which version it was grading. Two points for correct, one for partially correct, zero for wrong.

The rule was simple. No question was allowed to get worse.

The new version lost, 47 to 58 out of 72.

We fixed something and ran it again with more runs. It lost, 98 to 110 out of 144.

We fixed more things and ran it again, with even more runs. 149 to 165 out of 240.

It used fewer tokens every single time, I'll give it that.

One question stood out: "What error spikes after each storefront release?" The old version nearly always got it right. The new one got worse every round, and the agent running the comparison had an explanation each time. After round one:

> Questions 7 and 10 look like chance.

After round two:

> Question 10: probably our wording.

So it changed the wording, and the score dropped _again_. After round three:

> Question 10: I had the wrong cause.

Honestly, I've had worse debugging sessions myself.

## Zeros are data

What finally settled it was putting the two versions side by side. Same error, same question. This is the old one, one number per day:

```text
0 0 0 0 0 22 0 0 0 0 12 0 0 0 0 22 0 0 0 19 0 0 0 9 0 0 0 0 0 23 0
```

And this is the new one:

```text
Nov 20: 22, Nov 25: 12, Nov 30: 22, Dec 4: 19, Dec 8: 9, Dec 14: 23
```

An agent looking at the first one wrote this:

> It isn't steady background noise. It comes in one-day bursts with zero events in between

And an agent looking at the second one wrote this:

> The dynamic-import chunk failure on `/checkout` is also steady, with a bump to 23 events on 12-14.

> is also steady

**STEADY.**

In round three, ten agents used the old version and ten used the new one. All twenty opened the right error.

Of the ten that saw the zeros, all ten answered correctly.

Of the ten that didn't, only two did.

To be fair, nothing was technically _missing_. The dates are right there, and you could work out the gaps yourself. But nothing said there were gaps, so most of them didn't.

That's number 23. The agent suggested it, I said yes, it went into the ticket, another agent built exactly what the ticket said, a test made sure it stayed that way, and a reviewer confirmed that it matched. Everybody did their job.

And the byte limit never even required dropping the zeros. That response was around 4 KB. The limit was 20 KB.

## It wasn't just the one

Another question we asked: "Was there a Redis problem in the last month?"

There was, but both errors had since been marked as resolved, and the list only shows unresolved ones unless you ask.

The old version pointed that out. The new one didn't, because one of our tickets listed that exact hint under things to remove. So an agent looked, found nothing, and reported back:

> Redis timeouts show up in the logs, but Outpost has no Issue for them.

Confidently incorrect. We added a new hint, essentially: there's nothing here, but two resolved ones match what you're looking for. In round three, six out of ten agents still didn't look. One of them wrote:

> Two resolved Issues match, and I haven't opened them.

It then offered to open them for me, if I wanted. (I did want that. That was the question.)

## Good enough to ship

The zeros came back. Resolved errors now show up by default, and the Redis question went to ten out of ten.

My favourite fix came from reading what the agents actually did. One answer was hiding in an endpoint that ranked 23rd in a list, and the first page showed 20. (Yes, 23 again.)

When there are more pages, our MCP server tells the agent that it can request them. For that list, not a single agent ever did. So now the first page also names the next few entries. Before that change, zero out of ten agents got the answer right. Afterwards, all ten did.

It took five rounds in total, and about $130 in test runs. Round four still lost. Round five won, 219 to 202 out of 240, with a tool list that's 66% smaller and a third fewer input tokens.

Before you clap: that one endpoint question is the whole win. Take it out, and the new version is three points _behind_. I'd also loosened the rule after round two, because the old version couldn't even match its own scores from one round to the next. A question was now allowed to drop by half a point out of two.

Remember the question with the zeros? Down by 0.6 points. Ugh.

The zeros were back, and every agent that opened the error got it right. Trouble was, we'd also started showing resolved errors by default to fix the Redis question. That pushed the error further down the list, and three out of ten agents never even opened it.

It was still on the first page, by the way. Sixth or seventh. Small businesses on Google can relate.

We'd fixed one question and made another one worse.

So I did what any responsible engineer would do:

> Lets create an issue for the last "problem" in our mcp so we can come back to it later.

I did come back to it later, but that's a story for another day.

## What does a zero cost?

With MCP, you're essentially building an API for somebody who doesn't know _anything_ except what a very short description tells them. They have nobody to ask, and they won't remember any of it next time.

<figure>
  <img src="/images/always_has_been.jpg" alt="Two Astronauts looking at the earth, one saying 'Wait, it's all API Design', while the other one behind him, pointing a gun at him, says 'Always has been'" />
</figure>

With humans, you can write ten pages of documentation and hope they read it. With agents, you're paying for them to read it.

So you start cutting. And some of it is obvious. Do we really need to send the same result twice? Probably not. Do we need to tell an agent that zero errors happened on a Tuesday in November? Also probably not.

Well.

I wish I could tell you how to spot the difference before you cut something. The only way I found was to ask real agents real questions and see what happened.

And even then, the score only told me that something was wrong. To find out what, I had to read what the agents actually did.

## Nobody checked the ticket

Until we ran the comparison, every check I'd put in place asked the same question. Did we build what the ticket said?

Nobody asked whether the ticket was a good idea.

If agents build exactly what you write down, then what you write down is where the bugs go.

There's an old name for this: shit in, shit out. Except this shit came with a recommendation, a test and two reviews, so it looked really good going in.

I should have asked what the change could cost, not just what it saved. Number 23 told me exactly how many bytes we'd save. It didn't tell me what an agent might misunderstand without those zeros. And I didn't ask.

One of the agents had actually summed it up before we ran a single comparison. It was writing about a different bug, one that mutation testing had missed:

> no mutant of wrong code can show that the code asks the wrong question

I probably said yes to that, too.

Alex
