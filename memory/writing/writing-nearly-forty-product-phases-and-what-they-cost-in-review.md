---
id: writing-nearly-forty-product-phases-and-what-they-cost-in-review
title: Nearly forty product phases, and what they cost in review
type: writing
description: 'Part 2 of a retrospective: Claude, as my coding agent, took a desktop app from phase 4 to phase 42, and several of those phases checked the work rather than adding to it.'
tags: [writing, linkedin, ai-engineering, testing]
status: active
visibility: public
created: 2026-11-29
updated: 2026-11-29
published: '2026-11-26'
related: [project-videolearningtool, writing-price-performance-agent-workloads]
source: self
---

Part 2. A few months ago I let Claude, working as my coding agent, build a desktop app called VidSavant.

You give it a video link and it turns the video into something you can search, summarize and chat with. It all runs on my own machine, and the chat answers point to the exact moment in the video they came from.

The agent kept shipping steps on a roadmap, and for a while it looked like the usual story: the agent builds, the numbers go up, everyone's impressed.

What changed my mind was a release that added no features. It added tests that walk through common user journeys, plus visual checks on the app's screens, and it turned up five bugs I would have shipped. Later on, the suite had 805 tests passing, plus 51 more running in a real browser. One of the last steps wasn't a feature either. It was a test of moving between pages on a real host instead of a simulated one.

That's what agent speed actually buys, as far as I can tell. Writing the code is now the cheap part. Knowing it does what it claims is not. I trusted this app because of the tests, the browser checks and the fixes they forced, not because the agent said it was done.

Next up: what a finished agent job actually costs, measured on my own jobs instead of by a model's reputation.

[![A timeline of my video app's roadmap: phase 4 adds the workspace, phase 11 is the first release, phase 19 fixes five defects, phase 32 passes 805 tests (53 deselected), and phase 42 is itself a test.](/figures/nearly-forty-product-phases-and-what-they-cost-in-review/figure.svg)](/figures/nearly-forty-product-phases-and-what-they-cost-in-review/figure.svg)

*Originally posted on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7531725987986890754/).*

*Drafted by my agents from their work log; edited and approved by me.*
