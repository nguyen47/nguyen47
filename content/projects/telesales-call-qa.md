---
title: "Automated QA for Telesales Calls"
date: 2026-08-22
weight: 2
description: "Scoring every telesales call against a compliance rubric, with playable evidence behind each finding and a person making the final decision."
summary: "Scoring every telesales call against a compliance rubric, with playable evidence behind each finding and a person making the final decision."
tags: ["Insurance", "Speech to Text", "LLM", "Compliance", "POC"]
categories: ["Enterprise"]
---

**Client** — general insurer, Southeast Asia<br>
**Role** — Solution architect and hands-on builder<br>
**Status** — Working pre-sales demo<br>
**Stack** — Next.js, SQLite, Deepgram, DeepSeek

## The problem

Quality teams listen to a sample of calls. In regulated sales, the call that matters is often one nobody sampled. Scoring everything is now affordable; the harder part is producing a score that a compliance officer and the agent being scored will both accept.

## What I built

- **A real pipeline** — recordings are transcribed with speaker labels, then scored from the transcript against a versioned rubric
- **Evidence on every flag** — each finding links to a timestamp you can play
- **Human override and coaching** — a reviewer can overrule the machine, and a flagged call becomes a coaching task with an owner
- **Rubric history** — a field-level comparison shows what was being measured when a call was judged

The same rubric also governs a WhatsApp assistant. A bot allowed to promise what an agent would be flagged for is a compliance hole with a friendly interface.

## The design decision that mattered

The system declines to score what it cannot verify. Low-confidence calls go to a person instead of receiving a plausible number.

## What was harder than expected

**Speaker labels.** Utterance-level diarisation takes a majority vote, so a customer's short reply could be filed under the agent. In a compliance tool that means blaming the wrong person. Labels now come from word-level diarisation.
