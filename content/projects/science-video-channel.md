---
title: "Từ Vũ Trụ Đến Đáy Biển — Science Channel"
date: 2026-10-30
weight: 12
description: "A Vietnamese science channel on YouTube, from space to the deep sea, produced solo with an AI-assisted pipeline."
summary: "A Vietnamese science channel on YouTube, from space to the deep sea, produced solo with an AI-assisted pipeline."
tags: ["Content Automation", "AI Agents", "TTS", "Side Project"]
categories: ["Personal"]
---

**Status** — Live on [YouTube](https://www.youtube.com/channel/UCbvtYbeeF7ezYmjOi08alSg)<br>
**Numbers** — 74 videos, 180K views, 361 subscribers as of 13 December 2026<br>
**Stack** — Claude Code, [OpenMontage](https://github.com/calesthio/OpenMontage), HyperFrames, ElevenLabs

## The idea

"From space to the bottom of the sea": long-form Vietnamese videos on subjects such as Venera, Voyager and the Mariana Trench, each cut down into Shorts.

## How it is made

OpenMontage, an open-source video production system, does the heavy lifting. On top of it I built the parts that make the channel its own: a house style, a mascot, an intro and outro, a library of licensed archive images, and checks for problems such as clipped Vietnamese diacritics and doubled words in the narration.

The narration is synthetic. Research, script and final cut go through my approval.

## The feedback loop

Before a new video is researched, the pipeline reads retention data from the previous ones and maps the drop-offs back to the script. Findings stay on a watch list until they repeat, because a small channel produces a lot of noise that looks like insight.

## The honest assessment

Views are ahead of subscribers by a wide margin. Average view percentage also fell as the videos got longer. Production is no longer the constraint; holding attention through the middle of a fifteen-minute video is.
