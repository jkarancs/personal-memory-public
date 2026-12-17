---
id: writing-brakes-before-autonomy
title: Brakes before autonomy
type: writing
description: 'A retrospective episode: why I gave a team of AI agents spending limits, a kill switch and my approval before letting them build software on their own.'
tags: [writing, linkedin, agentic, ai-engineering]
status: active
visibility: public
created: 2026-12-17
updated: 2026-12-17
published: '2026-12-17'
related: [project-tiered-agentic-development-platform-design-phase, writing-cutting-agent-cost, writing-price-per-finished-task, project-workspace-development-graph-workflow]
source: self
---

Part 4. AI agents can keep working while nobody watches. That's the appeal of handing them work, and it's also the worry.

An agent left alone can keep spending money and changing code with nobody checking whether any of it is going well. So before I let a team of agents build software on their own, I built the brakes.

I did it in a system made for trying this safely. In it, AI agents with different roles build software together: one plans the work, another writes the code. It's called AgentBosun, and it's public on my GitHub (link in the first comment).

The first things I built into it weren't clever features. They were the brakes: spending limits, and a kill switch that stops a run outright. The agent that writes code works in a sandbox, a sealed-off box with its network switched off. And no plan goes ahead until I approve it.

My design also had a dashboard and approvals from my phone. Those stayed on the drawing board at that stage; the brakes went in first.

Stopping a run taught me something, too. When one run was killed partway through, the record of what it had spent was lost along with it. Runs tend to get stopped exactly when the most money is in flight, so now each cost is written down first, and the record survives a kill.

Then came the real test: did it all hold up with several agents working through tasks together? They finished three tasks out of three for $0.48. Three tasks is a small test, and one check on the cost record was still open at the end. I'd rather say that than round it away.

Next up: how my agents keep track of their work, and how I give feedback as the work progresses.

If you're about to hand real work to AI agents, I'd build in the same order: a spending limit, an off switch, and a point where a person says yes. Then give them more freedom. Autonomy came second here, which is also how I'd want it in a car.

[![A flow of how each task ran: a plan, my approval, a coding agent working in a sealed-off sandbox, and a check against the spending limit.](/figures/brakes-before-autonomy/figure.svg)](/figures/brakes-before-autonomy/figure.svg)

*Originally posted on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7539336135907508224/).*

*Drafted by my agents from their work log; edited and approved by me.*
