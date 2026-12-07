# Overview: joiners in Leeds (2026-11-23)

**Channel:** both (e-mail where lawful, call scripts for every candidate that may be called).

**Legal note (UK, PECR):** unsolicited marketing e-mail is allowed to companies (corporate subscribers) if you identify yourself and offer an opt-out. Sole traders and partnerships need prior consent, so Hartley Carpentry is a phone contact only. Not legal advice.

| Company | City | Score | Main issues | Contact | E-mail | Call script | Demo | Verified / placeholder | Before contacting |
|---------|------|-------|-------------|---------|--------|-------------|------|------------------------|-------------------|
| Oakline Joinery (Ltd) | Leeds | 5 | no HTTPS, not mobile-friendly, phone hidden, no meta description, © 2013 | info@oakline-joinery.example, 0113 496 0742 | [email.md](oakline-joinery-leeds/email.md) | [call-script.md](oakline-joinery-leeds/call-script.md) | [demo](../demos/oakline-joinery-leeds/index.html) | services, area, hours, contacts verified; hero photo, process and FAQ generic | fill in your company number (`[FILL IN]`); deploy the demo and replace the example link; check the CTPS before calling |
| Hartley Carpentry (sole trader) | Leeds | 4 | table layout, thin services, no form or e-mail | 0113 496 0915 | – (no e-mail, consent needed) | [call-script.md](hartley-carpentry-leeds/call-script.md) | – (build one if they agree on the call) | services and phone verified | check the TPS register first; the follow-up e-mail keeps `{{DEMO_URL}}` until a demo exists |

## Call list

Both numbers still need a register check (`register_check: pending`), so neither is ready to dial yet. Once checked, call in this order:

| # | Company | Best time | Register | Date | Result | Next step |
|---|---------|-----------|----------|------|--------|-----------|
| 1 | Oakline Joinery | Mon–Fri just after 8:00 or after 16:00 | CTPS: pending | | | |
| 2 | Hartley Carpentry | try 7:30–8:30 or after 16:30 | TPS: pending | | | |

Log every attempt in [`_call-log.csv`](_call-log.csv).

## Consistency check
- E-mail mentions 3 issues; the demo fixes all of them (responsive layout, phone in header and sticky button, meta title and description). HTTPS comes with any modern hosting.
- Demo banner and footer label present; `noindex,nofollow` present.
- No unfilled placeholders in the demo.
- The Oakline call script mentions the same verified issues as the e-mail (phone layout, "Not secure") and the demo fixes both.
