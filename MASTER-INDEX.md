# Master Index — Plan Life Grateful Ecosystem

**Last reconciled:** 2026-12-02 (editorial refresh — local copy, not pushed to GitHub; no live
status was verified in this refresh)
**Status legend:** VERIFIED IN REPOSITORY / HISTORICAL / UNVERIFIED / BLOCKED / NOT FOUND
**Priority:** P0 (cash) / P1 (distribution) / P2 (operations)

> [!WARNING]
> This index previously contained October 2026 Whop, Buffer, payout, and automation statuses. Those were historical owner-reported records, not live confirmations. They must not be treated as current until the corresponding external account is checked. No external checkout, payout, social connection, or automation schedule was verified during this GitHub maintenance.

| Asset | Type | Repository / location | Evidence status | Priority | Next action |
|---|---|---|---|---|---|
| Gumroad storefront | Storefront | External account | **BLOCKED per the Nov 30 owner order** | P0 | Do not use; no action unless Karim lifts the block |
| Payhip storefront | Storefront | External account — https://payhip.com/Taqwastore | UNVERIFIED in this task — no payment method connected; checkout and payouts not verified | P0 | Verify active product, checkout and delivery in the live account (owner: connect Stripe first) |
| Historical Whop Grateful Habit OS | Product | Old Whop checkout retained in repository history | HISTORICAL — do not use as current CTA | Archive | Keep for audit only |
| Grateful Life Plan | Product assets | [grateful-life-plan](https://github.com/planlifegrateful-lang/grateful-life-plan) | VERIFIED IN REPOSITORY | P0 | Match current storefront listing to actual files |
| Suno Video Factory | Content pipeline | [suno-video-factory](https://github.com/planlifegrateful-lang/suno-video-factory) | VERIFIED IN REPOSITORY | P1 | Fix CI and confirm production runtime before claiming live |
| Shorts Autopilot | Video and publishing pipeline | shorts-autopilot (no such repo) | **NOT FOUND** — no repo of that name exists in the account (verified Dec 1 against the full 61-repo list); nearest match is the `openshorts` fork | P1 | Karim says where Shorts Autopilot lives or whether it is a new build |
| Content Factory | Script and video generation | [content-factory](https://github.com/planlifegrateful-lang/content-factory) | **UNVERIFIED** — not inspected in the Dec 1 audit (outside the 16-repo scope) | P1 | Verify Actions availability and API secret before script generation |
| Ummah Anthems | Music catalog | [ummah-anthems](https://github.com/planlifegrateful-lang/ummah-anthems) | VERIFIED IN REPOSITORY | P1 | Verify rights, source audio and final release metadata |
| AI Creator OS | Creator product | [ai-creator-os](https://github.com/planlifegrateful-lang/ai-creator-os) | VERIFIED IN REPOSITORY | P2 | Confirm deliverables and current listing before promotion |
| UGC Business OS | Operations system | [Ugc-business-os](https://github.com/planlifegrateful-lang/Ugc-business-os) | Repository exists; runtime unverified | P2 | Verify database and approval workflow before use |
| Planlife Agent0 | Agent/video experiments | [Planlife-agent0-openmanus](https://github.com/planlifegrateful-lang/Planlife-agent0-openmanus) | Repository exists; runtime unverified | P2 | Consolidate only after overlap review |
| Buffer channels | Distribution | External Buffer account | HISTORICAL / UNVERIFIED | P1 | Recheck connected channels and permissions |
| Scheduled automations | Operations | External automation dashboard | HISTORICAL / UNVERIFIED | P2 | Confirm each schedule is enabled and has a recent successful run |

## Operating rules

- Never reuse the historical Whop checkout as the current sales link.
- Never claim a channel is connected based only on this file.
- Never claim a scheduled automation is running without a live run record.
- Keep human review before public posting.
- Measure visits, clicks, orders, refunds and cleared payouts separately.
- Update this index only with a timestamp and evidence source.
- Never list a storefront as current until its checkout and payout status are verified live
  with a date.
