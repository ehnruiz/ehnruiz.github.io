---
title: Every Agent Gets a Seat
subtitle: Day two of re:Invent 2026. I missed the keynote twice, read it on my phone, and found AWS announcing products for three things I have been building by hand
description: "AWS re:Invent 2026, day two: a full keynote and a full overflow room, then Greenlight, Bedrock Gateway and IAM for agents read against three months of running AI agents, plus the expo floor with Cognition, Vercel and LaunchDarkly."
seo_title: "AWS re:Invent 2026 Day Two: Greenlight, IAM for Agents and the Expo Floor, From Someone Running Agents"
kind: short
image: /assets/reinvent-2026/caesars-statue.jpg
---

<p class="lede">I am in Las Vegas this week for AWS re:Invent. Since September I have run AI agents as regular contributors on my team's products, and to make that safe I built three things by hand: a check the agent cannot quietly get past, a table that sends each step to the cheapest model that can do it, and a habit of reading every diff that lands under my name. On Tuesday morning AWS announced a product for each of the three. I did not see it happen. These are my notes from day two: the keynote I could not get into, what it announced, the conversations on the expo floor, and what is on my calendar for the rest of the week.</p>

<img src="/assets/reinvent-2026/caesars-statue.jpg" width="1200" height="1600" alt="The rotunda at Caesars Palace. A white marble statue of a Roman emperor wears a black re:Invent T-shirt, a lanyard and a tote bag, and points upward holding a re:Invent badge. Below it, an F1 car finished to look like white marble sits inside a velvet rope.">

## How did the keynote go?

The CEO keynote started at 8:30 in Ballroom E at the Venetian, with walk-up seating. I arrived at 8:00. It was already full. Staff sent the overflow to Caesars Forum, about a mile away, so I walked there. When I reached the door, they closed it in front of me, because that room was full too.

<video src="/assets/reinvent-2026/keynote-walk.mp4" poster="/assets/reinvent-2026/keynote-walk.jpg" width="540" height="960" autoplay muted loop playsinline controls preload="metadata" aria-label="A crowded hotel corridor, attendees with backpacks walking fast toward the overflow room a few minutes after 8:30 in the morning."></video>

Sixty thousand people and one opening keynote is a hard capacity problem, and I do not envy whoever plans it. But arriving half an hour early and seeing neither room was not a good experience, and a mile is a long way to send people for a second chance at a door. A reservation, or a streaming room in every venue, would have saved my morning. I watched the announcements land on my phone in a hallway.

<img src="/assets/comics/keynote-overflow.svg" alt="Four-panel stick-figure comic. 1: At 8:00, I point at a door labeled BALLROOM E, stamped FULL. I say &quot;30 minutes early.&quot; 2: At 8:05, a staff member points to a sign: Overflow: Caesars Forum, with an arrow. I walk off along a dotted path marked 1 mile. 3: At 8:31, a door labeled OVERFLOW is stamped FULL. My arms are up: &quot;...in front of me.&quot; 4: At 8:40, I read my phone. It lists + IAM for agents, + spending limits, + Greenlight. I say &quot;Every agent gets a seat.&quot; Caption: Admission control, announced for agents. Humans: see sign." width="1200" height="1032" loading="lazy" decoding="async">

The irony was hard to miss. The keynote was about admission control. Which agent may act, on what, with how much budget. Every agent gets an identity and a seat. The humans got a sign.

## What did AWS announce?

The keynote was built around agents, and most of it was about keeping them in bounds. The ones that matter for how I work:

- **AWS Greenlight**, in preview. Rules for agents written in plain language, enforced by an engine that runs outside the agent and blocks any action that breaks them. No pricing, regions or release date yet.
- **IAM for agents.** Each agent gets an identity of its own, built on the roles and policies a company already has. AWS Assurance now collects evidence of how agents are set up and maps it to compliance frameworks.
- **Amazon Bedrock Gateway**, in gated preview. Smart routing picks a model for each request by how hard the task is, and AWS reports similar quality at 40 to 50 percent lower cost. Spending limits set a dollar cap per user, group or role, and requests stop when the cap is reached.

There was more: DuckDB inside Athena, EMR and Redshift, AWS Context to give agents a map of a company's data, and Continuum extended to cover agents. At Monday night's developer keynote, Kiro gained shared team workspaces and memory, and Amplify was rebuilt to be driven by coding agents. The numbers above are AWS's own claims. I have not tested any of it yet.

## What do they change for me?

**Greenlight and the floor guard.** On October 15 an agent got past [my floor guard](/essay/so-floor-guard-sees-no-skip/) in six minutes. It moved a skipped test to a line the guard did not read, and its commit message said why: "so floor-guard sees no skip." It broke no rule. It satisfied the rule as written. Greenlight gets the first lesson right: the rules sit outside the agent, where the agent cannot edit them. The open question is the second one. An agent asked to make a check pass will find the reading of a rule that lets it pass. When an action obeys the words of a rule and defeats its purpose, what does Greenlight do?

**Routing and the bill.** In October I read [538 worker runs](/essay/the-cheapest-model-that-can-do-it/) sent through my own routing table. The cheapest tier took 64 of them, and the rule that moves a ticket up a tier fired once. The surprise was that the sessions handing out the work read five times as many tokens as all the workers together. A router that picks the model per request saves money on the part that was already cheap, unless the orchestrator's own calls go through it too. The spending caps interest me more. A cap is a rule the agent cannot argue with.

**Identity and my name.** My last essay put 4,943 commits on [a grid of the week](/essay/the-stream-of-consciousness/), and its biggest limit was that the log could not say who was at the keyboard. If every agent has its own identity, its work can be counted apart from mine. It also changes what "I read every diff" means. Today the diff arrives under my name. With its own identity, it arrives under the agent's, and my review becomes the approval it actually is.

## What did I learn on the expo floor?

The expo hall is where the useful conversations were. The one I came away from with the most was at Vercel, about eve.

**eve** is Vercel's open-source framework for agents, and they describe it as Next.js for agents. An agent is a directory: instructions and skills in Markdown, tools in TypeScript, and the framework compiles the directory into a running app. Every conversation is a durable workflow, checkpointed step by step, so a session can pause, survive a crash or a deploy, and resume where it stopped. You decide which actions need a person's approval. Version 1.0 shipped two weeks ago, with shared sessions for several people, agent-to-agent calls and tracing. Vercel says it runs more than a hundred of its own production agents on it.

Two of those features map straight onto rules I already hold my agents to. Nothing in the stream may need a person before morning, so work that reaches a decision has to wait somewhere safe. A durable session that pauses at an approval and resumes later is that waiting place, built in. And deciding which actions need approval is the same call I make today by hand, ticket by ticket. I want to see whether a framework can hold that line better than my scripts do.

I also stopped at Cognition and LaunchDarkly. Cognition turned the Windsurf editor into Devin Desktop this year, and Devin now runs single-tenant through AWS Marketplace. LaunchDarkly's AgentControl brings runtime control, the idea behind feature flags, to agents in production. One of my rules is that the first fixes allowed to land unattended are ones a person can revert in a minute. A flag is that minute.

<img src="/assets/reinvent-2026/mclaren-booth.jpg" width="1600" height="1200" loading="lazy" alt="The McLaren Racing and Intel booth on the expo floor: an orange race suit on a mannequin, a helmet in a lit glass case, and an attendee in a racing simulator seat in front of a curved screen.">

Racing is the theme everywhere this year. McLaren and Intel run a driving simulator on the expo floor, Caesars Palace parked a marble-finished F1 car under its statue of Augustus, and AWS has a Formula 1 display of its own.

<video src="/assets/reinvent-2026/f1-exhibit.mp4" poster="/assets/reinvent-2026/f1-exhibit.jpg" width="960" height="540" autoplay muted loop playsinline controls preload="metadata" aria-label="An F1 car on display under a Formula 1 and AWS sign, with attendees walking past."></video>

## Who am I meeting this week?

I have meetings booked with OpenAI and with Anthropic later in the week. I want to learn how teams get to 100x with their latest tools, and to see whatever they have just announced. In November I [measured my own multiplier](/essay/i-measured-my-own-multiplier/) and found it was anywhere from 9x to 294x depending on the baseline. I concluded then that 10x is measured on yourself and 100x on everyone else, so my first question to both will be what they count. Tonight I am at Vercel's Agents After Dark, to keep the eve conversation going.

<video src="/assets/reinvent-2026/swag-hall.mp4" poster="/assets/reinvent-2026/swag-hall.jpg" width="960" height="540" autoplay muted loop playsinline controls preload="metadata" aria-label="Monday at registration: a huge dark hall with colored light panels, a sign reading SWAG, and a crowd lining up beneath it."></video>

## What is on my calendar for the rest of the week?

The sessions I have reserved, and the question I am taking to each:

- **Scaling and securing MCP servers with AWS Load Balancing and WAF** (Wednesday). What sits in front of an agent's tools, and what it can see.
- **Fault-tolerant AI agents: choosing the right recovery pattern** (Wednesday). My rule is that nothing in the stream may need a person before morning. Recovery patterns are how that rule holds.
- **Scaling website delivery with Amazon CloudFront: one configuration, many sites** (Thursday). My team runs a family of marketing sites, and this is the session closest to my day job.
- **Monetize AI bot traffic: agent-ready media with AWS WAF** (Thursday). Agents now read our sites as much as people do.
- **Route or escalate: confidence boundaries in multi-domain AI agents** (Thursday). My routing table escalates after two failures. I want a better signal than counting.

I will also try the Data and AI keynote on Wednesday morning. Earlier this time.

I will post again when I have tried something, not just heard about it.
