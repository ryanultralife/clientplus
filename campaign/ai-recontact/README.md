# Client+ AI re-contact campaign (prepared Fri 12/4/2026)

Ryan, 12/4 8:26 AM PT: "We need to do better than we are with client + outreach. Sure client + is great, let's roll in some ai capabilities as well, re connect, maybe they are curious, grant writing, document mining, ai is software with employees built in. It can scale a non-profit, optimize processes, etc. re hit everyone"
Ryan, 12/4 (t651u): "Client + is still really good, but we can be so much more."

Positioning: Client+ (client management) stays the solid core. AI is the expansion on top of it, "more than client management", not a replacement. Client+ lane only; LawTrack untouched.

## Files here
- first-touch-nonprofit.txt / first-touch-foundation.txt: new first-touch copy (the AI paragraph is inserted after the Client+ core paragraph; greeting and "I read about..." opener stay as personalized per row).
- followup-nonprofit.txt / followup-foundation.txt: reconnect copy for orgs already emailed.
- subjects.txt: subject lines, one per touch x org type.
- recontact-recipients.csv: every unique address previously sent a Client+ email (1,234), with first-touch date, scheduled follow-up date, and exclusion reason.
- schedule.csv: Client+ sends per weekday, first-touch vs follow-up.

Queue files (box): /workspace/outreach-queue/outreach-queue-master.csv and clientplus-YYYY-MM-DD.csv, 12/7/2026 through 1/21/2027. Each row's notes start with `touch=followup; first_touch=YYYY-MM-DD` or `touch=first`. The tracker CSVs remain the source of truth for what was sent.

## AI: what exists vs. what is framed as coming
Checked ryanultralife/clientplus (campaign-drafts, master, social-drafts) and the product repo ryanultralife/clientplus-sandbox (main @ 07bc915).
- Grant assistant (Beta), built in migration 0064 (approved 2026-08-15): "Draft a section" writes a first pass of grant-application sections for staff to edit; an Opportunities panel searches for funding every three days with fit notes. It only knows the org from its public website and has no path to client records. BUT: the Anthropic API key is unset in every environment (README, client.ts), and the trial runbook says the AI grants assistant is switched off in the trial. So it exists in code but is not live for customers.
- Document mining: the migration importer (Drive -> S3 -> AWS Textract OCR -> SQL match -> human review) is scaffolded; the Textract extraction is stubbed ("Textract extraction not configured yet"). No Claude in that path.
- Process optimization: reminders/tasks, reports and grant tracking exist as ordinary (non-AI) features.
Copy wording therefore says "we're rolling AI into the platform" and lists "help drafting grant applications, pulling facts out of reports and documents, and finding ways to streamline everyday processes". Nothing is described as available today. "AI is software with employees built in" is Ryan's phrase.

## Guardrails applied
Plain text, no links. Opt-out line kept. Pricing: free 30-day sandbox (sample data, own staff logins, no real client data), then $10k per organization, no per-seat fees. BAA only in future tense. No PHI/HIPAA claims, no Kate/Katie, no PCIRC. Automated content check on all 1,577 new/updated Client+ rows: clean.

## Recipients
1,234 unique addresses previously sent a Client+ email (trackers nonprofit-outreach.csv + foundation-outreach-week1.csv).
- Scheduled follow-up: 1,159 (666 nonprofits, 493 foundations)
- Excluded: 75
  - bounced: 51 (incl. 10 on skiplist.csv)
  - replied: 21 (all held for manual handling; 20 declines/removals, 1 interested: Inside Out Peer Services)
  - org closed: 1 (KATS)
  - do-not-contact note on a duplicate tracker row: 1 (PREPARE)
  - delivery-delay hold on skiplist: 1 (Blue Foundry Charitable Foundation)
- Sent in the last 3 days (12/1: 22, 12/4: 36 eligible) are at the end of the follow-up order (1/20-1/21/2027), far more than 7 days after first touch.

## Pace
50 Client+ per weekday, weekdays 7-11 AM PT, >=60 s apart (unchanged). From Mon 12/7: 25 first-touch + 25 follow-up per day, interleaved. First-touch queue (418 unsent, incl. the 11 held from 12/4) runs out Wed 12/30; after that 50/day follow-ups. Follow-ups finish Thu 1/21/2027. No sends Fri 12/25 or Fri 1/1 (holidays); Thu 12/24 and Thu 12/31 kept.
Nothing sent 12/4 after the 3-bounce stop. First follow-ups go Mon 12/7.
