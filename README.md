# CredEngine

**Be heard on the issues that matter to you, with every word approved by your own people.**

By **Adam Hatefi** · [Owrang Solutions](https://owrang.io/solutions/) · In private beta, by invitation, at [cred.owrang.io](https://cred.owrang.io)

> This is a showcase repository. It describes the product and how it is built; the source code is private and is not included here.

---

## What it is

A small nonprofit, a public-affairs firm's client, or a business usually has something worth saying and no communications department to say it. The openings are there: a public comment period closing next week, a hearing on its issue, a reporter covering its topic, a news story it could add expert context to, a company that needs what it sells. Nobody on staff has time to watch for them all, rank them, write for each platform, and learn from what worked.

CredEngine reads what governments publish on your issues, along with the news, conversations and events around them, then drafts the responses you choose, in your own voice and from your own material. It publishes, runs campaigns, edits video, pitches journalists and prospective customers, and measures what happened. A person on your team approves everything before it goes out.

CredEngine is a product of Owrang Solutions, the software division of Owrang Company. It is sold on its own, and customers sign in with the same Owrang Solutions account that opens its sister product, [Polletter](https://github.com/thartin/polletter-showcase).

## Who it's for

| | |
|---|---|
| **Organizations** | Advocacy groups, associations and nonprofits taking part in the policy decisions that affect the people they serve. |
| **Public-affairs firms** | Each client has a workspace of its own, which keeps that client's positions, style, accounts, approvals and records apart from every other client's. The firm assigns its people to each client and can ask a client's own people to approve what goes out in the client's name. |
| **Businesses** | Suggestions drawn from what affects the company's industry and the places where it operates, campaigns for products that have nothing to do with policy, and a pipeline for pitching other businesses. |

## What it does

### Find and decide

| | |
|---|---|
| **Find** | Watches for openings: comment periods, hearings and other government proceedings (read straight from Polletter's library of official documents), conferences and calls for speakers, events, news outlets, grant programs, partners' campaigns, and the organization's own inbox. |
| **Suggested actions** | Every morning, ranks the openings where the organization could speak and explains why each one fits its work, then routes each to the right team member. A dashboard and a Monday email show what matters this week. |
| **The 30-day briefing** | Each week, for each issue, what people have been saying about it, ranked by engagement and in their own words, with the other side's arguments. It is drawn only from sources read the way their owners allow, and it feeds the drafts, the campaign playbooks and the finders. |
| **Learns what works** | Reads each post's results (views, likes, replies, reposts, clicks and watch time) from each platform's own API a day, a week and four weeks after it goes out. Those results guide when to post, which past pieces to learn from, and what to write next. Every figure is the platform's own, never a model's estimate. |

### Write and check

| | |
|---|---|
| **Write** | Drafts posts, press releases, op-eds, comment letters, testimony and emails in the organization's voice, from a member's own material (a voice memo, a document or a few typed lines). Every draft passes through a house writing guide before anyone sees it. |
| **A style guide for each voice** | One style guide for each organization, firm and firm client, covering its look (logo, colours, fonts) and its voice (tone, terms to use and avoid). It can be uploaded or made by CredEngine, and it learns from the organization's own website and its past posts. |
| **Check** | Runs three checks on every draft: facts, consistency with the positions the organization has recorded, and risk. A draft can be approved only when all three pass, and the database itself enforces that. A flag goes away only when the draft is revised or a person reviews it and signs off. |
| **One message, every platform** | Writes one message, adapts it for each platform, checks that every version still means the same thing, and asks for a single approval. |

### Publish and run

| | |
|---|---|
| **Publish** | Posts text, images and video only through each platform's official API, within daily read and write limits: Bluesky, Threads, X, Instagram, Facebook, LinkedIn and Reddit. YouTube, TikTok, WordPress, Google Business Profile, Telegram, Discord and Medium are being added as each grants access. |
| **Campaigns** | Once a team approves a campaign's plan, CredEngine writes a playbook for it and prepares its posts and emails over the weeks it covers. It publishes each one only after a person has approved it. |
| **Recurring series** | A series is set up once, on the page or from a member's chat app: where its material comes from, how often, and on which platform. Once the series is approved on CredEngine's own page, each piece is made on schedule and published by itself unless a check holds it for a person. It has a one-click pause and stop, and a weekly email of what went out and what was held. |
| **Paid ads** | A campaign's ad plan (budget, dates, platforms, audience, and each ad's words and image or video) is approved once. CredEngine then runs only the approved ads, shifts money toward what works, pauses what doesn't, and never passes the budget or the end date. Each platform bills the organization directly. |

### Video and media

| | |
|---|---|
| **Video editing** | A member's raw footage stays in their own Google Drive or Dropbox. Their own AI proposes the edit as a list of cuts, captions and reframes, which code checks against strict rules before CredEngine's render service makes the finished cuts: wide, vertical and square. |
| **Explainer videos** | Animated 2D explainers, made by the AI on a member's own computer from a brief CredEngine writes. The script passes the three checks and approval, and the finished narration is compared with the approved script. |
| **One media view** | The organization's pictures, clips, video projects and their originals in one searchable list. Originals stay as links to the member's own files and are never copied. |

### Reach people

| | |
|---|---|
| **Engage** | Surfaces the replies and conversations worth answering each day, with a one-line reason for each, drafts responses for approval, and keeps contacts, coalition partners and reporters together. |
| **A journalist database** | National outlets, every U.S. daily and local weeklies in every state, with their journalists, beats and published contact details, read from each outlet's own staff pages and bylines and refreshed regularly. Beats are mapped to issue areas, so each organization finds the reporters covering its issues where it works. |
| **Press** | Pitches reporters, responds to breaking news, books broadcast appearances, and releases reports. |
| **B2B pitches** | For businesses and firm clients: describe the offer and the ideal customer, and a research assistant finds matching companies from their own websites, SEC filings and public registries, each with its reasons and sources. It then finds the right people to write to and drafts the emails. The template and recipient list are approved once, and any line written for one recipient is approved on its own. Approved emails go out from the member's own mailbox at a measured daily pace. Replies are sorted, and real ones reach the person. |
| **Outreach** | Sends one-to-one emails from each member's own mailbox and keeps track of the people the organization works with. |

### Work your way

| | |
|---|---|
| **Your own AI** | Teams that work in an AI chat app can connect it and do the day's writing, editing and planning there. CredEngine's own AI fills in only what is still unwritten close to its time. Every approval still happens on CredEngine's own pages. |
| **Remember** | Keeps an archive of everything published and a "position book" of what the organization has said on each issue, so past work is reused and stays consistent. Also tracks events, partners, results and the organization's own newsletter. |

## How it works

```mermaid
flowchart LR
  F["Find<br/>proceedings, news, events,<br/>inbox, 30-day briefing"] --> R["Suggested actions,<br/>ranked and explained"]
  R --> W["Draft in the organization's<br/>voice and style"]
  W --> C["Three checks<br/>facts · consistency · risk"]
  C --> A{"One human<br/>approval"}
  A --> P["Posts, series and video<br/>through official APIs"]
  A --> AD["Paid ads within<br/>the approved budget"]
  A --> O["Outreach and pitches<br/>from the member's mailbox"]
  J[("Journalist<br/>database")] --> O
  P --> E["Results and replies"]
  AD --> E
  O --> E
  E -- "what worked" --> R
  B[("Archive, position book<br/>and style guide")] <--> W
```

## Principles it's built on

- **A person approves everything.** Nothing is posted, sent, replied to or advertised without approval from the right person on the team: each post, each reply, each series, each pitch, and each campaign's ad plan and its ads.
- **Approvals never come from a chat.** A member's AI can draft, edit and plan, but it can't approve. The database itself refuses an approval that comes through a chat connection.
- **Official APIs only.** No scraping. Every platform is read and written through its documented interface, within limits set in configuration. Websites are read politely: under an honest name, respecting robots.txt and each site's pace. A site that refuses is skipped, never worked around.
- **The AI drafts; code decides.** Models that read outside content have no tools and return structured answers only. A model may propose an edit or where ad money goes, but code checks it and applies it within fixed rules and the approved budget. Results come from the platforms, never from a model.
- **Contacts are never invented.** A journalist's or buyer's details are kept only where they appear on the outlet's or company's own page. An address guessed from a known pattern is marked as guessed, used only in a pitch a person approves, and dropped at its first bounce. No address is ever tested by probing a mail server, and a journalist who asks to be removed is removed everywhere.
- **Lawful, considerate email.** Every B2B pitch carries the sender's postal address and a working opt-out. An opt-out or a bounce puts that address on a do-not-contact list.
- **Your files stay yours.** Raw footage stays in the member's own Drive or Dropbox. CredEngine keeps only working copies.
- **CredEngine never holds ad money.** Each platform bills the organization's own payment method for what it spends, and an issue ad runs only where the platform confirms the organization is authorized for one.
- **Each workspace's data is its own.** One organization, or one firm's client, can never read another's records. The keys to connected mailboxes, storage, social and ad accounts are kept where no browser can read them, and every sign-in is confirmed with a code from an authenticator app.
- **Kept apart from Polletter's newsletters.** CredEngine reads Polletter's government documents, but nothing an organization does in CredEngine ever reaches a Polletter newsletter.

## Built with

CredEngine runs on the Owrang Solutions platform it shares with Polletter (the account, sign-in, organizations and roles, one billing page, background jobs and the library of government documents), with its own data, pages and address.

| Layer | Tools |
|---|---|
| Web app | Next.js (App Router, TypeScript) on Netlify |
| Database | Supabase: Postgres with row-level security |
| Background jobs | Trigger.dev |
| AI | Anthropic's Claude API, including web search for the research assistant; members' own AI apps through CredEngine's MCP server |
| Platforms | Official APIs for Bluesky (AT Protocol), Threads, X, Instagram, Facebook, LinkedIn and Reddit, and their ads APIs; Gmail for outreach |
| Files | Google Drive and Dropbox, with narrow access: only the files the member picks, or CredEngine's own folder |
| Speech | Google Cloud Speech-to-Text, with word-level timings |
| Media and video | Python services on Google Cloud Run, including an FFmpeg render service |
| Billing | Stripe |

## How it's kept trustworthy

CredEngine is built under the same process as Polletter: a written specification, automated guards that are each proven to catch the defect they guard against, an adversarial review of every batch, an independent checkpoint at the end of every phase, database changes rehearsed locally and checked read-only against production before they go live, and deploys that are read back to confirm what is running. Every platform connection is tested against that platform's documented responses before it touches a live account.

## Where it stands (December 2026)

- **In private beta, by invitation,** at [cred.owrang.io](https://cred.owrang.io), for organizations, public-affairs firms and businesses.
- **Built and deployed:** everything described above. The journalist database and the B2B pitch pipeline are the newest additions and are rolling out now. Paid ads and some new platforms switch on as each platform grants access.

---

### About this repository

This repository contains no source code. The CredEngine name, product and code are proprietary.
Copyright © 2026 Owrang Studios Inc. All rights reserved.
Questions or a demo: [owrang.io/contact](https://owrang.io/contact/)
