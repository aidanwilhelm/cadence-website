# Cadence for Cancer — website

Static site. No build step, no dependencies. `index.html` is the entire website.

```
index.html      the site
images/         all photos and logo files
```

## Editing

Open `index.html` on GitHub, click the pencil icon, edit, click **Commit changes**.
Cloudflare redeploys in about 20 seconds.

### Add an athlete

Find `const ATHLETES` near the bottom of `index.html`. Copy an existing block:

```js
{ name:"Jane Smith", ageGroup:"F30-34",
  race:"Chicago Marathon", place:"Chicago, IL",
  date:"2026-10-11T07:30:00-05:00", tags:["survivor"] },
```

- `date` — ISO format with timezone offset. Countdown is automatic.
- No race yet? Use `race:null, date:null` and set `place` to anything (e.g. `"Race to be announced"`).
- `tags` — any of `"survivor"`, `"caregiver"`, `"clinician"`, `"memory"`.
  **Only with that athlete's written, opt-in consent.** Leave as `[]` otherwise.

### Change wording

Anything between `>` and `<` is safe to edit.

### Don't hand-edit

The `<style>` block, layout markup, and anything below `const ATHLETES` in the script.

## Before launch — still to do

- [ ] Set `EMAIL_ENDPOINT` (Kit / MailerLite form action URL) and match `EMAIL_FIELD`
      to that provider's field name. **The email signup block stays hidden until this
      is filled in** — that is intentional, not a bug.
- [ ] Set `APPLY_URL` to the Tally form link. Until then the "Tell us you're in"
      button opens an email to team@ instead, which works fine.
- [ ] Make sure `team@cadenceforcancer.org` actually receives mail
      (Cloudflare Email Routing, free) — both fallbacks depend on it
- [ ] Set up an automatic welcome email so the list recognises the sender later
- [ ] Confirm real age groups for each athlete (current values are placeholders)
- [ ] Add `/privacy` page (required — the site collects emails)
- [ ] Replace logo files with vector (.svg) versions when available

## Legal constraints — do not change without checking

- No donate button until CHAR410 is filed with the NY Charities Bureau
- No "501(c)(3)", "nonprofit", or "tax-deductible" claims until the IRS
  determination letter arrives
- Footer disclaimer must stay until both of the above are resolved
- No third-party or institutional logos without written permission
- No race-photographer images (FinisherPix etc.) — licensed for personal use only
