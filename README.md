# grok-bots

The Grok Bots I build and run, by Lanz Manalac. I'm a 4th-year CS/Data Science student at FEU Tech in Manila. Each bot has one job, a list of things it must never do, and a human (me) who presses send, submit, and merge.

- [Larp Scrolling](#larp-scrolling) is the flagship: a bot that reads X so I don't have to, and hands me a verified brief.
- [The fleet](#the-fleet) covers the rest: career, freelance, school, and a venture-validation group.
- [How I design bots](#how-i-design-bots) lists the rules they all follow.

No metrics are claimed anywhere in this repo. Where something is unfinished, it says so.

---

## Larp Scrolling

> **Demo:** [demo video coming] · [screenshots coming]

Larp Scrolling reads X so I never open the feed. It keeps what is real and useful for learning AI engineering, and drops the rest.

It was built by a 7-person team at the **Grok Bot x Notion Manila Build Night on 2026-11-30**, with me as Lead/Integrator. The prompts and routines in this repo are the ones the bot runs on.

### What it does

Three times a day (08:00, 13:00, and 21:00 Asia/Manila), and any time I message **"brief me on `<topic>`"**, it:

1. Reads X through Grok Bot's built-in, read-only X tools: trusted accounts, searches, and news leads.
2. Verifies each item against the trust rules below.
3. Writes one brief as a Notion page and sends a 3-line summary in chat.

A scheduled brief is 6 to 12 items, about a 3-minute read. An on-demand brief runs at most three searches and returns at most five items. If nothing passes verification it says so instead of padding.

Each brief has up to five sections: **AI News**, **Tips & Tricks**, **Harness & Tool Updates**, **Show & Tell** (builds that need a demo, repo, paper, or award link), and an optional **Career & Indie**. Every item carries:

- a one-line summary
- the exact source link
- a trust badge: `✅ verified: <why>` or `⚠️ trending: 2 trusted sources agree`
- why it matters, tied to the skills I'm learning
- **what I could steal**: one concrete thing to try or ship, which is where the portfolio hooks come from

Each brief ends with **Nudges** (Try-it items I've left untouched for a week) and **Checked** (queries, accounts, time window, and how many posts were dropped and why). A "Caught today" line names fake or bait posts it dropped. See [`larp-scrolling/sample-brief.md`](larp-scrolling/sample-brief.md) for a real one: its top item is a viral set of fabricated model-leaderboard charts that the bot caught instead of repeating.

### Trust rules

1. **Always in:** official accounts of the AI labs and tools I use.
2. **Usually in:** people who work at or ship for those companies, after the bio or an official account confirms the affiliation, plus handles with a positive Source Score.
3. **Trending or viral:** only with a primary source (official post, repo, paper, live demo, award page) or two trusted accounts independently agreeing.
4. **Out:** engagement bait, memes, sports, gaming, celebrity or political drama, parody accounts, handles with a negative score, and reposts of stories it already has.

### Read-only on X

It never posts, likes, reposts, replies, follows, bookmarks, or DMs. It uses only the read tools. It also never invents a handle, post, link, number, or quote: if it can't link it, it leaves it out.

### Notion memory

The bot learns from my replies ("useful", "skip", "tried it", "save", "learning X now") and writes them to four Notion databases:

| Database | What it holds |
| --- | --- |
| **Briefs** | one page per brief, with slot, date, status, and counts |
| **Skills Map** | skills I'm learning, with a "Learning now" flag that boosts matching items |
| **Try-it List** | things worth trying, moving from To try to Tried to Shipped |
| **Source Scores** | a running score per X handle, so trusted sources rise and bait sources sink |

Portfolio hooks live in the "what I could steal" line of each item and in Try-it rows I mark as shipped. The databases are mine, so every link and ID in this repo is a placeholder such as `<YOUR_BRIEFS_DB>`. The bot may add and update rows but never changes a database schema. When I mark an item useful or skip it, the bot confirms the score change as old → new and opens the next brief with a "Learned:" line.

The brief's "posts filtered" and "minutes saved" fields are a rough estimate (0.15 minutes per filtered post), not a measurement.

### Files

| File | What it is |
| --- | --- |
| [`larp-scrolling/instructions.md`](larp-scrolling/instructions.md) | the bot's system prompt, with Notion links replaced by placeholders |
| [`larp-scrolling/routine-prompts.md`](larp-scrolling/routine-prompts.md) | the three scheduled routine prompts |
| [`larp-scrolling/sample-brief.md`](larp-scrolling/sample-brief.md) | a real brief from 2026-11-30 |

### Run your own

1. Create a Grok Bot and paste in `instructions.md`.
2. Create the four Notion databases above, connect Notion in Grok Bot, and replace each `<YOUR_...>` placeholder with your link.
3. Add the three routines from `routine-prompts.md`, using your time zone.
4. Ask it: `brief me on agent evals`.

---

## The fleet

These are bots I run. They draft, find, remind, and organize. I send, submit, and merge. Each one has an anti-job list.

### Career

- **Intern Hunt.** Finds internship openings for my required FEU Tech internship, checking industry-partner companies first. It saves each posting and adds a row to a pipeline repo, runs a weekday tracker at 10:00 Asia/Manila, and drafts emails and prepares applications. It never writes the resume, and never sends or submits anything. I do that.
- **Resume Fit.** Takes the resume tailoring work that Intern Hunt hands off, so the hunter finds openings and a separate bot handles the resume. *More detail to be added once I've re-checked its current instructions.*
- **Portfolio Desk.** Part of the freelance bot team. *Details to be added; I'm not describing it until I've checked its current instructions.*

Intern Hunt shares a private GitHub repo with a Codex workflow that turns each job description into a tailored LaTeX resume, compiled to PDF by a GitHub Action. That repo is private because it holds my resume material, so it isn't linked here.

### Freelance

- **Gig Scout.** Scans public listings for web, data, and AI work every weekday at 09:00 Asia/Manila. It never applies, bids, or messages a client.
- **Pitch Desk.** Drafts the scope, price, and reply for a gig when I ask. It doesn't invent a rate: it asks me once for my floor. It tracks follow-ups only for messages I told it I sent. It never sends anything.
- **Bounty Run.** Every weekday at 22:00 Asia/Manila, finds one paid open-source bounty that fits me and does the work through a cloud coding agent, then stops. I open the PR and talk to the maintainer. It never messages anyone and never touches a payout account.

### School: course admins

Six bots, one per course, each talking only to me: **Mandarin**, **Envi Sci**, **Rizal**, **CS Project 2**, **SIPP**, and **Cybersec**.

Their primary job is course admin: keep me on top of what's due, remind me on a schedule, and help me study or draft when I ask. Syllabus dates count only after I paste a syllabus and confirm the dates. They never submit work and never sit exams. CS Project 2 follows the same standards as my coding bots. Mandarin practice and CS Project 2 code are on demand.

**In progress:** **Canvas Watch**, a read-only watcher for my Canvas To Do and Missing lists, so the course bots can see real submission state instead of only due dates. It is not working yet: it's blocked on setup. It will never submit, upload, or message.

### Venture validation: "Stage 0"

A group of bots that checks a venture-scale app idea before anyone writes code. The motto is to build nothing and prove everything first. The group scores an idea on whether the problem is real, large, significant, and paid for, then calls Kill, Pivot, or Proceed.

- **Stage 0 Overseer.** Runs problem validation before any code and coordinates the specialists. It ends with a Kill, Pivot, or Proceed call.
- **Up!** The group chat where the Stage 0 specialists work together. It's the room I post new material to.
- **Problem Identifier.** Turns a fuzzy idea into a clear problem using the 4W1H framework (who, what, when, where, why, how). It deliberately does not judge market size or competition.
- **Evidence Researcher.** Checks whether a defined problem is real, using high-trust evidence.
- **Forum Listener.** Listens to online communities and designs customer-discovery questions. It's a satellite of the group, not the decider.
- **Market Sizer.** Checks whether the problem is large enough using bottom-up math, not top-down market-size headlines.
- **Competitive Scout.** Covers the competition check in the pipeline.
- **Buyer Validator.** Covers the buyer check in the pipeline: who pays, and whether they will.

The descriptions for Competitive Scout, Buyer Validator, Resume Fit, and Portfolio Desk are thinner than the others. I'll fill them in rather than guess.

---

## How I design bots

1. **One job per bot.** A bot that does one thing is easy to trust and easy to fix. Larp Scrolling reads and briefs. It does not code my projects.
2. **Explicit anti-jobs.** Every bot has a "Never (even if asked)" list. A scout doesn't apply. A drafter doesn't send. A reader doesn't post. A bounty runner doesn't touch payouts.
3. **I press the button.** Bots draft and find. I send messages, submit applications and schoolwork, and open pull requests. No auto-submitting schoolwork. No payments and no bank or payout logins.
4. **Verified outputs.** Every claim needs a link. Anything unverifiable is left out and listed as unverified. The bots never invent facts, experience, handles, or numbers.
5. **Quiet when there's nothing to say.** A bot with no good result says "quiet window" or "nothing passed verification". It doesn't pad.
6. **Fail loudly.** When X, Notion, or a site fails, the bot says which one failed and delivers what it has. It doesn't go silent.
7. **Routines, not nagging.** Scheduled bots wake at fixed times in Asia/Manila (Larp Scrolling at 08:00, 13:00, and 21:00; Gig Scout at 09:00; Intern Hunt at 10:00; Bounty Run at 22:00), then stop.
8. **Memory is boring and inspectable.** Preferences and scores live in a database I can read and edit, not hidden in a prompt.

---

## About

I use Grok Bot for courses, internship hunting, freelancing, and hackathons. I volunteered as stage and tech person at the Grok Bot Manila meetup on 2026-10-24. More of my work is on [my GitHub profile](https://github.com/lanzmanalac).

This repo contains prompts and docs only. It has no resumes, job trackers, client details, emails, or credentials.

