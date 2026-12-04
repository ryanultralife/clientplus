# Client+ outreach run — 2026-12-01 run 1

- **Sent 0.** Day total 0 of 50. The Sent folder had no messages dated 12/1 before this run (latest send was 11/30 9:14 AM PT, a LawTrack email).
- **Stopped on Gmail rate limiting.** The first send (Released, info@releasedreentry.org) was attempted at about 7:18 AM PT. The Gmail connector returned HTTP 403 rateLimitExceeded: "Quota exceeded for quota metric 'Queries' and limit 'Units per minute' of service gmail.googleapis.com" (per-project, per-minute API quota). A Sent search confirmed nothing went out. Under the run rules, sending stopped immediately and was not retried. This is an API-quota throttle on the connector project, likely shared with other bots, not a spam or deliverability notice on the account. There were no Gmail spam or deliverability warnings.
- Gmail drafts: no "Founding Client+ seats for your grantees" drafts and no other Client+ drafts (only an unrelated 9/19 draft). Nothing to rewrite or send.
- Aid For Friends exception: already done on 11/25 run 2 (michelep@affpocatello.com). Skipped.
- Bounces found this run: Seashore Mission (info@seashoremission.org, sent 11/27 run 2) got a permanent failure at 2:40 PM PT on 11/30 (Gmail: DNS MX lookup failed, message not delivered). Marked do-not-retry on its tracker row. This is an 11/30 bounce, not a 12/1 bounce. Day bounce count for 12/1: 0 of 3. The 11/30 9:12 AM PT block for connie@johnstonkelley.com was a LawTrack send (already on the skip list), not Client+.
- Replies: none to Client+ outreach since 11/29 (Inbox and Spam searched). No no-thanks replies and no trial requests.
- **Held queue, verified and unsent:** 25 orgs (15 nonprofits, 10 foundations). Each was deduped against all campaign CSVs and run logs, every /workspace/cp1* work folder (1,910 known addresses and 1,835 domains), and a Gmail all-mail search including spam and trash (0 hits). Every email address was found on the org's own site, and MX was confirmed for every domain. Bodies are generated with the same gen.py copy as 11/30. The queue is saved as campaign/queue-2026-12-01-r1-held.json for run 2 or a retry.

| # | Type | Org | State | Email | Source |
|---|---|---|---|---|---|
| 1 | Nonprofit | Released | FL | info@releasedreentry.org | https://releasedreentry.org/ |
| 2 | Foundation | The Father John Foundation | NJ | info@thefatherjohnfoundation.org | https://thefatherjohnfoundation.org/apply.html |
| 3 | Nonprofit | Empowerment Zone Reentry Initiative (EZRI) | FL | info@ezreentryinitiative.org | https://ezreentryinitiative.org/services/ |
| 4 | Foundation | Health Care Foundation of the Oranges | NJ | info@hcfoinc.org | https://www.hcfoinc.org/ |
| 5 | Nonprofit | Bridge to Hope Center | NY | CCBridgetoHope@gmail.com | https://corningbridgetohope.com/ |
| 6 | Foundation | OceanFirst Foundation | NJ | info@oceanfirstfdn.org | https://www.oceanfirstfdn.org/oceanfirst-foundation-helps-nonprofits-strengthen-families-and-communities/ |
| 7 | Nonprofit | Family Promise of Greater Rochester | NY | info@fpgroc.org | https://www.fpgroc.org/shelter |
| 8 | Foundation | Blue Foundry Charitable Foundation | NJ | info@bluefoundrycharitablefoundation.org | https://bluefoundrycharitablefoundation.org/blue-foundry-gives-back/ |
| 9 | Nonprofit | Samaritan Center | NY | casemanagement@samcenter.org | https://samcenter.org/programs/ |
| 10 | Foundation | Ausherman Family Foundation | MD | info@ausherman.org | https://www.aushermanfamilyfoundation.org/grants/ |
| 11 | Nonprofit | Zaban Paradies Center | GA | info@zabanparadiescenter.org | https://zabanparadiescenter.org/ |
| 12 | Foundation | Connelly Foundation | PA | info@connellyfdn.org | https://www.connellyfdn.org/areas-of-impact/human-services |
| 13 | Nonprofit | Family Promise of Cobb County | GA | info@fpcobb.org | https://www.fpcobb.org/get-help |
| 14 | Foundation | Smith Family Foundation (Boston) | MA | info@rssff.org | https://rssff.org/our-giving-areas/ |
| 15 | Nonprofit | Crossover Citizen Connections | IL | info@crossoverconnect.org | https://crossoverconnect.org/contact |
| 16 | Foundation | The Patricia Kind Family Foundation | PA | info@pkindfamilyfoundation.org | https://www.pkindfamilyfoundation.org/contact |
| 17 | Nonprofit | Our Daily Rest | SC | Linda.Galloway@ourdailyrest.org | https://www.ourdailyrest.org/contact |
| 18 | Foundation | The Brown Foundation | TX | grants@brownfoundation.org | https://www.brownfoundation.org/contact |
| 19 | Nonprofit | Connections of Cumberland County | NC | info@connectionsofcc.org | https://www.connectionsofcc.org/ |
| 20 | Foundation | Protective Life Foundation | AL | grantrequest@protective.com | https://www.protective.com/-/media/project/pli/protective/pdfs/about-us/community-involvement/admin-6176144-11-24-submissionguidelines-4-7-25 |
| 21 | Nonprofit | Hope Center Charleston | SC | info@hopecentercharleston.org | https://hopecentercharleston.org/ |
| 22 | Nonprofit | Conway Ministry Center | AR | info@ministrycenter.org | https://www.conwayministrycenter.org/ |
| 23 | Nonprofit | Golden Rule ReEntry | OR | contact@goldenrulereentry.org | https://www.goldenrulereentry.org/ |
| 24 | Nonprofit | Echadi Community Initiative | NV | info@echadinitiative.org | https://www.echadinitiative.org/about/ |
| 25 | Nonprofit | The Outreach Center | LA | info@outreachcenterlafayette.org | https://outreachcenterlafayette.org/contact |
