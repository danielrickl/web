---
name: web-outreach-demo
description: Uses sub-agents to find local businesses with a poor website, write personalised e-mails or cold call scripts (the user chooses), build demo landing pages based on a template and combine everything into ready-to-review packages. Works for any country and language. For finding web design clients.
---

# Web outreach + demo landing page (4 sub-agents)

For a freelance web designer: find potential clients with a weak website, prepare a first contact for each of them (a personal e-mail, a cold call script, or both, as the user chooses) and a tailored demo landing page based on the user's own template. The work is done by sub-agents (the Agent tool) in four stages; each agent has a single role and they hand data to each other through files.

**Never send or publish anything without the user's confirmation.**

## Inputs (ask only for what is missing)

- **Industry**: e.g. carpenters, plumbers, electricians, hair salons. Default: tradespeople and small local businesses.
- **Location**: country plus a region or list of cities, e.g. "Czech Republic: Ústí nad Labem, Děčín, Teplice" or "UK: Leeds, Bradford". There is no default; if the user's request does not say, ask.
- **Number of candidates**: default 5.
- **Outreach channel**: `email`, `call` or `both`. Always ask, after Step 0, with the recommended option first (see Step 0b). Skip the question only if the user's request already names the channel.
- **Outreach language**: the language the e-mails, call scripts and demos are written in. Default: the main business language of the location (Czech for the Czech Republic, German for Germany, …). Where a country has several (e.g. Switzerland, Belgium), use the language of the prospect's own website.
- **Form of address**: default: the polite business form customary in that language (e.g. "vy" in Czech, "Sie" in German, "vous" in French; first name or "Hi" in English).
- **Template folder**: first look in the current project for a folder whose name contains `template`, `vzor` or `sablona` (up to depth 2) with an `index.html`; this is the user's own design. If there is none, use the `template/` folder next to this `SKILL.md` (the bundled sample) and tell the user. If neither exists, ask for the path. Without a template, run only agents 1 and 2.
- **Sender details** (brand, phone, e-mail, website, company registration number, postal address): from what the user provides or from their memory. Never invent missing details; leave `[FILL IN]` instead.

Reports for the user (overview, notes, chat) are in the language the user writes in. Everything the prospect will see or hear (e-mail, call script, demo) is in the outreach language, in a factual and human tone, not salesy.

## Step 0: Legal check (main thread, before the agents)

Rules for marketing e-mails and calls depend on the **recipient's** country. Before starting, tell the user in two or three sentences which rules apply to the location and what they mean for this run, for both channels. Use this rule of thumb and add any other country you know about; when unsure, say so:

| Jurisdiction | Unsolicited e-mail to businesses | Unsolicited live call to businesses |
|--------------|----------------------------------|-------------------------------------|
| USA | CAN-SPAM: allowed with an honest subject, a clear sender, a postal address and a working opt-out. | Generally allowed when dialled by hand; the National Do Not Call Registry protects residential numbers, and calls to mobiles with an autodialer or a recorded voice need consent (TCPA). Some states have stricter rules and calling hours. |
| UK | PECR: allowed to companies (corporate subscribers) with a clear sender and an opt-out; sole traders and partnerships need prior consent. | PECR: allowed unless the number is on the TPS (individuals, sole traders, partnerships) or CTPS (companies) or the business told you not to call; screen the number first and show your caller ID. |
| France | Generally allowed to a professional address if the offer is relevant to the recipient's profession, with an opt-out. | Generally allowed to a professional line for an offer related to the profession; Bloctel and the legal calling hours protect consumers. |
| Germany | UWG § 7: prior express consent required, also for businesses. | UWG § 7: at least presumed consent (a concrete, recognisable interest of that business) required; an unprompted sales call about a new website is risky. Calls to consumers need express consent. |
| Czech Republic | Act 480/2004 Coll., § 7: prior consent required, also to businesses (except existing customers). | Act 127/2005 Coll., § 96: marketing calls to natural persons (including, most likely, sole traders/OSVČ) need prior consent; calls to legal entities (s.r.o., a.s.) are allowed unless they objected. |
| Other EU countries | Check national law implementing the ePrivacy Directive; many require consent. GDPR applies to the data in all EU countries. | Check the national opt-out register and telemarketing rules. |

Where e-mail needs consent, tell the user plainly that sending it without consent is likely unlawful. Where a call needs consent too (e.g. Germany, or sole traders in the Czech Republic), say so as well and suggest a **letter** for those candidates. This is not legal advice; remind the user to check with a lawyer.

## Step 0b: Choose the outreach channel (main thread)

Ask the user one question (AskUserQuestion where available) with three options, the recommended one first and marked "(Recommended)":

- **E-mails**: a personal e-mail with the demo link for every candidate with an e-mail address.
- **Cold call script**: a short call script for every candidate with a phone number; the e-mail with the demo link is sent only after the prospect agrees on the call.
- **Both**: both outputs for every candidate where the contacts allow it.

Recommendation: where e-mail to businesses needs prior consent and calls do not (e.g. Czech Republic for legal entities), recommend **Cold call script**: the call is also how you get that consent. Where e-mail is allowed (USA, UK companies, France), recommend **E-mails**. When both are restricted (Germany), say so in the question and recommend the one with the lower risk for that run, pointing to the letter option.

In `email` mode, candidates without an e-mail address still get a call script (if calling them is allowed), so no candidate is dropped.

## Working folder and data hand-off

Create `outreach/<YYYY-MM-DD>-<industry>-<city>/` with the subfolders `demos/` and `final/`, plus `emails/` and/or `calls/` depending on the channel. Agents do not share context, so in each prompt always pass: the path to the working folder, the path to the template, the sender details, the outreach channel, the outreach language and form of address, the jurisdiction notes from Step 0 and the exact specification of their input and output below. Every prompt must be self-contained and understandable without knowledge of the conversation.

Shared candidate record (`prospects.json`, an array of objects):
```json
{
  "slug": "smith-joinery-leeds",
  "company": "",
  "city": "",
  "country": "",
  "url": "",
  "language": "language of their website, e.g. en",
  "contact": {"email": "", "phone": "", "contact_source": "", "phone_source": ""},
  "entity_type": "company | sole_trader | partnership | unknown",
  "decision_maker": "name and role if publicly listed on their website, otherwise empty",
  "what_they_do": "1-3 sentence summary verified from their website",
  "issues": ["specific verified shortcoming", "..."],
  "score": 4,
  "verified_facts": ["services", "service area", "opening hours"],
  "unknown_data": ["prices", "references", "photos"]
}
```

## Procedure and order

0. **Legal check** and **channel choice** (main thread, Steps 0 and 0b).
1. **Agent 1** (sequential; everything else waits for its output).
2. **Run agents 2a, 2b and 3 in parallel** in a single batch, as the channel requires: 2a (e-mails) for `email` and `both`, 2b (call scripts) for `call` and `both`, and also in `email` mode when some candidates have no e-mail address. They do not depend on each other; all read only `prospects.json`. With more than 3 candidates you may split them by candidate (one agent = one or two candidates) so they run faster.
3. **Agent 4** only after agents 2a/2b and 3 have finished.
4. At the end, send the user the demo screenshots as previews and summarise the results (see After the agents finish).

Run sub-agents in the background and, once they finish, take their results from the files, not from their text replies.

## Agent 1: Researcher (finds websites and fills in the data)

**Input**: industry, location, number of candidates, outreach channel. **Output**: `prospects.json`.

The agent's task:
- WebSearch with combinations of `<industry> <city>` in the local language, plus local business directories and maps (e.g. Google Maps, Yelp, Yell, Gelbe Seiten, Firmy.cz). Look for about twice as many candidates as needed, then filter.
- Prefer businesses that **have** a website, but a weak one. Skip businesses that are only on social media, large companies and chains, and businesses with an obviously modern website.
- Load each website (WebFetch) and evaluate it. Checks: missing HTTPS or an expired certificate; not responsive (missing viewport, fixed width, tiny fonts; verify in the page source); outdated look (layout tables, frames, Flash, a year such as 2012 in the footer, etc.); no clear call to action (phone, enquiry form, contact above the fold); missing references, price list or scope of services, service area, opening hours; slow/heavy images, broken links, missing meta title/description.
- Score 1-5 (5 = worst website, best candidate). Select only score ≥ 4 with at least 3 specific, verifiable shortcomings.
- **Contact**: only a publicly listed business contact (their website, a business directory, the business register). Do not guess addresses and do not look for private e-mails or private mobile numbers. In `call` mode a business phone number is required (record where it was listed in `phone_source`); in `email` mode an e-mail address is preferred, but keep candidates with a phone only; in `both` mode either is enough. Fill in `entity_type` (company, sole trader, partnership) from the website footer or the business register: under some laws (UK, Czech Republic) it decides whether you may e-mail or call. Fill in `decision_maker` only when the owner's or manager's name and role are publicly listed on their own website.
- `what_they_do`: a summary of what the business does, based only on what is on their website. `unknown_data`: list what could not be found out.
- No unsupported claims: for every issue the agent must know where it saw it.

## Agent 2a: Copywriter (writes the e-mails)

**Input**: `prospects.json`, sender details, outreach language, form of address, jurisdiction notes. **Output**: `emails/<slug>.md` for every candidate with an e-mail address.

Content of each file: a `Subject:` line, the e-mail body, and at the end the note `Demo link: {{DEMO_URL}}` (a placeholder that Agent 4 fills in). The subject and body are in the outreach language; the labels `Subject:` and `Demo link:` stay in English.

E-mail rules:
- Max ~120-150 words. Structure: 1) one sentence on what you noticed and appreciated about their work/business (verifiable facts only); 2) 2-3 specific observations about the website from the `issues` field, kindly, without belittling; 3) a sentence like "I have put together a no-obligation demo of how it could look: {{DEMO_URL}}"; 4) one clear question/call to action (a short call or a reply by e-mail); 5) signature.
- A specific, non-exaggerated subject, e.g. "An idea for <company>'s website – I made you a demo".
- Write natively in the outreach language, as a local would; do not translate English idioms literally.
- No invented statistics, no false urgency, no "you will get X customers".
- **Legal minimum** (stricter local rules from Step 0 take precedence): a clearly identified sender (brand, registration number, postal address), an obvious commercial communication, and an easy way to opt out (e.g. "If you are not interested, just reply 'no' and I will not contact you again."). No bulk mailing; every e-mail is individual and the first contact is one-off.
- Skip candidates without an e-mail address and write them to `emails/_no-email.md` (names and phone only); Agent 2b writes call scripts for them.

## Agent 2b: Call script writer (writes the cold call scripts)

**Input**: `prospects.json`, sender details, outreach language, form of address, jurisdiction notes. **Output**: `calls/<slug>.md` for every candidate with a phone number that may be called under Step 0 (in `email` mode only for candidates without an e-mail address).

The goal of the call is **not** to sell a website on the phone. It is to get permission to send the demo link by e-mail (which is also the consent some countries require) and, ideally, a short follow-up call. Each file has these parts, with headings in English and the spoken text in the outreach language:

1. **Cheat sheet** (for the caller, not to be read out): company, phone, `entity_type`, `decision_maker` if known, what they do (from `what_they_do`), the 2-3 strongest verified issues, the goal of the call, and the legal check to do before dialling (e.g. "check the CTPS", "legal entity, has not objected").
2. **Opening** (~15 seconds): who is calling and from where, one sentence on why, and a permission question ("Do you have a minute?"). If not, offer a better time and end politely. If the person is not the owner/decision maker, ask who looks after the website and when to call back.
3. **Hook**: one sincere, verified sentence about their business, then 1-2 specific observations about the website from `issues`, phrased as what it costs them (e.g. "on a phone the page is hard to read"), never as an insult.
4. **Offer**: "I have put together a no-obligation demo of how it could look. May I send you the link by e-mail?" Get the e-mail address and say it back to check it.
5. **Close**: one clear next step (they look at the demo, then a 10-minute call at an agreed time), and thanks.
6. **Objections**: short, honest answers for "I have no time", "our website is fine", "how much does it cost", "who are you / how did you get my number" (from their website or a directory), "send it by e-mail" and "not interested". For "not interested", accept it at once, do not push, and say you will not call again.
7. **Voicemail** (max ~20 seconds): name, brand, one-sentence reason, phone number said twice. No hard sell.
8. **Follow-up e-mail**: a short e-mail with the demo link (`{{DEMO_URL}}`) to send **only after the prospect agreed on the call**; it refers to the call, has the same sender details and opt-out line as the e-mails of Agent 2a, and stays under ~80 words.
9. **Call log**: a small table to fill in (date, time, result: no answer / voicemail / call back / sent the link / not interested, next step).

Script rules:
- Written as spoken language, in short sentences a person can say naturally; the spoken parts together take about 60-90 seconds. Not a monologue: after the opening and after the hook, stop and let the prospect speak.
- Verified facts only, the same as for the e-mails: no invented statistics, prices, results or urgency, no pretending to be a customer or to know them.
- Always say who you are and that it is a business call; honour any objection immediately and record it.
- Write natively in the outreach language, with the polite form of address customary for phone calls there.


## Agent 3: Landing page builder (builds a tailored demo)

**Input**: `prospects.json`, path to the template, outreach language. **Output**: `demos/<slug>/index.html` (and related files).

The agent's task:
- Read the whole template (HTML/CSS/JS, sections, style, fonts) and stick to its design and conventions. If it contains placeholders (`{{COMPANY}}`, `[NAME]`, etc.), fill them in; otherwise rewrite the texts within the same structure. Translate any fixed texts of the template (navigation, headings, FAQ) into the outreach language and set `<html lang="…">` accordingly.
- Copy the template into `demos/<slug>/` (**never edit the template directly**).
- Content only from `what_they_do` and `verified_facts`: name, services, service area, contacts, opening hours. Whatever is in `unknown_data` (prices, references, reviews, photos, certifications, years of experience) **must not be invented**: use a clearly marked placeholder or leave the section out.
- No invented reviews, client logos, project counts or other claims presented as facts. Do not copy third-party photos or logos; use the neutral placeholder images from the template.
- Use local formats: phone numbers, addresses, opening hours, dates and currency as customary in the country.
- SEO and performance basics: title, description, semantic headings, lazy loading, responsiveness, contrast, a visible call/enquiry button, working `tel:` and `mailto:` links.
- **Demo label**: in the footer or a discreet banner, in the outreach language: "Demo design created by <user's brand>; this is not the official website of <company>", and `<meta name="robots" content="noindex,nofollow">`. Never present the demo as the business's real website.
- Check the result (valid HTML, mobile view, working links). If a browser is available, open it and check it visually.
- Next to `index.html`, save `demos/<slug>/_data-used.md`: what is verified and what is a placeholder.

## Agent 4: Assembler (links the e-mail with the landing page)

**Input**: `prospects.json`, `emails/`, `calls/`, `demos/`. **Output**: `final/<slug>/` + `final/_overview.md`.

The agent's task, for every candidate that has a demo:
- **Consistency check**: facts in the e-mail and the call script (services, website shortcomings, company name) match what the demo actually addresses; the demo contains the demo label and noindex; neither the e-mail nor the script promises anything the demo does not have; the e-mail, the script and the demo are in the same language; no unfilled placeholders or invented data are left in the demo. Fix discrepancies in the e-mail, the script or the demo and record them in the overview.
- **Linking**: if a URL for the demo exists (see below), substitute it for `{{DEMO_URL}}` in the e-mail and in the follow-up e-mail of the call script. If not, rewrite the sentence to say the demo is attached and create a ZIP `final/<slug>/demo-<slug>.zip` with the demo.
- Save the result as `final/<slug>/email.md` (final text, if there is an e-mail), `final/<slug>/call-script.md` (if there is a script) and `final/<slug>/demo/` (a copy of the demo).
- **Demo screenshots**: for every demo create `final/<slug>/preview-desktop.png` (width 1440 px, full page) and `final/<slug>/preview-mobile.png` (width 390 px, full page). Use headless Chromium (Playwright in Python or Node; if it is missing, install `playwright` and run `playwright install chromium`) and open `file://.../index.html`. After taking them, look at the screenshots (Read) and verify that the whole page rendered, without a broken layout, overflow or empty areas; fix any errors in the demo and retake the screenshots. If a screenshot cannot be taken, note it in `_overview.md` and continue without it.
- `final/_overview.md` (in the user's language): a table with company, city, score, main shortcomings, contact (e-mail and phone), entity type, path to the e-mail, path to the call script, path to the demo, what is verified and what is a placeholder, and what the user must fill in or check before contacting them (including the legal note from Step 0 and, for calls, the register to check). If there are call scripts, add a **call list** below the table in the order to call (best score first), with empty columns for date, result and next step.

Agent 4 itself **sends nothing, deploys nothing and does not create e-mail drafts**. The main thread handles those steps only after confirmation.

## After the agents finish (main thread)

- **Send the screenshots as previews**: for every candidate send `preview-desktop.png` and `preview-mobile.png` with the SendUserFile tool (`display: "render"`, `status: "normal"`, a caption with the company name and city, e.g. "Demo: Smith Joinery, Leeds (desktop)"). Send them progressively per candidate, not all at the end. Send the files as individual images, not as a ZIP.
- Give the user a short overview (table) from `final/_overview.md`, pointing out what still needs to be filled in (`[FILL IN]`) and repeating the legal note in one line.
- Offer (do nothing without consent): a) deploying the demos as previews (e.g. Vercel preview, not production) and inserting the links into the e-mails and scripts, so the link is ready during the call; b) e-mail drafts (e.g. Gmail `create_draft`), **never sending**, for the e-mails; for call scripts, offer a draft of the follow-up e-mail only for a prospect the user says agreed on the call, with the address they gave; c) logging to a spreadsheet to track outreach (status, date, reply or call result).
- When a candidate replies "no", says "do not call" or "do not write", record it and never contact them again on any channel.

## Rules

- Nothing is sent or published without the user's confirmation.
- The recipient country's rules on commercial e-mail and marketing calls take precedence over this skill.
- Every claim about a candidate's website must have a verifiable source.
- Do not overdo the criticism; the goal is to offer help, not to shame.
- Personal data: only public business contacts and the minimum of data (name, e-mail, website, notes on the website).
