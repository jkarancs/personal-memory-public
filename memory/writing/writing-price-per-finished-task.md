---
id: writing-price-per-finished-task
title: Price per finished task
type: writing
description: 'A retrospective episode: what it costs to have AI agents finish a coding task, why starting on a cheaper model cut the bill by 70.5%, and the limit behind that number.'
tags: [writing, linkedin, llm, agentic]
status: active
visibility: public
created: 2026-12-15
updated: 2026-12-15
published: '2026-12-15'
related: [writing-cutting-agent-cost, project-tiered-agentic-development-platform-design-phase, writing-price-performance-agent-workloads]
source: self
---

Part 3. Picking an AI model by its reputation doesn't tell you what it will cost to get a particular job done.

AI models differ a lot in price, and the stronger ones charge more for every bit of text they read and write. If you hand work to AI, though, the number that matters is the price of a finished task: the job actually done, whatever it took to get there.

I wanted that number for my own work, so I built a system to measure it on. In it, AI agents with different roles build software together: one plans, another writes the code, and I approve each plan before the work starts. It's called AgentBosun, and it's public on my GitHub (link in the first comment).

One idea in it is simple. Start each coding task on a cheaper model, and move up to a pricier one only when it's needed. If the cheap model copes, the bill drops. On July 14, I compared that with sending every task straight to the pricier model, on the same 13 coding tasks.

Starting cheap cost 70.5% less, and both ways solved all 13.

The catch matters more than the number. The cheap model finished every task on its own, so the step up never ran once. Thirteen tasks is a small sample, and this test says nothing yet about what a failed first attempt costs. Calling it a success without saying so would hide its most important limit.

That's familiar territory from my decade of physics at CERN: a precise-looking result is only useful if you understand what the measurement can tell apart. Next up in this series: the brakes, meaning spending limits and a kill switch.

If you're choosing an AI model for your own work, that's what I'd take from it. Measure what a finished job costs on your real tasks, try the cheaper model first, and check that your test actually reached the case it was built for. A reputation is a starting point, not a price.

[![A bar chart of model spend scaled to 1,000 coding tasks: $45.339 when every task goes to the pricier model, against $13.374 when each task starts on a cheaper one. Both solved all 13 tasks tested.](/figures/price-per-finished-task/figure.svg)](/figures/price-per-finished-task/figure.svg)

*Originally posted on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7538611362760032256/).*

*Drafted by my agents from their work log; edited and approved by me.*
