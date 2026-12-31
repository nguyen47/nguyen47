---
title: "Bid Framework on Claude Code"
date: 2026-09-23
weight: 11
description: "A spec-driven framework that takes a tender from raw documents to a submission package, with a person approving each stage."
summary: "A spec-driven framework that takes a tender from raw documents to a submission package, with a person approving each stage."
tags: ["Claude Code", "AI Agents", "Pre-Sales", "Automation"]
categories: ["Personal"]
---

**Status** — In use on my own bids · private<br>
**Stack** — Claude Code commands and subagents, Node.js standard library

## Why

Most of the work in a tender is not writing. It is keeping a requirement, an assumption, an estimate and a paragraph consistent while all four keep changing. A chat window is bad at that, because it forgets.

## How it works

Twelve stages run from intake and bid/no-bid through strategy, solution, estimate, draft and review to a frozen package. The interaction patterns are adapted from the open-source [GSD Core](https://github.com/open-gsd/gsd-core), repurposed from shipping code to answering tenders.

- **State lives in files** — a session can be cleared halfway through a bid without losing anything
- **Fresh context per agent** — the agent that simulates the client's evaluation panel is barred from reading our internal notes, so it scores only what the client would see
- **Scripts before judgement** — anything a deterministic check can catch, it catches, before a model spends effort on review
- **One source for effort** — man-days live in one place and changes propagate from there

## The rule I like most

A strong proposal that breaks a submission rule can be rejected unread. So every category of rule, from page limits to signatures, must resolve to *imposed*, *not imposed* or *unknown*, and an unknown must become a question or a written assumption. Silence is not a state.

## What it does not do

It does not decide whether to bid, and it does not own the margin. Those stay with people.
