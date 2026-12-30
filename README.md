# Ethan

An enterprise-grade solution to not owning a sefer.

**Production:** https://aribennett1.github.io/ethan/

## Background

Ethan and I learn Michtav Eliyahu for the first ten minutes of our chavrusa, followed by Gemara.

Ethan owns Michtav Eliyahu. I do not.

In accordance with DRY principles, we have opted to maintain a single physical instance of the sefer.

> **Ethan:** lol dry is not the reason.. more like cheap


## Architectural Evolution

| Version | Architecture | Reason for deprecation |
|---|---|---|
| v1 | Slack | Accidentally became aware of work. |
| v2 | Email / Google Drive | Chrome's default Google account was disabled, breaking image previews. |
| v3 | [Custom Chrome extension](https://github.com/aribennett1/google-drive-multi-account-fix) | Fixed image previews but introduced a regression in page navigation. |
| v4 | GitHub Pages | Naturally. |

At no point was purchasing another copy of the sefer considered a viable architectural solution.

## Features

- Left and right arrow navigation.
- Adjacent-page preloading.
- Persistent learning position across browser sessions.
- Responsive layout.
- Graceful degradation when browser storage is unavailable.
- Zero runtime dependencies.
- Zero Slack notifications.
- Zero additional physical sefarim.

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript
- GitHub Pages
- Ethan

> **Ethan:** i'm part of the tech stack lol

Ethan serves as the upstream content provider and represents a known single point of failure.

## Infrastructure

Hosting costs: $0/month.

Database: `localStorage`.

Content management system: Git.

Disaster recovery: Ask Ethan to resend the pictures.

## Non-Goals

- Replacing the Gemara portion of the chavrusa.
- Building a scalable digital sefarim platform.
- Introducing React.
- Checking Slack.
- Buying the sefer.

## Success Metrics

The primary KPI is ten uninterrupted minutes of learning Michtav Eliyahu.

Engineering time spent achieving those ten minutes is deliberately excluded from the calculation.

## Roadmap

- [ ] Learn the next page.
- [ ] Resist the urge to automate Ethan.

> **Ethan:** resist the urge to automate ethan???

- [ ] Learn mussar about the amount of time spent engineering a solution to learning mussar.

> **Ethan:** oy

