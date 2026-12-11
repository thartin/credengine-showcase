# CredEngine

**Be heard on the issues that matter to you, with every word approved by your own people.**

By **Adam Hatefi** · [Owrang Solutions](https://owrang.io/solutions/) · In private beta, by invitation, at [cred.owrang.io](https://cred.owrang.io)

> This is a showcase repository. It describes the product and how it is built; the source code is private and is not included here.

---

## What it is

A small nonprofit, a public-affairs firm's client, or a business usually has something worth saying and no communications department to say it. The openings are there: a public comment period closing next week, a hearing on its issue, a reporter covering its topic, a news story it could add expert context to. Nobody on staff has time to watch for them all, rank them, and write for each platform.

CredEngine reads what governments publish on your issues, along with the news and events around them, then drafts the responses you choose, in your own voice and from your own material. A person on your team approves everything before it goes out.

CredEngine is a product of Owrang Solutions, the software division of Owrang Company. It is sold on its own, and customers sign in with the same Owrang Solutions account that opens its sister product, [Polletter](https://github.com/thartin/polletter-showcase).

## Who it's for

| | |
|---|---|
| **Organizations** | Advocacy groups, associations and nonprofits taking part in the policy decisions that affect the people they serve. |
| **Public-affairs firms** | Each client has a workspace of its own, which keeps that client's positions, accounts, approvals and records apart from every other client's. The firm assigns its people to each client and can ask a client's own people to approve what goes out in the client's name. |
| **Businesses** | Suggestions drawn from what affects the company's industry and the places where it operates, plus campaigns for products that have nothing to do with policy. |

## What it does

| | |
|---|---|
| **Find** | Watches for openings: comment periods, hearings and other government proceedings (read straight from Polletter's library of official documents), conferences and calls for speakers, events, news outlets, grant programs, partners' campaigns, and the organization's own inbox. |
| **Suggested actions** | Every morning, ranks the openings where the organization could speak and explains why each one fits its work, then routes each to the right team member. A dashboard and a Monday email show what matters this week. |
| **Write** | Drafts posts, press releases, op-eds, comment letters and testimony in the organization's voice, from a member's own material (a voice memo, a document or a few typed lines). Every draft passes through a house writing guide before anyone sees it. |
| **Check** | Runs three checks on every draft: facts, consistency with the positions the organization has recorded, and risk. A draft can be approved only when all three pass, and the database itself enforces that. A flag goes away only when the draft is revised or a person reviews it and signs off. |
| **One message, every platform** | Writes one message, adapts it for each platform, checks that every version still means the same thing, and asks for a single approval. |
| **Campaigns** | Once a team approves a campaign's plan, CredEngine writes a playbook for it and prepares its posts and emails over the weeks it covers. It publishes each one only after a person has approved it. |
| **Paid ads** | A campaign's ad plan (budget, dates, platforms, audience, and each ad's words and image or video) is approved once. CredEngine then runs only the approved ads, shifts money toward what works, pauses what doesn't, and never passes the budget or the end date. Each platform bills the organization directly. |
| **Publish** | Posts text, images and video only through each platform's official API, within daily read and write limits: Bluesky, Threads, X, Instagram, Facebook, LinkedIn and Reddit. |
| **Engage** | Surfaces the replies and conversations worth answering each day, with a one-line reason for each, drafts responses for approval, and keeps contacts, coalition partners and reporters together. |
| **Outreach** | Sends one-to-one emails from each member's own mailbox and keeps track of the people the organization works with. |
| **Press** | Helps with responding to breaking news, booking broadcast appearances, and releasing reports. |
| **Media** | Keeps a media library of the organization's clips, images and video, and lets members use their own AI chat app's image and video tools on it. |
| **Your own chat app** | Teams that work in an AI chat app can connect it to CredEngine and work from there. Every approval still happens on CredEngine's own pages. |
| **Remember** | Keeps an archive of everything published and a "position book" of what the organization has said on each issue, so past work is reused and stays consistent. Also tracks events, partners, results and the organization's own newsletter. |

## How it works

```mermaid
flowchart LR
  F["Find<br/>proceedings, news,<br/>events, inbox"] --> R["Suggested actions,<br/>ranked and explained"]
  R --> W["Draft in the<br/>organization's voice"]
  W --> C["Three checks<br/>facts · consistency · risk"]
  C --> A{"One human<br/>approval"}
  A --> P["Publish through<br/>official APIs"]
  A --> AD["Paid ads within<br/>the approved budget"]
  A --> O["Outreach from the<br/>member's mailbox"]
  P --> E["Engagement<br/>and results"]
  AD --> E
  O --> E
  E -- "what worked" --> R
  B[("Archive and<br/>position book")] <--> W
```

## Principles it's built on

- **A person approves everything.** Nothing is posted, sent, replied to or advertised without approval from the right person on the team: each post, each reply, and each campaign's ad plan and its ads.
- **Official APIs only.** No scraping. Every platform is read and written through its documented interface, within limits set in configuration.
- **The AI drafts; code decides.** Models that read outside content have no tools and return structured answers only. A model may propose where ad money goes, but code applies it, inside the approved budget. Reach and spend figures come from the platforms, never from a model.
- **CredEngine never holds ad money.** Each platform bills the organization's own payment method for what it spends.
- **Issue-ad rules respected.** An ad about a social issue runs only on a platform that confirms the organization is authorized for such ads. Where a platform refuses, it is left out, with the reason shown.
- **Each workspace's data is its own.** One organization, or one firm's client, can never read another's records. The keys to connected mailboxes, social and ad accounts are kept where no browser can read them, and every sign-in is confirmed with a code from an authenticator app.
- **Kept apart from Polletter's newsletters.** CredEngine reads Polletter's government documents, but nothing an organization does in CredEngine ever reaches a Polletter newsletter.

## Built with

CredEngine runs on the Owrang Solutions platform it shares with Polletter (the account, sign-in, organizations and roles, one billing page, background jobs and the library of government documents), with its own data, pages and address.

| Layer | Tools |
|---|---|
| Web app | Next.js (App Router, TypeScript) on Netlify |
| Database | Supabase: Postgres with row-level security |
| Background jobs | Trigger.dev |
| AI | Anthropic's Claude API |
| AI chat apps | CredEngine's own MCP server |
| Platforms | Official APIs for Bluesky (AT Protocol), Threads, X, Instagram, Facebook, LinkedIn and Reddit, and their ads APIs; Gmail for outreach |
| Voice memos | Google Cloud Speech-to-Text |
| Media | A Python media service on Google Cloud Run |
| Billing | Stripe |

## How it's kept trustworthy

CredEngine is built under the same process as Polletter: a written specification, automated guards that are each proven to catch the defect they guard against, an adversarial review of every batch, an independent checkpoint at the end of every phase, database changes rehearsed locally and checked read-only against production before they go live, and deploys that are read back to confirm what is running. Every platform connection is tested against that platform's documented responses before it touches a live account.

## Where it stands (December 2026)

- **In private beta, by invitation,** at [cred.owrang.io](https://cred.owrang.io), for organizations, public-affairs firms and businesses.
- **Built:** everything described above. Paid ads are built and tested against each platform's documented responses, and switch on as each platform grants access to its ads API.
- **Next:** learning from how each post actually performed, a style guide for each organization and client, editing a member's own raw video for each platform, explainer videos, and more platforms.

---

### About this repository

This repository contains no source code. The CredEngine name, product and code are proprietary.
Copyright © 2026 Owrang Studios Inc. All rights reserved.
Questions or a demo: [owrang.io/contact](https://owrang.io/contact/)
