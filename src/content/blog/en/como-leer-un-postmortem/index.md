---
title: 'How to read a postmortem: what the internet''s biggest outages have in common'
summary: 'AWS, Cloudflare, Google Cloud and CrowdStrike each took down a big chunk of the internet in the last year and a half, and all four published what happened. Read together, they tell the same story: a small change, a bug that had been waiting for months, and a recovery harder than the outage itself. How to read a postmortem, and six patterns to look for in your own system.'
date: '2027-01-11'
draft: false
tags:
  - SRE
  - Postmortem
  - Reliability
  - DistributedSystems
  - SystemDesign
---

## Contents
- [The scene](#the-scene)
- [What a postmortem is (and isn't)](#what-a-postmortem-is-and-isnt)
- [How to read one: five questions](#how-to-read-one-five-questions)
- [Four outages, two minutes each](#four-outages-two-minutes-each)
- [The six patterns that keep coming back](#the-six-patterns-that-keep-coming-back)
- [There is no root cause](#there-is-no-root-cause)
- [How to use this in your own work](#how-to-use-this-in-your-own-work)
- [Where to keep reading](#where-to-keep-reading)
- [Conclusion](#conclusion)

## The scene
On October 20, 2025, you woke up and nothing worked: not Fortnite, not Snapchat, not your neighbor's Ring doorbell. By that same day the media had the explanation: "it was a DNS problem at AWS". And for almost everyone, that was the end of the story.

Three days later, AWS published [a very long document](https://aws.amazon.com/message/101925/) explaining what had happened, minute by minute. Very few people read it. That's a shame, because that's where the interesting part was: DNS was only the first symptom. The underlying problem was a latent race condition hidden in an automation system, and what made the outage last almost 15 hours wasn't DNS at all, but what happened **afterwards**, when they tried to recover.

That document is called a **postmortem**, and it's probably the best free learning resource in our industry. Companies that spend millions on reliability tell you, in detail, how everything broke. This post is a guide to reading them well, and a look at what four of the biggest recent outages have in common.

## What a postmortem is (and isn't)
A postmortem is the document written after an incident to answer three things: **what happened, why it happened, and what we're going to change** so it doesn't happen again.

What it is **not**: a report to find someone to blame. Google, which popularized the practice, insists it has to be [blameless](https://sre.google/sre-book/postmortem-culture/): you assume everyone acted in good faith with the information they had. The reason is practical. If writing a postmortem can get someone fired, people hide information, and a postmortem with hidden information is useless.

Most of them follow roughly the same structure, and each part answers a different question:

![The six sections of a postmortem and the question each one answers](/photos/postmortem-anatomy-en.svg)

The most common mistake is stopping at the summary. The summary tells you what happened. What's useful for your own work is in the why and in the timeline.

## How to read one: five questions
When I read a postmortem, I look for answers to these five questions, in this order.

**1. What changed?** Almost every incident starts with a change: a deploy, a config, a migration, a traffic spike. That's the **trigger**. It's easy to find, because it's usually in the first paragraph.

**2. What was already broken?** This is the important one. The trigger is almost never "the problem": it's the spark. What matters is why a small spark could burn everything down. Look for words like "latent", "never exercised", "assumption" or "limit". That's where the **latent conditions** are: bugs, limits or assumptions that had been sitting there for months, waiting for the right change.

**3. How long until they noticed, and how long until it was fixed?** Look at the timeline and measure the gaps. Three of them tell you a lot:

- **Detect:** from the start of the impact until someone finds out.
- **Understand:** from finding out until knowing what's going on.
- **Recover:** from knowing what's going on until everything is back to normal.

Detection is almost always fast. Understanding and recovering are what drag on. Look at Cloudflare's timeline from November 18, 2025:

![Timeline of the Cloudflare outage: detected in 3 minutes, almost 3 hours to understand and stop the problem](/photos/postmortem-timeline-en.svg)

The automated alert fired 3 minutes after the errors started. Excellent. But it was 3 hours before they stopped the file that was breaking everything. That gap is what's worth studying.

**4. Why was it so big?** A bug that takes down one server is a bad day. A bug that takes down every server in the world at the same time is a headline. The difference is the **blast radius**: how much of the system the change reached before anyone could stop it.

**5. Do the action items fix the cause or the symptom?** Every postmortem ends with a list of action items. Read them critically. "We fixed the bug" is a symptom. "Every change to critical binaries will be behind a feature flag, off by default" is a cause. Good action items change the system so that **the next** spark doesn't start a fire, not just this one.

## Four outages, two minutes each
To see the patterns, I picked four recent, public postmortems. All of them come from companies with world-class reliability teams. That's exactly the point.

### AWS, us-east-1 (October 19–20, 2025)
DynamoDB uses an automated system to maintain its DNS records: a **Planner** generates "plans" with the IPs that should be live, and several **Enactors** apply them. One of the Enactors got stuck retrying and ended up applying an **old** plan. Meanwhile, another Enactor applied the newest plan and, as cleanup, deleted the old ones... including the one the first Enactor had just applied. Result: the DynamoDB DNS record in us-east-1 was left **empty**.

The automation couldn't repair itself, and it took manual intervention. DynamoDB came back in about 3 hours, but the real trouble came next: the system that manages EC2's physical servers (DWFM) built up so much pending work that it went into what AWS calls "congestive collapse": retries timed out, got re-queued and never made progress. Launching new EC2 instances failed until 10:36 AM, and everything was over at 2:20 PM. ([AWS postmortem](https://aws.amazon.com/message/101925/))

### Cloudflare (November 18, 2025)
A permissions change on a ClickHouse database made a query start returning **duplicate rows**. That query builds a configuration file for the bot management system, which is regenerated every 5 minutes and pushed to the whole network. The file went over 200 features. The proxy had a limit of 200 (they were using about 60), and when it was exceeded, the Rust code panicked: `called Result::unwrap() on an Err value`.

Two details made it all more confusing. First, the permissions change was being rolled out gradually across the cluster, so some files came out fine and some didn't: the system kept going down and coming back every few minutes, which looked like an attack. Second, by pure coincidence, Cloudflare's status page (which isn't even hosted on their infrastructure) went down too. Part of the team thought they were under attack. ([Cloudflare postmortem](https://blog.cloudflare.com/18-november-2025-outage/))

### Google Cloud (June 12, 2025)
On May 29, Google added a new quota policy check to Service Control (the system that validates quotas and permissions across all its APIs). It was rolled out region by region, carefully. But the new code path was **never exercised** during that rollout, because it needed a specific policy to trigger it.

On June 12, someone inserted that policy. It had blank fields. The new code didn't handle that case, there was a null pointer, and the binaries went into a crash loop. Since that policy is replicated **worldwide within seconds**, everything went down together. They had a "red button" to turn that feature off, and it was fully rolled out within 40 minutes. But in us-central1, when thousands of tasks restarted at the same time, they all hit the same database without randomized backoff and overloaded it. That region took almost 3 hours to recover. ([Google's report](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW))

### CrowdStrike (July 19, 2024)
The most famous one. CrowdStrike pushed a content update (not code) to its security agent, which runs inside the Windows kernel. That update used field number 21 of a template for the first time. The code interpreting it only provided 20. Out-of-bounds memory read, blue screen, reboot loop.

The content validator didn't catch it because it had a bug of its own. The update reached **every connected machine at once** for 78 minutes (04:09 to 05:27 UTC), and Microsoft estimated [8.5 million devices affected](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/). Reverting the file was quick. Recovering the machines wasn't: many had to be booted by hand into safe mode, one by one, sometimes with the BitLocker key in hand. ([CrowdStrike RCA](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf))

## The six patterns that keep coming back
Put the four side by side and they start to rhyme:

![Matrix of six patterns against four outages: almost every pattern shows up in almost every outage](/photos/postmortem-patterns-en.svg)

**1. It was triggered by a data or config change, not a code deploy.** A quota policy, a features file, a content file, a DNS plan. All four went through some kind of check, but none went through the gradual rollout process that code gets. We treat configuration as if it were safe, when really it's code we don't compile.

**2. The bug had been latent for a while.** AWS's race condition was dormant in the automation. Cloudflare's 200 limit had been in the code for a long time. Google's code was deployed two weeks earlier. CrowdStrike's template had existed since February. None of these incidents was "created" that day: they were **activated** that day. Code running in production without failing doesn't mean it works: it may mean it has never run.

**3. The change reached everyone at once.** Google replicated the policy worldwide in seconds. Cloudflare pushed the file to the whole network every 5 minutes. CrowdStrike sent the update to every customer at the same time. If the change had first reached 1% of servers, the incident would have been a blip on a dashboard. AWS gets a "~" in the matrix because its outage was regional (us-east-1). But so many services depend on that region that the effect was almost global anyway.

**4. An assumption about the input was never checked.** "There will never be more than 200 features." "The policy fields will never be blank." "There will always be 21 inputs." All three assumptions were reasonable, and all three were false. Look at Cloudflare's first action item: hardening ingestion of **Cloudflare-generated** configuration files "in the same way we would for user-generated input". Having generated it yourself doesn't make it trustworthy. (AWS's "~": its check that the plan wasn't stale did exist, but it ran at the start and was out of date by the time the plan was applied.)

**5. Recovering cost more than breaking.** At AWS, DNS was fixed in 3 hours and the EC2 collapse lasted 8 more. At Google, the red button was out in 40 minutes and us-central1 took almost 3 hours because of the restart herd. At CrowdStrike, reverting took 78 minutes and fixing the machines took days. A system that goes down all at once and comes back all at once creates its own traffic spike. If you read my post on [why sites crash when tickets go on sale](/en/blog/rate-limiting-sala-de-espera), it's the same phenomenon, except the one attacking you is yourself.

**6. The diagnosis tools failed too.** Cloudflare's status page went down (by coincidence) and steered the investigation toward an attack. Google's was down for almost an hour, so customers had no information. When your monitoring, your status page or your emergency access depend on the same thing that broke, you're left in the dark exactly when you need light the most.

## There is no root cause
If you look for "the cause" of any of these incidents, you'll find several. Was Google's outage caused by the null pointer, the policy with blank fields, the missing feature flag, global replication, or the lack of backoff? The honest answer: all of it together.

There's a classic model from aviation and medicine that explains this very well, the **Swiss cheese model**. Each layer of protection in a system is a slice of cheese with holes. None is perfect. The incident happens when the holes in every slice line up:

![The Google Cloud incident as four slices of Swiss cheese with their holes lined up](/photos/postmortem-swiss-cheese-en.svg)

Richard Cook summed it up in a short text every developer should read, [How Complex Systems Fail](https://how.complexsystems.fail/): complex systems always run in degraded mode, with several latent failures living side by side, and serious incidents require **multiple** failures at once. Looking for a single root cause makes you fix one slice and leave the others with their holes exactly where they were.

That's why the best postmortems don't have a "Root cause" section but a "Contributing factors" one. And that's why good action items attack several layers at once. Google didn't stop at fixing the null pointer: it committed to putting feature flags on every change to critical binaries, making Service Control fail "open" (letting requests through instead of blocking them), propagating global data incrementally, and auditing backoff across all its systems.

## How to use this in your own work
You don't need to work at AWS for this to be useful. These are the questions I take away for any system, from an API with three endpoints to a platform with a hundred services:

- **Does your configuration have a gradual rollout?** If a change to a variable, a feature flag or a parameters table reaches every server at once, pattern 3 is waiting for you.
- **What happens if a file or a row that "never" comes in wrong, comes in wrong?** Look in your code for `unwrap()`, TypeScript's `!`, unchecked `.get()` calls, fixed-size arrays. Each one is an assumption.
- **When a dependency fails, does your service fail open or closed?** For a quota check, letting requests through may be better than blocking everything. For a payments check, it's the opposite. It has to be a decision, not an accident.
- **Do your retries have randomized backoff?** If a thousand instances restart together and all hit the database in the same second, the fix becomes the next incident.
- **Is there code in production that has never run?** An error path, a branch for a rare case, a feature waiting for a specific config. That code isn't tested just because it's in production.
- **Do your status page and monitoring depend on your own infrastructure?** If everything goes down, how do you find out, and how do you tell your users?
- **Do you have a red button?** Google had one and it saved them hours. A kill switch to turn off a feature without deploying is cheap to build and worth gold on the worst day.

And one habit: **read one postmortem a week.** It takes 15 minutes, and it's training for the day the incident is yours.

## Where to keep reading
- **[danluu/post-mortems](https://github.com/danluu/post-mortems):** a huge collection of public postmortems, grouped by type of failure. A good place to start.
- **[Cloudflare's blog, post-mortem tag](https://blog.cloudflare.com/tag/post-mortem/):** probably the best-written postmortems in the industry, with lots of technical detail.
- **[Postmortem Culture, from Google's SRE book](https://sre.google/sre-book/postmortem-culture/):** how to write them, how to review them, and why they have to be blameless.
- **[How Complex Systems Fail](https://how.complexsystems.fail/):** 18 points on why complex systems fail. A 10-minute read that changes how you think about incidents.
- **[AWS Post-Event Summaries](https://aws.amazon.com/premiumsupport/technology/pes/):** every public summary of major AWS events.

## Conclusion
Four different companies, with different stacks, in different years, and the postmortems tell almost the same story:

- **A small change**, almost always to configuration or data, not code.
- **A bug that had been waiting months** for that exact change.
- **Instant propagation** that turned a local error into a global one.
- **An assumption about the input** that nobody checked because "that will never happen".
- **A recovery harder than the outage**, because everyone coming back at once is another load spike.
- **Diagnosis tools** that depended on the thing that broke.

Next time a huge service goes down and the headlines say "it was DNS", wait a few days and look for the postmortem. DNS will be the first line. What's useful to you is in the rest.

**Thanks for reading, see you in the next one!** 👋
