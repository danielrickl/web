# web-outreach-demo

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude_Code-skill-d97757.svg)](https://claude.com/claude-code)
[![Any country, any language](https://img.shields.io/badge/works-any_country_%C2%B7_any_language-1f6f5c.svg)](#about)

**Stop pitching. Start showing.**

Cold e-mails saying "your website could be better" get ignored. An e-mail with
the prospect's own new website gets a reply.

This Claude skill runs a 4-agent pipeline that does the boring part of finding
clients for you:

- 🔍 **Finds** local businesses whose websites are stuck in 2012
- ✍️ **Writes** a short, personal e-mail or a cold call script for each (you choose), based on verified facts only
- 🎨 **Builds** a demo landing page in your own design
- 📦 **Packages** everything, with desktop and mobile screenshots, for you to review

You stay in control: nothing is sent or published until you say so.

![A demo landing page generated for a fictional joinery, on desktop and mobile](docs/screenshot.png)

*A demo generated for a fictional business. See the [full example run](examples/README.md): the prospects found, the e-mail, the demo and the overview.*

## About

A Claude skill that uses four sub-agents to find businesses with a poor website, write each of them a personalised e-mail and build a demo landing page based on your own template. It is meant for freelance web designers looking for clients.

🌍 **Works anywhere.** Pick any country, city and industry. The e-mails and demos are written natively in the local language (Czech, German, Spanish, English, …), with local formats and the polite form of address customary there, while the reports for you are in your own language.

## How it works

| # | Agent | Input | Output |
|---|-------|-------|--------|
| 1 | **Researcher** – finds websites, evaluates them, fills in contact, website issues, a summary of the business and the link | industry, location, number of candidates | `prospects.json` |
| 2a | **Copywriter** – writes a short, personal e-mail in the local language for every candidate that may be e-mailed | `prospects.json`, sender details, language | `emails/<slug>.md` |
| 2b | **Call script writer** – writes a one-screen cold call script (cheat sheet, opening, branches, one question, offer, objections, voicemail, follow-up e-mail) for every candidate that may be called | `prospects.json`, sender details, language | `calls/<slug>.md` |
| 3 | **Landing page builder** – copies the template, translates it and fills it with the candidate's verified data | `prospects.json`, template, language | `demos/<slug>/` |
| 4 | **Assembler** – checks consistency, links the e-mail with the demo, takes screenshots and prepares final packages | everything above | `final/<slug>/`, `final/_overview.md` |

Before the agents start, the skill checks which rules for marketing e-mails and calls apply in the recipients' country, tells you what they mean for the run (see [Legal note](#legal-note)) and asks which channel you want: **e-mails**, **a cold call script** or **both**, with a recommendation for that country. Agent 1 runs first. Agents 2a/2b and 3 run in parallel. Agent 4 runs last, takes desktop (1440 px) and mobile (390 px) screenshots of every demo, and the main thread then shows them to you as previews together with a summary table.

**Nothing is sent or published without your confirmation.** After a run, the skill only offers the next steps: deploying the demos as previews (e.g. Vercel), creating e-mail drafts (e.g. Gmail; never sending), or logging the outreach in a spreadsheet.

## Repository structure

```
.
├── SKILL.md        # skill definition (instructions for Claude)
├── README.md       # this documentation
├── LICENSE         # MIT
├── CONTRIBUTING.md # how to help
├── template/       # sample landing page template – replace with your own design
│   ├── index.html
│   ├── style.css
│   └── README.md
├── examples/       # a complete fictional run: prospects, e-mail, demo, screenshots
├── docs/           # images for this README
└── outreach/       # outputs of individual runs (git-ignored, they contain contacts)
    └── .gitkeep
```

## Installation

One command, for all your projects (Claude Code):

```bash
git clone https://github.com/danielrickl/web ~/.claude/skills/web-outreach-demo
```

Or for a single project only:

```bash
git clone https://github.com/danielrickl/web .claude/skills/web-outreach-demo
```

Update later with `git -C ~/.claude/skills/web-outreach-demo pull`.

Requirements:

- Claude with web search and web fetch (Agent 1)
- Playwright with Chromium for the screenshots (Agent 4 installs it if missing; without it you get the demos but no previews)

**Your own design:** the skill uses the bundled sample in [`template/`](template/README.md) unless your project has its own folder named `template`, `vzor` or `sablona` with an `index.html`. Put your design there and every demo will look like your work.

## Usage

Ask Claude for example:

> Find me 5 clients with a poor website: carpenters in Leeds, UK.

> Find 3 plumbers in Lyon with an outdated website and write to them in French.

> Najdi mi 5 klientů se špatným webem, truhláři Teplice.

### Inputs

The skill asks only for what is missing:

| Input | Default |
|-------|---------|
| Industry | tradespeople and small local businesses |
| Location | country + region or cities – no default, the skill asks |
| Number of candidates | 5 |
| Outreach channel | e-mails, cold call script or both – always asked, with the option recommended for the country first |
| Outreach language | main business language of the location (or of the prospect's website in multilingual countries) |
| Form of address | the polite business form customary in that language |
| Template folder | your project's `template`/`vzor`/`sablona` folder (depth ≤ 2), otherwise the bundled sample |
| Sender details | brand, phone, e-mail, website, company registration number, postal address (for calls optionally a price range) – missing items are left as `[FILL IN]`, never invented |

### Outputs of a run

Each run creates `outreach/<YYYY-MM-DD>-<industry>-<city>/`:

```
outreach/2026-11-23-carpenters-leeds/
├── prospects.json             # candidates (Agent 1)
├── emails/
│   ├── <slug>.md              # e-mail drafts with {{DEMO_URL}} (Agent 2a)
│   └── _no-email.md           # candidates with a phone number only
├── calls/
│   └── <slug>.md              # cold call scripts (Agent 2b)
├── demos/
│   └── <slug>/
│       ├── index.html         # tailored demo (Agent 3)
│       └── _data-used.md      # what is verified and what is a placeholder
└── final/
    ├── _overview.md           # summary table, call list and what you still need to fill in
    ├── _call-log.csv          # shared log of every call attempt and opt-out
    └── <slug>/
        ├── email.md           # final e-mail text
        ├── call-script.md     # final call script
        ├── demo/              # copy of the demo
        ├── demo-<slug>.zip    # only if there is no URL for the demo
        ├── preview-desktop.png
        └── preview-mobile.png
```

### Candidate record (`prospects.json`)

```json
{
  "slug": "smith-joinery-leeds",
  "company": "Smith Joinery",
  "city": "Leeds",
  "country": "UK",
  "url": "http://example.co.uk",
  "language": "en",
  "contact": {"email": "", "phone": "", "contact_source": "website / business directory / business register", "phone_source": ""},
  "entity_type": "company",
  "allowed_channels": ["email", "call", "letter"],
  "decision_maker": "",
  "phone_type": "landline",
  "best_call_window": "Mon-Fri just after 8:00 or after 16:00",
  "no_sales_calls": false,
  "register_check": "pending (CTPS)",
  "do_not_contact": false,
  "what_they_do": "1-3 sentence summary verified from their website",
  "issues": ["no HTTPS", "not responsive", "no contact above the fold"],
  "score": 4,
  "verified_facts": ["services", "service area", "opening hours"],
  "unknown_data": ["prices", "references", "photos"]
}
```

`score` is 1–5 (5 = worst website, best candidate). Only candidates with a score of 4 or more and at least three specific, verifiable issues are selected. `allowed_channels` is set per candidate from the legal check (e.g. a UK sole trader may be called but not e-mailed); the channel you choose is a preference, never an override.

### Cold calling

The call script is not a sales pitch. Its goal is a small, honest yes: permission to e-mail the demo link (in some countries that is also the consent the e-mail needs) and, if the prospect is curious, a 10-minute call at a set time. Each script fits on one screen, says up front that it is a sales call, asks at most two questions, branches for curious / busy / sceptical / not interested, and ends at once on a no. Every attempt goes into one shared `_call-log.csv`, at most 3 attempts and 1 voicemail per candidate. Before the first call the skill gives you a short checklist (register checked, demo open, practise once, perhaps with Claude playing the prospect) and after every ~5 calls it offers a short debrief.

## Principles

- **Verified facts only** – every claim about a prospect's website has a source; unknown data (prices, references, reviews, photos) is never invented.
- **Kind tone** – the goal is to offer help, not to shame. E-mails are around 120–150 words, without invented statistics or false urgency.
- **Demos are clearly labelled** – each demo says it is a design proposal, not the business's official website, and carries `noindex,nofollow`.
- **Minimal personal data** – only publicly listed business contacts.
- **Honest calls** – the caller says who they are and that it is a sales call; no pressure, no invented prices, no probing after a no.
- **Opt-outs are respected** – anyone who says "no" by e-mail or on the phone is recorded as do not contact and not contacted again on any channel.

## Legal note

The e-mails and calls are commercial communications, and the rules depend on the **recipient's** country. Rough guide (the skill shows the relevant one at the start of every run):

| Jurisdiction | Unsolicited e-mail to businesses | Unsolicited live call to businesses |
|--------------|----------------------------------|-------------------------------------|
| USA | CAN-SPAM: allowed with an honest subject, a clear sender, a postal address and an opt-out. | Generally allowed when dialled by hand; the Do Not Call Registry protects residential numbers, and autodialled or recorded calls to mobiles need consent (TCPA). Some states are stricter. |
| UK | PECR: allowed to companies with a clear sender and an opt-out; sole traders and partnerships need prior consent. | PECR: allowed unless the number is on the TPS (individuals, sole traders, partnerships) or CTPS (companies) or they objected; screen first and show caller ID. |
| France | Generally allowed to a professional address if relevant to the recipient's profession, with an opt-out. | Generally allowed to a professional line for a profession-related offer; Bloctel and calling hours protect consumers. |
| Germany | UWG § 7: prior express consent required, also for businesses. | UWG § 7: at least presumed consent needed; an unprompted sales call is risky. The skill recommends a letter. |
| Czech Republic | Act 480/2004 Coll., § 7: prior consent required, also for businesses (except existing customers). | Act 127/2005 Coll., § 96: natural persons (most likely including sole traders) need prior consent; legal entities may be called unless they objected. |
| Other EU countries | Check the national ePrivacy rules; many require consent. GDPR applies everywhere in the EU. | Check the national opt-out register and telemarketing rules. |

Where consent is required, the skill recommends a different first contact (a phone call or a letter, which have their own rules) and writes e-mails only if you confirm. Always identify yourself, keep each message individual and honour every opt-out. This table is a simplification, not legal advice; check with a lawyer for your situation.

## Troubleshooting

- **No demos are created** – the template folder is missing or has no `index.html`; add `template/index.html` or give the skill the template path.
- **No screenshots** – Playwright/Chromium could not be installed or started; the reason is noted in `final/_overview.md` and the demos can be opened manually from `final/<slug>/demo/index.html`.
- **A candidate has no e-mail** – it is listed in `emails/_no-email.md` and gets a call script in `calls/` if it may be called.
- **`[FILL IN]` in the outputs** – a sender detail was not provided; fill it in before sending.

## Contributing

New templates, legal notes for more countries and example runs in other languages are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) – free to use, modify and share, including commercially.
