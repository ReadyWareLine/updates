# ReadyWareLine (RRW) — Marketing Plan

_Last updated: 2026-06-16_

> **Scope note.** This plan was assembled from the public ReadyWareLine GitHub
> org (repo names + descriptions), the public `cueready` repository, and market
> research on the small-/LPFM-radio software space. Private product source repos
> were out of session scope, so a handful of product details (pricing, exact
> feature lists) are **inferred and flagged** as `[ASSUMPTION]`. Please correct
> those before this plan goes external.

---

## 1. Executive summary

ReadyWareLine (RRW) builds a suite of small, focused Windows/.NET tools and
SaaS backends for **independent, LPFM, low-budget terrestrial, and syndicated
radio broadcasters** — the stations underserved by enterprise broadcast
vendors. RRW tools are **independent applications** that produce the content a
playout system then uses — music-reporting cue sheets, severe-weather alerts,
daily show prep, and library data. They generate functions playout systems
(Nextkast, StationPlaylist, RadioDJ, Rivendell, etc.) don't have natively, and
hand that output off for the playout to consume. They don't depend on, attach to,
or run inside any playout.

**Strategic thesis:** the playout-automation market is crowded and price-anchored
near zero (free/open-source options abound). RRW doesn't compete there. Instead
it owns the **compliance + safety + content functions** that every station needs,
that no playout vendor provides, and that stations otherwise handle by hand or
not at all. That capability is sticky (regulatory + daily-workflow),
recurring-revenue-friendly, and largely uncontested for the small-station segment.

**Three headline goals for the next 12 months:**
1. Establish CueReady as the default cue-sheet/music-reporting tool for Nextkast
   and syndicated-show users.
2. Convert the SWR/Weather family into a recurring-revenue safety subscription.
3. Launch AIRadioPrep as the flagship SaaS and use the free desktop tools as the
   top of the funnel that feeds it.

---

## 2. Market analysis

### 2.1 Market size & shape
- **~2,792 licensed LPFM stations** in the US (FCC), plus thousands of small
  commercial AM/FM, noncommercial educational, internet, and community stations.
- The buyer is almost always **budget-constrained**: volunteer-run, religious,
  community, college, or single-owner commercial stations. Tools live or die on
  price and "does it just work."
- Recent **FCC LPFM filing windows** periodically create waves of brand-new
  stations that need to get operational fast — a recurring acquisition moment.

### 2.2 Regulatory / structural tailwinds (the wedge)
- **Music-reporting compliance** (SoundExchange for streaming; performance-rights
  reporting) is mandatory, tedious, and error-prone. Cue sheets / "as-played"
  logs are exactly the artifact CueReady produces. This is RRW's strongest wedge:
  a legal obligation + a manual chore = willingness to pay.
- **Public-safety / EAS / severe-weather** obligations and listener expectations
  push every station toward reliable weather alerting — RRW's SWR family.
- **Daily content pressure:** small stations have no prep staff. AI-generated,
  country/region-scoped show prep (AIRadioPrep) directly fills that gap.

### 2.3 Competitive landscape
| Layer | Key players | RRW's relationship |
|---|---|---|
| Playout / automation | Nextkast, StationPlaylist, RadioDJ, ZaraRadio, Rivendell, DJB, PlayIt Live, Zetta | **Upstream, not competing.** RRW is an independent producer of content these systems consume; it adds functions they lack. |
| Cue sheets / music reporting | Soundmouse/Orfium (TV/film-leaning, enterprise), manual spreadsheets | RRW = radio-specific, affordable, automated (incl. AudD audio recognition). |
| Weather/EAS | Dedicated EAS hardware vendors, manual NWS monitoring | RRW = software-only, low-cost, station-segment-specific (LPFM/terrestrial). |
| Show prep | National prep services (expensive), DIY | RRW = AI-driven, affordable, localized. |

**Takeaway:** RRW is mostly uncontested in its niche. The real competitor is
"the status quo / doing it by hand / not doing it at all," which means
marketing must educate on the cost of the chore and the risk of non-compliance.

---

## 3. Product portfolio & positioning

RRW products cluster into four families. (See `PRODUCT_CATALOG.md` for the
per-product detail and messaging.)

| Family | Products | Job-to-be-done | Monetization role |
|---|---|---|---|
| **CueReady (Compliance)** | CueReady, CueReady Audio, Syndicator-CueReady | "Make my music reporting / cue sheets automatic and correct." | Flagship / paid + funnel anchor |
| **Prep (Content)** | PrepReady (desktop), AIRadioPrep (SaaS) | "Give me something good to say on air every day." | Recurring SaaS (highest LTV) |
| **SWR / Weather (Safety)** | WeatherReady, SevereWeatherReady, TerrestrialSWR, LPFMSWR | "Keep my listeners safe and me compliant during severe weather." | Recurring safety subscription |
| **Supporting / Platform** | LibraryReady, RadioReadyWare HelpAgent, ReadyWareLine-Compliance (EULA), Updates | Library hygiene, support, licensing, auto-update. | Retention / glue |

### Portfolio positioning statement
> **ReadyWareLine is the toolkit for the stations the big broadcast vendors
> ignore.** Affordable, focused, standalone Windows tools that do the compliance,
> safety, and content jobs your playout software was never built to do — so a
> one-person or volunteer-run station runs like it has a full back office.

---

## 4. Target segments & personas

1. **The LPFM / community volunteer** — runs the station nights/weekends. Needs
   things that "just work," near-zero budget, terrified of compliance letters.
   → Lead with: SWR (safety) + CueReady (compliance peace of mind). Free tier to
   get in the door.
2. **The single-owner small commercial broadcaster** — wears every hat, watches
   cash. → Lead with: CueReady (saves hours, avoids royalty errors) + AIRadioPrep
   (sounds bigger than they are).
3. **The syndicator / show producer** — distributes a show to many affiliates,
   needs cue sheets per show at scale. → Lead with: Syndicator-CueReady +
   CueReady Audio (AudD scanning). Highest-value B2B accounts.
4. **The Nextkast user** (cross-cuts all of the above) — CueReady is designed to
   work cleanly with Nextkast (it drops cue sheets where Nextkast reads them),
   making this a warm, well-qualified audience. → Partner-channel play.

---

## 5. Value proposition & messaging

**Core message:** _"Run a professional station without a professional budget."_

Per-family hooks:
- **CueReady:** "Stop building cue sheets by hand. Automatic, accurate music
  reporting that keeps SoundExchange and your PROs happy."
- **SWR/Weather:** "When severe weather hits, your station reacts in seconds —
  automatically. Listener safety, handled."
- **Prep / AIRadioPrep:** "Fresh, local-relevant show prep delivered every
  morning. Sound like a market leader for the price of a coffee."
- **Suite:** "One line of tools, built only for radio like yours."

Proof points to develop: time saved per week, royalty-error/penalty avoidance,
seconds-to-alert, "sounds bigger than we are" testimonials.

---

## 6. Pricing strategy `[ASSUMPTION — confirm]`

Recommended model (mirrors successful small-station tooling like
StationPlaylist's one-time + RRW's update infrastructure suggesting versioned
desktop apps, plus SaaS for AIRadioPrep):

- **Free desktop tier** for the simplest tools (e.g., basic LibraryReady, basic
  WeatherReady) — top-of-funnel + goodwill in the community.
- **One-time license** for desktop apps (CueReady, PrepReady): one-time fee with
  paid major-version upgrades. Anchors against StationPlaylist (~$149–$249).
- **Subscription** for the recurring-value products:
  - **AIRadioPrep** — monthly SaaS, tiered by region/content volume (highest LTV).
  - **SWR/Weather Pro** — low monthly safety subscription (alerts, redundancy).
  - **Syndicator-CueReady / CueReady Audio** — per-show or per-seat for B2B
    syndicators (AudD recognition has per-scan cost → usage-based tier makes sense).
- **Bundle**: "Station Suite" — CueReady + SWR + AIRadioPrep at a blended
  monthly price to drive multi-product attach and retention.

> Confirm actual current pricing before publishing anything external.

---

## 7. Go-to-market & channels

1. **Nextkast partnership channel (priority).** CueReady is designed to work
   cleanly with Nextkast — pursue co-marketing, a listing/mention on Nextkast
   resources, and a compatibility/setup guide. The Nextkast user base is the
   warmest, most qualified audience that exists.
2. **Community / institutional channels.** REC Networks, Prometheus Radio
   Project, state broadcaster associations, college-radio networks, religious-
   broadcaster networks. These reach LPFM/community buyers directly and credibly.
3. **Content + SEO.** Own the long-tail searches: "LPFM cue sheet," "SoundExchange
   reporting for small stations," "free radio weather alert software," "Nextkast
   cue sheet." (See `90-DAY-ACTION-PLAN.md`.)
4. **The free tools as funnel.** Free/low-cost desktop apps acquire users; in-app
   prompts (via HelpAgent + the Updates check) upsell to paid and SaaS.
5. **Syndicator direct/B2B outreach** for the high-value Syndicator-CueReady /
   CueReady Audio accounts.
6. **Trade presence.** NAB Show, state broadcaster conventions, hobbyist/LPFM
   forums (radiodiscussions.com, Reddit r/radio, etc.).

---

## 8. Budget framing `[ASSUMPTION]`

Lean, content-led budget appropriate to a niche ISV. Indicative allocation of a
modest annual marketing spend:
- 40% content + SEO + website (highest ROI for this niche).
- 20% community sponsorships / association memberships (REC, Prometheus, college
  radio).
- 15% trade events / conventions.
- 15% paid search on high-intent compliance/weather terms.
- 10% creative, video demos, testimonials.

Confirm the real budget; the percentages are the durable part.

---

## 9. KPIs & targets (12-month)

- **Acquisition:** free-tool installs (top-of-funnel volume); website organic
  traffic on target keywords.
- **Conversion:** free → paid license rate; paid desktop → SaaS attach rate.
- **Revenue:** MRR from AIRadioPrep + SWR subscriptions; one-time license revenue;
  syndicator B2B contract value.
- **Retention:** SaaS churn; major-version upgrade adoption.
- **Channel:** % of new users attributed to the Nextkast channel and to community
  partners.

Set concrete numeric targets once a current baseline (existing installs/revenue)
is available.

---

## 10. Key risks & mitigations

| Risk | Mitigation |
|---|---|
| Buyers have ~no budget | Free tiers + low one-time prices; lead with compliance/safety (must-haves, not nice-to-haves). |
| Over-association with Nextkast | Emphasize that the tools are standalone and "work with any playout that reads cue-sheet folders"; broaden documented compatibility. |
| AudD / 3rd-party API cost & dependency in CueReady Audio | Usage-based pricing to pass through cost; evaluate fallback recognition. |
| AI content quality/trust (AIRadioPrep) | Human-in-the-loop editing, region scoping, clear sourcing; lead with time-saved framing. |
| Tiny, hard-to-reach market | Community-channel and partner strategy over broad paid media. |
| Regulatory changes (SoundExchange/FCC) | Turn changes into content + product updates — reinforces the compliance wedge. |

---

## 11. Companion documents
- `PRODUCT_CATALOG.md` — per-product positioning, audience, and messaging.
- `90-DAY-ACTION-PLAN.md` — concrete near-term execution calendar.

## Sources
- [ReadyWareLine GitHub org](https://github.com/ReadyWareLine) (repo names/descriptions)
- [NextKast](https://www.nextkast.com/) and [LPFM/Broadcast setup](https://www.nextkast.com/radio-resources/lpfm-and-broadcast-radio/)
- [FCC LPFM](https://www.fcc.gov/media/radio/lpfm) · [REC Networks LPFM inventory](https://recnet.substack.com/p/rec-networks-lpfmus-2024-end-of-year)
- [SoundExchange reporting requirements](https://www.soundexchange.com/service-provider/reporting-requirements/)
- [Prometheus Radio Project — music licensing](https://lpfm.prometheusradio.org/musiclicensing)
- [StationPlaylist / radio automation comparisons](https://gitnux.org/best/radio-automation-software/)
- [Orfium/Soundmouse cue-sheet automation](https://www.orfium.com/cue-sheets/soundmouse-cue-sheet-automation-compliance/)
