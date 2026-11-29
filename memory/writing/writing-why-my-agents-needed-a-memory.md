---
id: writing-why-my-agents-needed-a-memory
title: Why my agents needed a memory
type: writing
description: 'Part 1 of a retrospective: how an argument about what AI agents should not load turned into a memory store for my own agents, and a personal site drawn from the same store.'
tags: [writing, linkedin, knowledge-base, agentic]
status: active
visibility: public
created: 2026-11-29
updated: 2026-11-29
published: '2026-11-24'
related: [writing-post-ai-knowledge-base, project-memoryhub, project-videolearningtool]
source: self
---

This past year I've done a lot with AI, and one thing was missing: looking back on the path and sharing the journey with you. So my agents prepared some memories to reflect on, and they'll become a series of posts that I'll publish regularly from now on.

Part 1: Teaching AI agents what not to load is often worth more than giving them access to everything.

An agent that re-analyzes the same code every session pays twice, in tokens and in time. Context is expensive; well-structured knowledge compounds. And one of the core components of any agentic system is a well-written memory store.

So I started building one. Not a bigger context window (the amount of text a model can take in at once), but a store of Markdown files, each with a header that is validated before the file is written. The store itself is private. The engine that runs it is public on my GitHub, and it's called MemoryHub (link in first comment).

MemoryHub serves the store to agents over MCP, the open protocol AI tools use to call outside services. AI agents built the engine from written, multi-phase specs, and one of its tools hands an agent a bundle of the memories relevant to its task. Instead of rereading files, the agent can simply ask, and search in several ways.

Then the same store got a second reader. I planned a personal site in seven phases, with a public export of the store as its single content source, and it went live on July 6. The site keeps no content of its own. Every page is drawn from the export, so it's really just another way of reading the memory.

Next up: a desktop app my coding agents built phase by phase, and what that pace costs in review.

As for what not to load: this post started from a journal, not from rereading the code.

[![A flow from my coding agents to a memory store they query, then to the store's generated public export, then to my personal site, which draws every page from that export.](/figures/why-my-agents-needed-a-memory/figure.svg)](/figures/why-my-agents-needed-a-memory/figure.svg)

*Originally posted on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7531001217628594176/).*

*Drafted by my agents from their work log; edited and approved by me.*
