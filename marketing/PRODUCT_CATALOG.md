# RRW Product Catalog — Positioning & Messaging

_Companion to `MARKETING_PLAN.md`. Product details marked `[ASSUMPTION]` are
inferred from public repo names/descriptions and should be confirmed against the
private source repos before external use._

> **Every RRW product is an independent application.** Each one performs a
> function playout software doesn't provide natively and produces content the
> playout system then uses (e.g., CueReady generates cue sheets the playout
> consumes). The products don't depend on, attach to, or run inside any
> playout — they create the output and hand it off.

---

## Family 1 — CueReady (Compliance / music reporting)

### CueReady  _(public, flagship)_
- **What it is:** Automated syndicated-show cue-sheet creation and scheduling for
  Nextkast users — or any playout that needs cue sheets placed in playout folders.
- **Audience:** Nextkast users, small stations running syndicated programming.
- **Pain solved:** Manual cue-sheet creation is slow and error-prone; correct
  "as-played" data is needed for music-reporting/royalty compliance.
- **Message:** _"Automatic cue sheets, dropped right where your playout expects
  them. Music reporting without the manual grind."_

### CueReady Audio  _(C#/.NET 9 WinForms)_
- **What it is:** Standalone **AudD-powered** cue-sheet audio scanner for
  syndicated radio shows — identifies songs from audio and builds the cue sheet.
- **Audience:** Stations/syndicators with audio files but no metadata; anyone
  ingesting third-party show audio.
- **Pain solved:** No playlist data for a show file? Scan the audio, get the cues.
- **Message:** _"Point it at the audio, get an accurate cue sheet. Even when the
  metadata isn't there."_
- **Monetization note:** AudD recognition has per-scan cost → usage-based pricing.

### Syndicator-CueReady
- **What it is:** `[ASSUMPTION]` CueReady tailored for **syndicators** distributing
  a show to many affiliate stations — cue sheets generated per show at scale.
- **Audience:** Show producers / syndication networks (B2B, highest value).
- **Message:** _"Ship every affiliate a clean cue sheet, automatically, at scale."_

---

## Family 2 — Prep (Show prep / content)

### AIRadioPrep  _(SaaS — ASP.NET Core 9 backend)_
- **What it is:** AI-driven radio show-prep content delivery SaaS serving
  **country/region-scoped daily content packages**.
- **Audience:** Any small station with no dedicated prep staff; air talent who
  want to sound bigger.
- **Pain solved:** Daily fresh, locally-relevant talk content is expensive/hard.
- **Message:** _"Fresh, local-relevant show prep in your inbox every morning.
  Sound like a major-market show for the price of a coffee."_
- **Role:** Flagship recurring-revenue SaaS — highest LTV in the portfolio.

### PrepReady  _(C# desktop)_
- **What it is:** `[ASSUMPTION]` Standalone desktop show-prep app; likely the
  local client that consumes AIRadioPrep content packages.
- **Audience:** On-air talent at small stations.
- **Message:** _"Your daily prep, organized and on-air-ready."_
- **Role:** Desktop funnel into the AIRadioPrep subscription.

---

## Family 3 — SWR / Weather (Safety)

> "SWR" = Severe Weather Ready. The family segments the same safety capability by
> station type so each buyer sees a product made for _them_.

### WeatherReady  _(C#)_
- **What it is:** `[ASSUMPTION]` Core weather-alerting app for radio.
- **Message:** _"Automatic weather awareness for your station."_

### SevereWeatherReady
- **What it is:** `[ASSUMPTION]` Severe-weather alert automation (NWS-driven
  warnings to on-air/over-the-air action).
- **Message:** _"When the warning drops, your station reacts in seconds."_

### TerrestrialSWR  _(C#)_
- **What it is:** `[ASSUMPTION]` Severe-weather-ready build for **terrestrial**
  AM/FM broadcasters.
- **Audience:** Small commercial/community terrestrial stations.

### LPFMSWR
- **What it is:** `[ASSUMPTION]` Severe-weather-ready build tuned for **LPFM**
  stations and their constraints/budgets.
- **Audience:** The ~2,800 US LPFM stations.
- **Message:** _"Public-safety-grade weather alerting, priced for LPFM."_

**Family message:** _"Keep your community safe and your station compliant when
severe weather hits — automatically, day or night."_ Sell as a low-cost monthly
**safety subscription** (recurring revenue + clear must-have value).

---

## Family 4 — Supporting / Platform

### LibraryReady
- **What it is:** `[ASSUMPTION]` Music-library management/hygiene for stations.
- **Message:** _"A clean, consistent music library — automatically."_
- **Role:** Good free/low-cost top-of-funnel tool.

### RadioReadyWare HelpAgent
- **What it is:** `[ASSUMPTION]` In-product help/support agent across the suite.
- **Role:** Support + in-app upsell surface; reduces support load (retention).

### ReadyWareLine-Compliance
- **What it is:** RRW Software EULA / licensing terms.
- **Role:** Legal/licensing backbone — not marketed, but referenced at purchase.

### updates
- **What it is:** Release-version tag host; products check it on launch for
  available updates.
- **Role:** Update + (potential) in-app messaging channel — a built-in path to
  re-engage existing users with new products and upgrade offers.

---

## Cross-sell map
- LPFM volunteer → **LPFMSWR** (entry) → **CueReady** → **AIRadioPrep**.
- Small commercial owner → **CueReady** (entry) → **AIRadioPrep** → **SWR Pro**.
- Syndicator → **Syndicator-CueReady + CueReady Audio** (entry) → volume/seat
  expansion.
- All paths → **"Station Suite" bundle** for retention and higher ARPU.
