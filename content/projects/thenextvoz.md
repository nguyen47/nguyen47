---
title: "theNextVoz — Flutter Forum Client"
date: 2026-03-20
weight: 10
description: "A third-party mobile client for Vietnam's largest tech forum — live on the App Store and Google Play, built solo."
summary: "A third-party mobile client for Vietnam's largest tech forum — live on the App Store and Google Play, built solo."
tags: ["Flutter", "Dart", "Mobile", "Firebase", "Side Project"]
categories: ["Personal"]
---

**Status** — Shipped and live on both stores<br>
**Platforms** — iOS — [App Store](https://apps.apple.com/app/thenextvoz-community/id6760617755) · Android — [Google Play](https://play.google.com/store/apps/details?id=com.htknguyen.voz)<br>
**Stack** — Flutter, Dart, Riverpod, Drift, Firebase Cloud Messaging, HTML and RSS parsing<br>
**Site** — [thenextvoz.htknguyen.dev](https://thenextvoz.htknguyen.dev/)

## Why

VOZ is Vietnam's largest tech forum and it had no decent mobile experience. Reading it on a phone meant a browser, pinch-zoom and a lot of regret. So I built the client I wanted.

## What it does

- Mobile-optimised reading with full BBCode rendering, code highlighting and inline media
- Post, reply, react, quote, spoiler tags, image attachments
- Private messaging
- Push notifications for quotes, reactions and mentions
- Advanced search — by thread, user and date range
- Multi-account switching, bookmarks, drafts, dark mode, Vietnamese and English UI
- **Tạp chí** — a magazine-style front page built from the forum's RSS feeds
- **Highlights** — a weekly recap and AI summaries of busy threads, written once on my server and shared by every reader
- Home screen widgets for continue-reading and reading stats

## Engineering notes

The genuinely hard parts were not the UI:

- **No public API** — the app fetches forum pages and parses their HTML into models, with session and CSRF handling on top. A markup change on the forum is a breaking change for me
- **Push notification bridge** — building a VAPID/Web Push to FCM bridge so forum events could reach native devices
- **BBCode rendering** — a full parser and Flutter widget tree, because the forum's dialect includes custom tags no off-the-shelf package handles
- **Background traffic** — polling and feed refreshes are the requests nobody asked for, so they are throttled, stop when the reader goes idle, and sit behind a circuit breaker and a remote kill switch

## What running it taught me

In October 2026 the forum's administrators published traffic figures showing how much heavier mobile clients were than the web. Mine was part of that. I had designed around what a reader taps and underestimated everything the app does between taps. The background limits above came out of that report.

The other lesson was about scope. I built several in-app AI features, then removed all of them in 1.5.0. What remains is one shared digest instead of a model call per reader.

The app is unofficial, carries no advertising, and is funded by an optional tip jar.
