---
layout: home

title: June Documentation & Platform Overview
description: Technical architecture, security hardening, and complete command reference for June, an invite-only Discord utility platform.

hero:
  name: "june"
  tagline: "Monitor websites, capture evidence, clean up shared content, and use temporary inboxes from Discord."
  actions:
    - theme: brand
      text: Find a task guide
      link: /guides/
    - theme: alt
      text: Command Matrix
      link: /commands/
    - theme: alt
      text: Request Access
      link: /commands/getting-started#how-to-request-access
    - theme: alt
      text: Dashboard ↗
      link: https://june.4ofl.dev/dashboard

---

<div class="vp-doc" style="max-width: 1040px; margin: 1.5rem auto 0; padding: 0 1.5rem;">

<LiveTelemetry />

## What is June?

June is an invite-only Discord app for technical work and everyday utilities.

- [Watch a website](/commands/watch) and get Discord alerts for changes to HTTP status, redirects, DNS, certificates, headers, or content.
- [Capture evidence](/commands/evidence) with source details, timestamps, hashes, and optional screenshots.
- [Sanitize content](/commands/sanitize) by removing tracking parameters, cleaning image metadata, or inspecting text for unusual Unicode.
- [Create a temporary inbox](/commands/tempmail) and read incoming mail through June.

User installs require an approved Discord account. Server installs require an approved server and expose commands according to the configured installation and access rules.

> [!TIP]
> Ready to onboard or invite June to your account? Read the **[Getting Started & Access Guide](/commands/getting-started)**.

---

## Architecture at a Glance

June runs on Node.js 22 with Discord.js for Discord interactions and Express for the website, dashboard, and status API. SQLite stores access rules, preferences, reminders, receipts, watch targets, and temporary inbox leases. Stalwart stores the mail and June reads it on request using JMAP.

```mermaid
flowchart LR
    Discord["Discord clients"] <-->|Interactions and notifications| Core["June"]
    Core <-->|Reads and writes| DB[("SQLite in WAL mode")]
    Core <-->|JMAP over HTTPS| Stalwart["Stalwart mail server"]
    Dashboard["Web dashboard"] <-->|Discord OAuth and JSON API| Core
```

Use [data controls](/commands/data) to inspect, export, or delete the records June manages for your account. Mail retained by Stalwart follows the server's retention policy.

</div>
