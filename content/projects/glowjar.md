---
title: "Glowjar — Firefly III Client"
date: 2026-10-25
weight: 13
description: "A Flutter client for self-hosted Firefly III servers, with offline entry and Vietnamese-aware formatting."
summary: "A Flutter client for self-hosted Firefly III servers, with offline entry and Vietnamese-aware formatting."
tags: ["Flutter", "Dart", "Self-Hosted", "Side Project"]
categories: ["Personal"]
---

**Status** — In development · not yet released<br>
**Stack** — Flutter, Riverpod, Firefly III REST API

## Why

[Firefly III](https://www.firefly-iii.org/) is an excellent self-hosted finance manager with a web interface. Logging a coffee needs something faster than a web form. Glowjar is an independent client and is not affiliated with the Firefly III project.

## What it does

- Transactions, accounts, budgets, bills, piggy banks, recurring entries and reports against your own server
- Sign-in with OAuth 2 and PKCE, or a personal access token
- **Offline entry** — reads are cached, new entries are queued and synced when the server is reachable again
- **Statement import** — reads statement screenshots with an AI model into a chosen account
- Certificate pinning for servers with self-signed certificates
