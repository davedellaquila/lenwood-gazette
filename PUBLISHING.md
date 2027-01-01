# Publishing — The Lenwood Gazette

## Edition build (each of Morning / Midday / Evening)
1. Poll the Safety Wire: AlertSCC, City of San Jose emergency alerts, SJFD/SJPD public
   feeds, CHP Golden Gate incidents, NWS Bay Area, Valley Water, VTA service alerts.
2. Pull Today's + Week Ahead public events from the paper's own events desk:
   City of San Jose events calendar, SAP Center, San Jose Theaters, Children's Discovery
   Museum, The Tech Interactive, San Jose Public Library events. **Santa Cruz is in
   the events beat (Dave's direction, Nov 25, 2026 — it is the far side of the SR-17
   run the Hill & Mountain Roads panel covers):** City of Santa Cruz events, Santa
   Cruz Beach Boardwalk, Santa Cruz County parks & libraries, the MAH (Museum of
   Art & History), Kuumbwa Jazz Center, Rio Theatre, Kaiser Permanente Arena.
   Santa Cruz listings run in Today in the Valley + The Week Ahead alongside the
   South Bay, town-named like any other listing, through this same desk step.
   **The Highway 1 coastal towns are in the events beat too (Dave's direction,
   Nov 25, 2026):** the Pacifica → Half Moon Bay → Pescadero → Davenport stretch —
   Pacifica, Montara, Moss Beach, El Granada, Half Moon Bay, San Gregorio,
   Pescadero, Davenport and their neighbors. Desk sources: City of Pacifica and
   City of Half Moon Bay calendars, San Mateo County parks & libraries, Pacifica
   Performances, Año Nuevo State Park, Pigeon Point Light Station, Harley Farms,
   Pie Ranch and the coast's standing venues. Coastal listings run in the same
   two sections, town-named like the rest. **Lenwood's events map is now: South
   Bay + Santa Cruz + the Hwy 1 coastal towns.**
   **The Santa Cruz Mountains wineries are in the beat too (Dave's direction,
   Nov 25, 2026):** winery events, tastings and releases from the Santa Cruz
   Mountains AVA — the Ridge / Mount Eden / Thomas Fogarty / Testarossa country
   above Los Gatos, Saratoga and Cupertino, and down toward Santa Cruz —
   belong in the Lenwood listings alongside the South Bay, Santa Cruz and the
   Hwy 1 towns. Desk sources: the Santa Cruz Mountains Winegrowers
   Association events calendar and the wineries' own event pages, verified
   like any other listing.
   **Saratoga is named explicitly in the beat (Dave's direction, Nov 25,
   2026):** its events and venues — Montalvo Arts Center, The Mountain
   Winery's concert season, the village, Hakone Gardens — belong in the
   Lenwood listings, at the foot of SR-9 where the South Bay meets the
   Santa Cruz Mountains. Desk sources: the venues' own calendars plus the
   City of Saratoga and Saratoga Chamber listings.
   **The Catalyst is a named standing source (Dave's direction, Nov 25,
   2026):** the Santa Cruz concert hall on Pacific Ave — its concert
   calendar is watched as a standing source for the Lenwood listings, the
   way a named venue gets watched rather than swept occasionally. Shows
   there run in the events sections, town-named Santa Cruz, credited to
   the venue's own calendar.
   **🏞️ Featured Place — RETIRED (Dave's ruling, Tue Dec 1, 2026).**
   The section ran one day (Mon Nov 30 – Tue Dec 1, 2026; Scopazzi's
   Restaurant & Lounge was its only feature) and is REMOVED: Dave's
   call is that the paper carries ONE place feature — 📍 Landmark of
   the Day (below) — not two. Do not rebuild the section, its 3-day
   rotation, or its state file (`featured-place.json`, deleted); the
   approved rotation order file (~/workspace/lenwood-featured-place-order.md)
   no longer drives anything. (History: the section replaced the 🍇
   Santa Cruz Mountains Wineries directory, which ran Nov 25–30,
   2026; dated winery events still run in the events sections via the
   winery desk.)
**FRONT-PAGE LAYOUT INVARIANTS (desk fix, Thu Nov 26, 2026 — never rebuild these away): (1) the base stylesheet carries `img{max-width:100%;height:auto}` — Lenwood shipped without it until today, so any unconstrained photo rendered at natural width; (2) the body grid's tracks are `minmax(0,1fr)` single-column and `minmax(0,2fr) minmax(0,1fr)` at ≥760px — the bare `1fr`/`2fr 1fr` forms let a wide item's min-content blow the tracks out (a 1200px photo in MAIN forced the main track to 1200px and squeezed the rail to ~146px on the live page, Nov 26, 2026; the Fiddletown paper's grid has used the minmax(0,…) forms all along). Any rebuild or restyle keeps both rules verbatim; a new section with a wide photo is exactly the case they protect. (3) PHONE STICKY (Dave's direction, Tue Dec 8, 2026 — supersedes the Nov 22/26 all-static phone state): at ≤640px the TOPBAR is static (scrolls away) and the section strip STICKS at `top:0` as the slim minimized bar. History that still binds: the base block's ≤640 `#toc` rule silently LOSES on source order to the ticker block's later `#toc{position:sticky}` (same specificity), so the winning twin lives in the TICKER style block immediately after the sticky rule — it now reads `@media (max-width:640px){#toc{position:sticky;top:0}`; never move it earlier or remove it. The strip's phone top MUST be 0, never the topbar's height: at the desktop offset the strip floats orphaned over the article (Dave's Nov 26 screenshot defect), and the ticker script's `stickTop()` enforces it — it sets the strip's inline top from the topbar's height ONLY when the topbar's computed position is sticky, else 0 (the scroll-spy's line counts only bars actually stuck, same check). Anchor landings: `[id]` scroll-margin-top is 112px desktop, 144px in the 641–900px band (the topbar wraps to ~85px there; combined bars ~129px), 52px on phone (clears the ~43px stuck strip).**

   **📍 Landmark of the Day (Dave's commission, Nov 26, 2026 — the name is
   his pick):** a standing daily feature in MAIN after Car Shows,
   before The Community Wire: `<h2>📍 Landmark of the
   Day</h2>` + `<div class="item" id="landmark-of-the-day">`, with its
   own ticker item. (Since Dec 1, 2026 it is the paper's ONLY place
   feature — see the retired Featured Place note above.) ONE place a day from the Santa Cruz &
   South Bay places database — the pool is every published record in the
   Santa Clara / San Mateo / Santa Cruz county region set (63 at launch:
   33 wineries + 30 food, Alice's Restaurant among them; the pool grows
   as southern records are published, and new records join the un-drawn
   remainder mid-cycle). **Selection is a SHUFFLED DRAW** (the principle
   Dave set for the Fiddletown Featured Marker the same day): no set
   order, NO REPEATS until the pool runs through, then a fresh cycle;
   the database order itself never changes. The desk keeps the run
   ledger (`~/workspace/projects/gazette-buddy/lenwood-places-featured.json`)
   and the next-pick file (`lenwood-places-next.json`, same repo).
   **The Morning Edition sets the day's card:** feature EXACTLY the slug
   the next-pick file names for that file's date, append the ledger entry
   in the same flow, then draw the next day's pick (at random from the
   published pool minus the ledger) and write it into the next-pick file.
   **ADVANCE CHECK:** the card's kicker must carry TODAY's date and No. =
   the ledger's last n + 1 — a card carried forward unchanged is a FAILED
   build (the Fiddletown marker's Nov 20 lesson). Midday/Evening carry
   the card unchanged. **Card format:** kicker "ONE PLACE A DAY FROM THE
   SANTA CRUZ & SOUTH BAY PLACES DATABASE · No. <n> · <DAY MON D, YYYY> ·
   DRAWN IN NO SET ORDER — NO REPEATS UNTIL EVERY PLACE HAS HAD ITS DAY";
   a photo figure ONLY when the record carries a real photo (real-or-none
   — most records have none; the card is text-first by design), captioned
   with the record's photo credit; the body = bold "Name — Town." + the
   record's short_description (the name prefix dropped, the rest
   verbatim); the closing line links the place's own detail card
   (`https://places.lenwoodgazette.com/#/place/<slug>`) and, where the
   record carries coordinates, an Apple Maps link built from them
   (`https://maps.apple.com/?ll=<lat>,<lon>&q=<name>`). Launched Thu
   Nov 26, 2026 with No. 1 = Alice's Restaurant (placed by the desk).
   **Boulder Creek and Felton are in the beat (Dave's direction, Nov 25,
   2026):** the San Lorenzo Valley towns along SR-9 in the Santa Cruz
   Mountains. Their events join the listings with the rest of the expanded
   map (South Bay + Santa Cruz + Hwy 1 coastal towns + SCM wineries +
   Alice's). Desk sources: San Lorenzo Valley Chamber of Commerce, the
   towns' community calendars, Roaring Camp Railroads (Felton), Henry
   Cowell Redwoods State Park, the SLV Museum and the towns' standing
   venues.
   **DWA events print from the database (Dave's direction, Nov 25, 2026):**
   DWA — the driving club behind the Sierra Rally — is a standing source;
   Events Buddy enters its announcements in the Gold Country events
   database as they appear. Each edition also checks that database for
   DWA events falling inside this paper's coverage map (rally and tour
   days run in the Bay Area, the Santa Cruz Mountains and the coast as
   well as the Sierra) and prints them in the events sections like any
   other listing — the event name linked to its database detail page
   (https://events.fiddletowngazette.com/?event=<slug>#/event/<slug>) and
   credited to the database, per the database link rule. **SCBMCC joins on
   the same terms (Dave, Nov 25, 2026):** the same database check covers
   SCBMCC events — a standing source whose events print from the DB
   wherever they fall in the map.
   **Alice's Restaurant is a named standing venue in the beat (Dave's direction,
   Nov 25, 2026):** the landmark at the SR-84 × Skyline Blvd crossroads in
   Woodside (17288 Skyline Blvd) — the Peninsula's classic car-and-bike
   gathering spot, in the middle of the roads the Hill & Mountain Roads panel
   covers. Its events and gatherings belong in the Lenwood listings — dated
   events in the events sections, and its weekend car/bike gatherings watched
   by the Car Shows desk under step 9. Source: the restaurant's own site and
   posted event listings, verified like any other listing.
   (The Fiddletown Gazette is unchanged — its beat stays Amador/Foothills-local.)
   **EVENT ORDERING (Dave's standing rule, Thu Nov 26, 2026): everywhere the
   paper lists events — Today in the Valley, The Week Ahead, Car Shows, and the
   dated items inside Around Town — events print in DATE ORDER: soonest first,
   furthest away last, no exceptions by section. Within one day, holiday
   events list before non-holiday ones, then by start time (Dave's Nov 22
   design, confirmed Nov 26, 2026); a day's untimed items follow its timed
   ones. A multi-day event sorts by its FIRST day. Closures and standing notes are not events and keep their places
   after the day's events.** (First audit, Nov 26, 2026: Today in the Valley
   printed the 8:30 AM Turkey Trot ahead of the 5:30 AM Turkey Cup — swapped on
   the spot.)
   **NO DAY HEADINGS IN LENWOOD'S OWN LISTINGS (Dave's correction, Fri Nov
   27, 2026): the by-day grouping belongs on the Christmas events page, NOT
   on this paper. Lenwood's Today in the Valley and The Week Ahead stay a
   continuous stream in the date order above — do not regroup them under
   day headings. (A grouping shipped briefly on Nov 27 was reverted the
   same day at Dave's direction.)**
   **THE WEEK AHEAD STARTS TOMORROW (Dave's content rule, Sat Nov 28,
   2026): The Week Ahead must NOT repeat today's events — they are already
   covered in Today in the Valley above it. The Week Ahead covers tomorrow
   through the days after only; when building it from the events database
   or any listing source, EXCLUDE the edition's own date. An event dated
   today belongs in the today sections only, never in The Week Ahead. (A
   continuing multi-day run may appear in The Week Ahead dated from
   tomorrow, as Christmas in the Park does.) First check, Nov 28, 2026:
   the live Week Ahead already ran Sun Nov 29 → Sat Dec 5 with zero items
   dated the edition's own day — the rule is recorded so rebuilds keep it
   that way.**
3. Around Town: city public notices, road-work/permit postings, public meeting agendas.
4. Community Wire: official/public Facebook pages only — summarize in our own words,
   attribute to the posting page, link the original. Never copy wholesale. No private
   groups unless Dave names them; never join a group unilaterally.
5. Weather: NWS API, San Jose / Bay Area zone.
6. Write the Lead by editor's judgment. Quiet day = honest quiet-day lead.
7. **This Day in History (standing feature, added Oct 31, 2026 at Dave's direction):**
   keyed to the edition's calendar date. The **Morning Edition sets it**; Midday and
   Evening **carry it forward unchanged** unless correcting it. A few crisp items, each
   with its year, in our own words from public historical sources, attributed/linked.
   **Local first** — San Jose & Santa Clara Valley (1777 pueblo founding, the 1850
   first-state-capital era, the orchard years, Winchester and tech milestones; standing
   sources: San Jose Public Library's history timeline, History San José, NPS/local
   landmark records). A wider California/national item runs only when the local well
   runs dry for that date — and the section may say so honestly. Lives in the front
   page sidebar (`#history`, after Weather). (An Oct 31 relay briefly moved it and
   the Star Chart into the main column; Dave clarified that layout call was for the
   Fiddletown paper only, and the move was reverted the same morning.)
8. **Weather Events (standing treatment, added Oct 31, 2026 at Dave's direction —
   "obviously the weather events"):** weather *events* are news, not just a forecast
   box. Each Morning Edition scans the NWS Bay Area forecast discussion and outlooks
   for events — storm systems moving in, atmospheric rivers, heat and freeze events,
   wind events, air-quality changes — and writes them as news items in the Weather
   Events block (`#weather-events`, under the Safety Wire): what it is, when it
   lands, what it changes. **Safety-relevant events are promoted into the Safety
   Wire itself**, and qualifying ones (severe-weather warning, flood notice) fire the
   out-of-cycle banner per the hourly poll rule. Set in the Morning; updated at
   Midday/Evening whenever the event picture changes.
9. **Car Shows (standing section, added Nov 1, 2026 at Dave's direction):** **EMPTY-CIRCUIT SUPPRESSION (Dave's standing rule, Mon Dec 21, 2026 — both papers): when the edition's car-shows pull returns NO upcoming shows or meets, the section does not run at all — no heading, no card, no filler "quiet day" item, and no nav/tape entry; it returns on its own the first edition whose pull has at least one upcoming show or meet.** the paper
   carries a 🏁 Car Shows section (`#car-shows`, main column after The Week Ahead)
   listing Bay Area car shows — the South Bay (San Jose, Willow Glen, Morgan Hill,
   Los Gatos, Santa Clara, Gilroy, the Peninsula), the **North Bay included** (Marin,
   Sonoma, Napa), and a rare "worth the drive" exception for a major show just outside
   (e.g. Goodguys at Pleasanton). **ORDER (Dave's direction, Mon Dec 7, 2026 — the
   section now follows his Nov 26 standing rule that events list in date order
   everywhere): the shows print strictly by DATE, soonest first, then by START TIME
   within a day; an entry with no start time sorts at the END of its day; the
   Alice's Restaurant watch note stays LAST. The old editorial order ("South Bay
   first · This weekend first") is RETIRED — never rebuild it. The section deck
   line reads "In date order · One-off shows and recurring meets alike."** One-off shows AND recurring meets (cars & coffee, cruise-ins)
   both count. The car-show desk sweeps the public calendars every edition
   (CarCruiseFinder, NorCal Car Culture, club calendars like the Redwood Empire Early
   Ford V8 Club, Goodguys, Eventbrite public listings), verifies date/time/place
   against the listing, and writes items in our own words with the source credited.
   Each Morning Edition rebuilds the section (the coming weeks' shows, in the
   date order above); Midday/Evening carry it forward unless a listing changes —
   and any change they make keeps the date order. Public events
   only, same privacy gate. **Alice's Restaurant (Woodside, SR-84 × Skyline Blvd)
   is a standing watch for this desk** — its weekend car-and-bike gatherings are
   in scope whenever they are publicly posted (Dave, Nov 25, 2026).
   **LINKS RULE (Dave, Nov 1, 2026): every listed event's name links to its real event
   or source page** — the organizer's event page, the venue's event page, or the
   calendar page the listing was sourced from. Only URLs actually verified (opened or
   returned by search) — never a guessed or constructed address. An event with no
   findable page runs unlinked, and the edition report names it as unlinked. Verify
   date/day/terms against the ORGANIZER's current page when one exists — calendar
   aggregators go stale (the Nov 1 Cars & Croissants correction: the organizer's 2026
   season runs Sundays, not the fourth-Saturday pattern the blogs still repeat).
   **PHONE NUMBER RULE (Dave, restated Dec 5, 2026 — applies everywhere in the
   paper, front page and standing pages alike): every phone number shown to
   readers is a tap-to-call link** — `<a href="tel:+1NNNNNNNNNN">(NNN) NNN-NNNN</a>`,
   display text unchanged. A number printed as plain text is a defect. (Dec 5,
   2026 audit: the front page carried no phone numbers that day; the one plain
   number on the site — (408) 647-2136 on tables.html — was wrapped the same day.)
10. **Star Chart (standing feature, added Oct 31, 2026 at Dave's direction):** tonight's
   sky over San Jose & the valley — an evening star chart, moon phase, which planets
   are up, and notable events (meteor showers, bright passes, eclipses when they
   come). **Pitched honestly for valley light pollution:** lead with what a city
   reader can actually see (Moon, planets, boldest stars), then what a short drive
   up Mt. Hamilton toward Lick Observatory opens up. Public astronomy sources
   (EarthSky, StarWalk, timeanddate, Almanac), in our own words, attributed/linked.
   Set in the Morning Edition; carried forward at Midday/Evening unless correcting.
   Lives in the sidebar (`#sky`, after This Day in History).

## Pre-publish privacy gate — EVERY item, EVERY edition
- [ ] Public source? (agency alert, public notice, venue/business public posting)
- [ ] Public event? (openly published public listing, for events)
- [ ] No private names or addresses? (no residents' private data, no home addresses,
      nothing from Dave's mail, calendar, or private accounts)

Any box unchecked → the item does not print.

## One fact, one home — no duplicated weather or road reporting (Dave's direction, Jan 1, 2027)

Dave, Jan 1, 2027: "On the gazette, make sure to reduce or eliminate the duplication of
reporting on the weather and road conditions." Every weather or road fact is stated
ONCE, in its home section; every other section points briefly instead of restating.
De-duplication, not cutting coverage — no reader-needed information gets lost; it
lives in its home and the pointers lead there.

- **Safety banner** — the alert headline and the actionable essentials only (what,
  where, the evacuation site and its phone number when there is one), one line on
  what changed since the last banner, a compact source line, and a pointer to the
  Safety Wire. Never a roads recital, a forecast, a transit summary, or a
  source-by-source status review — those live in their sections.
- **The Lead** — the day's story in brief: headline-level mentions with pointers
  ("it leads the Safety Wire", "Weather Events has the full forecast"). No forecast
  numbers, no road-by-road detail, no transit detail.
- **Safety Wire** — the home for safety facts: evacuation orders and warnings,
  weather ALERT status (watches/warnings in force, and that none stands), agency
  status (city, county, water district), and transit service status (schedule,
  reroutes, bus bridges). Forecast amounts and temperatures do NOT live here —
  they are Weather Events' — and road-by-road conditions do NOT live here either:
  the Safety Wire's roads item is a one-line summary pointing at the panel.
- **Weather Events** — the home for the forecast: today's and tonight's weather,
  amounts, temperatures, and the outlook (the next storm, the weekend). Alert
  status is named only as a pointer to the Safety Wire.
- **Hill & Mountain Roads** — the home for road conditions, road by road: every
  closure, control, and clear report lives in the panel's own lines and nowhere
  else in full. Other sections may say "the freeways are clear; one closure left"
  in a single clause, never the list.
- **Around Town** — headline briefs with pointers only ("See the Safety Wire",
  "See Weather Events", "See Hill & Mountain Roads"); it restates no fact beyond
  the headline phrase that names it.

Before publishing, scan the built page for the day's top weather and road facts
(the active alert, each closure, the forecast amounts): each may appear in full
exactly once. A second full telling is a failed build — trim it to a pointer.

## Hourly safety poll
Between editions, re-poll the Safety Wire hourly. A qualifying event (evacuation order
or warning, major freeway closure, severe-weather warning, flood notice) triggers an
out-of-cycle banner at the top of `index.html` (`#safety-banner`), stamped with its time.
Routine changes wait for the next edition. The banner follows the compact format in
"One fact, one home" above: headline, actionable essentials, what changed, compact
sources, pointer to the Safety Wire — never a full recital of roads, weather, or
agency status.

## Archive
Each edition is saved as `editions/YYYY-MM-DD-{morning,midday,evening}.html` and linked
from `archive.html`. The masthead always shows when the front page was last rebuilt;
every item carries a timestamp and source.


**Standing element — pull-to-refresh (added Nov 1, 2026, at Dave's direction):** the
front page and archive carry a `PTR:BEGIN … PTR:END` block before `</body>` (indicator
pill + touch handler that reloads the page on a pull from the top). Every edition
rebuild must PRESERVE this block verbatim. Added to both gazettes the same day.

**Standing element — section collapse toggles (experiment, Dave's direction,
Nov 25, 2026):** the front page carries `<style id="gz-collapse-style">` +
`<script id="gz-collapse-script">` before `</body>` — PRESERVE BOTH verbatim in
every rebuild. The script turns the leading icon of every section heading (h2)
into a collapse switch (headings with no icon get a ▾ chevron switch): clicking
hides the section's body (the siblings up to the next h2, never scripts/styles,
never the colophon footer), clicking again re-expands; the choice persists in
the reader's localStorage keyed by the section's stable id, so it survives
reloads and carries across editions; a jump link into a collapsed section
auto-expands it. **New-content rule (Dave, Nov 25, 2026):** alongside the
collapsed flag the script stores a hash of the section body the reader last
saw (vote UI excluded); on load, a section whose body differs from the stored
hash renders EXPANDED and the marker refreshes — updated content opens on its
own, and a re-collapse then holds until the content changes again. The script
is generic — it binds whatever h2 sections the rebuilt page contains — so no
per-edition wiring is needed beyond preserving the two blocks.

**Standing element — the TICKER BAR table of contents (added Nov 4, 2026, at Dave's
direction; designed on The Fiddletown Gazette and ported here the same day):** the
front page carries a `<nav id="toc">` "IN THIS EDITION" strip under the masthead —
ONE sticky row in ticker style that sticks directly under the sticky topbar (JS
measures the topbar height; CSS fallback top:52px) while the section list slides
horizontally: drag with a mouse, swipe on touch, • separators, edge fades + chevrons
at whichever end has more to slide to, one gentle nudge on load (never under
prefers-reduced-motion, never auto-scrolls). It is SELF-BUILDING: the builder script
before the PTR block rebuilds the items on every load from the page's own <h2>s —
an <h2>'s own id wins, then its content div's id; an <h2> with neither gets a slug
id assigned at runtime. Anchors are baked in for the lead (`#the-lead` on the
section) and the rail headings (`#around-town`, `#weather`, `#history`,
`#star-chart`). Every edition rebuild must PRESERVE: the nav block, the ticker
styles in <head>, the builder + ticker-behavior scripts, and the
[id]{scroll-margin-top} rules (jumps land below both sticky rows). The static items
in #toc-list are only a no-JS fallback; never maintain them by hand.
**Ticker behavior UPGRADED Nov 22, 2026 (Dave's bug report: "the ticker sits
static while the rest of the page scrolls" — Lenwood still carried the Nov 4
script above; the Nov 5–16 upgrades had landed on Fiddletown only).** The
behavior script is now Fiddletown's current one, transplanted verbatim: the
tape **drifts on its own at 36 px/s in a seamless loop** (the item set is
duplicated once and the scroll position normalized inside the seam) at the
top of the page; a **scroll-spy** tracks the reader — as the page scrolls,
the current section's chip lights up (`.ticker-item.on`: accent + gold
underline) and the tape re-aligns so that chip is on screen, the drift
parking while the reader is down in the paper; drag by mouse or touch
pauses the drift (resuming after an idle beat) and a hand placement stands
until another section is reached; the "In this edition" slug is also a
drop-down menu of the same items. All of it stands down under
prefers-reduced-motion. Supporting styles: `.ticker-item.on`,
`.ticker-slug{cursor:pointer}` + `.tm-caret`, `#ticker-menu`, and
`#toc-list{touch-action:pan-x pan-y}`. Edition rebuilds preserve the
transplanted script and these styles exactly — do NOT regress to the
Nov 4 behavior described above (kept for history).

**Site icons (added Nov 1, 2026):** the site root carries Dave's custom icon set —
`favicon.ico`, `favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png`,
`icon-192.png`, `icon-512.png`, and `site.webmanifest`. The `<head>` icon/manifest
link tags on index.html and archive.html are standing elements: every edition
rebuild preserves them (and new snapshots inherit them from the front page).


**Standing element — photo viewer (added Nov 1, 2026, at Dave's direction;
FILL-THE-VIEWER revision Dec 4, 2026, Dave's rule):** every page of the paper
carries an `LBX:BEGIN … LBX:END` block before `</body>` — a full-screen photo
viewer: tapping any photo opens it on a dark backdrop with the photo FILLING
the viewer — the stage takes the whole screen and the photo scales up or down
to the largest size that fits, aspect preserved, never a small centered
thumbnail (Dave's Dec 4, 2026 instruction, restating his Nov 3, 2026
fleet-wide newspaper lightbox standard). Photos sharing one block/article
form a gallery: ‹ › buttons and a position count (n / N) appear when the
block holds more than one photo, and the arrow keys step through it. A photo
carrying a `data-stream` attribute (the Hill & Mountain Roads Caltrans
cameras) offers a ▶ Watch live pill centered on the photo: the stream plays
in the stage — hls.js from CDN where MSE is available (most desktop
browsers), native HLS where it isn't (iPhone/iPad Safari) — and any
failure falls back to the still with a
note in the caption; stepping or closing stops the stream. (The pattern
mirrors the Fiddletown paper's pass cameras, whose YouTube-live stills play
in their viewer the same way.) Photos
wrapped in a link keep their link (archive thumbnails open their edition —
they are navigation, not article photos). The way out is a 56px ✕ button
(top right, unmissable), a tap on the backdrop (the letterbox around the
photo counts), or Esc. Markup and script travel together in the one block
(a sibling page once shipped viewer markup after its scripts and taps
silently did nothing — never split this block). Every edition rebuild must
PRESERVE it verbatim.


**Section removals — batch 2 (Dave's direction, Tue Nov 24, 2026):** the standalone lower **Weather** section (`#weather`, which ran below the Community Wire here) is REMOVED from this paper too — weather lives in the forecast panel up top and the Safety Wire; the 🌦️ Weather Events section up top is a different section and STAYS. **What We're Listening To** has never run in the Lenwood Gazette — nothing to remove, and do not add it (removed fleet-wide the same day; Fiddletown's Listening Archive page stands as an archive).


**Section removals — fleet-wide (Dave's direction, Tue Nov 24, 2026):** Date Night, Featured Pets, and On the Wing were removed from the Gazette lineup. Checked against this paper the same day: **none of the three has ever run in the Lenwood Gazette** — nothing to remove here, and do not add them; the removal stands as the lineup rule for both papers.


**"Why This Paper Is Free" (Dave's piece, approved as drafted Tue Nov 24, 2026):** the publisher's standing statement, Lenwood-localized (neighbor project not a business; no ads and no tracking — readers are neighbors, not inventory; honest about costs, the tip jar as thanks, never a pitch; the promise that the paper stays free whether anyone tips or not). It runs in a new **From the Editor's Desk** section on the front page from Tue Nov 24, 2026 (four-day clock — retire from the front page in the Sat Nov 28 Morning edition) AND stands permanently at **why-free.html**, linked from the colophon (this paper's About surface). Text is Dave-approved VERBATIM — carry exactly; the only presentation added is the tip-jar link. The Fiddletown Gazette carries its own localized twin under the same arrangement. **The Struck Cookie (placed Nov 24, 2026 at the foot of the item, Jonny's polished PNG at `images/struck-cookie-mark.png`, identical to Fiddletown's): Dave ruled the same day that the cookie block is STANDING — when this piece retires in the Sat Nov 28 Morning edition, MOVE the block (mark + "This paper sets no cookies." / "Struck through by the editor — permanently." / the local-notes footnote, unchanged) into the front-page COLOPHON as standing furniture; until that edition it stays at the foot of the piece. Add it alongside the colophon's existing lines without altering them.**


**Standing element — THE PRIVACY SEAL — REMOVED at Dave’s direction Wed Nov 25, 2026 (stood Nov 23–25, 2026; do NOT restore in any rebuild — the anchor, its style block, and the 38px masthead clearance margin are gone from the front page; the Nov 24 drawer-clearance fix and the tip-pill flag in this passage are CLOSED as moot; the asset file remains in the repo, unused). Historical record of the seal as it ran: (Jonny's Seal 2, Dave's pick + build order, Nov 23, 2026):** the die-cut Privacy Seal (rim "WE COUNT READERS · NEVER TRACK THEM", center ALWAYS FREE, "tips welcome") stands on the masthead's bottom-left corner in EVERY edition — preserve it in every rebuild. Form: `<a class="gz-seal">` as the masthead's last child, asset `images/seal-2-lenwood.png`, linking https://ko-fi.com/davedellaquila (the same destination as the header tip pill — no new plumbing); styles in `<style id="gz-seal-style">` (100px, +7° tilt, bottom:-33px so a third hangs below the rule, z-index 60; phone 96px — never below 92px). Design record: ~/workspace/gazette-always-free/design.md (Decision section). The seal and the older gradient header tip pill now both invite tips in the header stack — the pill is RETAINED until Dave rules (flagged to him Nov 23, 2026). The Fiddletown Gazette carries the same seal in its own dress under the same rule. **Drawer clearance (Nov 24, 2026, from Dave’s iPad screenshot of the Fiddletown paper; same collision confirmed here):** the seal’s z-60 beat both section menus, so with a menu open the sticker floated over its left entries. The seal style block now hides the seal while either menu is open (`body:has(#brand-menu:not([hidden])) .gz-seal, body:has(#ticker-menu:not([hidden])) .gz-seal{visibility:hidden}`) and restores it on close; placement and size unchanged. Preserve the rule in every rebuild.


**Standing element — tip jar crossings with the pause (added Nov 5, 2026, at Dave's
direction):** the front page carries a `TIPFLY:BEGIN … TIPFLY:END` block before
`</body>` — the traveling tip jar (the sister paper's repertoire: race / tumble /
march / bounce / sneak / victory, first crossing ~40s after load, then about one
every couple of minutes, smoke puffs on the race, all skipped under
prefers-reduced-motion). Dave's rule: **on every crossing the jar PAUSES about a
second directly underneath the Tip Jar pill** (its position is measured from the
pill's live rect, it settles just below the pill with a small bow, and the pill
glows during the pause) — and during the pause the jar performs ONE brief effect
picked at random from Dave's menu (spin · bounce · expand · grow · shrink ·
pulsate), never the same effect twice in a row — then continues its route
unchanged. Every effect lands back at neutral as the pause ends, so the
crossing resumes without a snap, and the system works across all six gaits. Every edition
rebuild must PRESERVE this block verbatim.


**Standing element — text-size control with the REBASED scale (added Nov 5, 2026, at
Dave's direction):** the front page and archive carry Dave's text-size control in the
top bar (small A · five dots · big A, before the Tip Jar; boot script `fsctl-boot` +
`fsctl-style` in the head, behavior script `fsctl-script` before </body> — preserve
all three pieces in every rebuild). **The scale, rebased Nov 5, 2026 (with Dave's ceiling amendment the same evening):**
seven levels — **1 = 100%, 2 = 108%, 3 = 116%, 4 = 125%, 5 = 135%, 6 = 145%,
7 = 155%** — where level 1 (100%, the old middle "normal") is both the SMALLEST
setting and the DEFAULT: a reader who never touches the control gets exactly
today's reading size. Standing spec: floor = the old normal, ceiling = at least
two sizes above the old 116% maximum — this scale's 155% top clears that with
room to spare, and the steps stay ~8–10 points apart (extended, not stretched). The choice persists per
reader in localStorage under 'lg-font-size'. (Same control and same rebase on the
sister paper; her storage key is 'fg-font-size'.)

**Text-size MECHANISM (Dave, Sat Nov 28, 2026 — supersedes the zoom mechanism in the **FEATURE-BLOCK PINS (Dave's refinement, Sat Nov 28, 2026): the control scales only flowing prose — composed panels, data tables, directory listings and boxed feature cards keep their designed size. The Lead (with its forecast panel and top summary) sits outside the scaling container and never scales. Lenwood pins in the fsctl block: `#hill-roads`, `#landmark-of-the-day` at 16px (Fiddletown pins its passes table + pass-cams panel the same way). Article/story/wire prose and rail prose scale; headlines never do.** **RANGE REDUCED (Dave, Sat Nov 28, 2026, 08:03 PT): now that only body text scales, the old range was too wide — the ladder is redistributed evenly across 16 → 44px (16 / 20.7 / 25.3 / 30 / 34.7 / 39.3 / 44); the new maximum (44px) is about the old step 4–5 (39.2–48.8px), the minimum is unchanged. This supersedes the Nov 27 widen-the-steps direction. The marked elements' ladders scale by the same ratios (weatherbug tops at 37.1px, card titles at 46.8px, card venue/descriptions at 41.2px). Applied to both papers' fsctl blocks (all Lenwood standing pages included).**
passage above):** the control scales BODY COPY ONLY. The fs levels set `font-size` on
the page's content container (`:is(.grid,.footer)` on the front page, `main` on the
standing pages, the entries `ul` on the archive) at 16/20/24.8/31.2/39.2/48.8/60.8px;
headers, the masthead, the top bar and the tip jar keep their designed size and
position at every level, so the sticky furniture and the jar crossings are never
disturbed by a size change. The whole-page CSS-zoom mechanism (including the Nov 27,
2026 widenings to 3.8×) is RETIRED — at enlarged zooms it broke the sticky top
bar/ticker and displaced the tip-jar flyby. The `text-size-adjust:none` rule STAYS
(it stops iOS Safari's autosizer from re-pinning the enlarged body text), and the
enlarged levels carry an `overflow-wrap:break-word` rule for unbreakable strings.
Storage key, boot, dots and buttons unchanged.
**Scope REFINED (Dave, Sat Nov 28, 2026): the control scales ONLY the running
text within a section. Fixed at every setting: headlines and section headlines;
the masthead and tip jar; and special-feature blocks — Dave's named example is
the summary paragraph at the top of the page (the Lead's body paragraph) —
scaling those makes them wrap weird. The model: prose inside a section scales;
everything structural or feature-boxed doesn't.** (The weather block was named
as a fixed example in the first version of this refinement; Dave WITHDREW that
example the same morning — see MARK #1 below.)
**TYPE-SCOPE MARKS (Dave, Sat Nov 28, 2026 — he marked elements one by one
and his marks are the spec; the set below is the settled scope). PARITY
RULING + BUILD (Dave, Sat Nov 28, ~16:00 PT): apply the SAME type-size
rules to Lenwood as are in effect for the Fiddletown Gazette — full
parity. The earlier build hold is LIFTED and the package is IMPLEMENTED
on the front page: the range (below) already landed in build 57d4b99;
the marked-element scope landed the same afternoon. Settled scope —
SCALES: the weatherbug under the masthead; the Lead's summary paragraph;
event cards' title, venue/location line and description; section
intro/deck paragraphs; (Fiddletown's Zen saying + reflection — Lenwood
has no Zen card). FIXED: headlines and section headlines, small-caps
kickers, photo captions, the masthead, the tip jar, event-card time
labels and SOURCE lines, quote-card attribution lines, and the pinned
feature blocks (the retired Wineries directory).
**BOTH remaining feature-block pins were REVERSED by Dave on Tue
Dec 8, 2026 — no feature block is pinned any more. The Landmark card
went first (his bug report — the whole section sat at its fixed size
while the rest of the paper scaled), then the Hill & Mountain Roads
panel the same morning ("this section should adhere to the size
setting as well"). Both sections now scale whole: body prose with the
container ladder, and their small lines (the Landmark's .meta kicker
and links lines; the panel's .meta header and camera captions) at
.75em so each section grows proportionally. Never re-pin either.**
**RANGE (Dave, Sat Nov 28, 08:03 PT; LANDED in build 57d4b99): the
control's range SHRANK — the old 60.8px maximum was too big. The ladder
is now 16 / 20.7 / 25.3 / 30 / 34.7 / 39.3 / 44px, redistributed evenly
from the unchanged 16px minimum to the new 44px maximum (≈ the old step
4–5 of 7). This SUPERSEDES the Nov 27, 2026 widen-the-steps asks (the
+15% ladder, then the +25% ladder topping out at 380%).**
**BUILDER CONVENTION for event items (from the parity build): every
event item in Today in the Valley, The Week Ahead and Car Shows is
emitted as `<p><b><span class="ev-time">DATE/TIME</span> — TITLE</b> ·
VENUE — DESCRIPTION <span class="ev-src">Source: …</span></p>` — the
ev-time span carries the item's leading date/time label (time-only in
Today, date+time in The Week Ahead and Car Shows) and the ev-src span
carries the trailing "Source: …" line; both are pinned at 16px by the
fsctl stylesheet while the rest of the card scales. Rebuilds must emit
and preserve these spans. The weatherbug and Lead rules live in the
fsctl-style block (`html.fs-N .weatherbug` / `html.fs-N .lead
p:not(.meta)` ladders from their 13.5px / 16px designed sizes).**
- **MARK #1 — the weather/conditions summary block directly under the
  masthead (Lenwood's `.weatherbug`): SCALES.** (Marked first on the
  Fiddletown paper's dark conditions/road-status card; same mark applied to
  Lenwood's equivalent block.) Supersedes the withdrawn "weather block
  fixed" example above. IMPLEMENTED in the parity build: the fsctl-style
  block carries an `html.fs-N .weatherbug` ladder from its 13.5px
  designed size.
- **MARK #2 (provisional) — the top summary paragraph (Lenwood's Lead body
  paragraph, the long prose paragraph near the top summarizing the day's
  events and weather): SCALES.** Circled by Dave with no caption on the
  Fiddletown paper; recorded as SCALES per Mark #1's convention, and
  PROVISIONAL — Dave was told to correct it if he meant stays, and any flip
  will be relayed and recorded immediately. Supersedes (provisionally) the
  refinement's "summary paragraph fixed" example and the default below.
  IMPLEMENTED in the parity build: the fsctl-style block carries an
  `html.fs-N .lead p:not(.meta)` ladder from 16px; the Lead's headline
  and meta stay fixed. (No longer provisional — Dave's parity ruling
  adopted the settled Fiddletown spec, which includes this mark.)
  **SELECTOR FORM (Dec 22, 2026, Dave's catch on the Fiddletown page):**
  ladder rules for build-emitted copy use DESCENDANT selectors, never
  child combinators — a build that wraps the Lead body (or any scaled
  copy) in a container div silently breaks a `>` rule and the text sits
  at base size at every level. Fiddletown hit exactly that (their lede
  froze at 16px); the Fiddletown desk checked Lenwood's served page the
  same morning and confirmed CLEAR — our ladder is descendant-form and
  the lede + Safety Wire scale 16 → 20.7 → 25.3. Keep it that way.
- **MARK #3 (provisional) — event cards: the event TITLE, the 📍 location
  line, and the DESCRIPTION paragraph SCALE. The TIME label at the card's
  top and the small-caps SOURCE/metadata line at the bottom stay FIXED**
  (not circled — fixed by default). Was provisional like MARK #2; Dave's
  parity ruling adopted it as settled. IMPLEMENTED in the parity build:
  event items carry `.ev-time` / `.ev-src` spans pinned at 16px (see the
  BUILDER CONVENTION above) while the title, location and description
  scale with the section prose.
- **MARK #4 — a section's INTRO/DECK paragraph (the prose paragraph under
  a section headline) SCALES — intro paragraphs count as prose.** Section
  headlines and small-caps kickers stay FIXED. Photo captions are
  UNMARKED so far (no ruling; leave them as they are until marked).
  Lenwood application: prose intros inside the scaled containers move
  with the control as section prose. Our one standfirst DECK line in an
  unpinned section — the Car Shows deck ("In date order · One-off shows
  and recurring meets alike"), a .meta-styled sentence under the section
  headline —
  counts as prose under this mark: it carries class `deck` and scales
  from its 12px designed size on its own ladder in the fsctl-style
  block. Rebuilds keep the `deck` class on that line (and add it to any
  future section deck in an unpinned section); pure label kickers keep
  the fixed .meta size and never get the class. The Hill & Mountain
  Roads panel WAS a pinned feature block until Dave reversed the pin
  on Dec 8, 2026 (see the pinned-list note above) — its contents now
  scale as section prose under this mark, its small lines in em.
- **MARK #5 (provisional) — NOT APPLICABLE to Lenwood: this paper carries
  no Zen for Today card** (checked Nov 28, 2026: no Zen content in the
  paper). The mark, for the record and for any future quote card here: the
  featured quoted line itself SCALES; the reflection prose scales under
  the general prose rule; the attribution line at the card's bottom is
  metadata — FIXED, like event-card SOURCE lines.
- Defaults: headlines/section headlines FIXED, masthead FIXED, tip jar
  FIXED, section prose SCALES. (The desk's first measurement pass on
  Nov 28, 2026 verified the pre-marks scope; the parity build was then
  verified by rendered measurement at phone width, min vs max: the
  weatherbug, Lead summary, event-card titles/descriptions and section
  intros scale; masthead, headlines, tip jar, event time labels, source
  lines and the pinned blocks measure identical at both levels; zero
  horizontal overflow. Rebuilds must keep this scope and never size a
  headline in em.)

**Standing layout — top bar distribution (Dave's direction, Nov 22, 2026):**
the top bar's items (paper name · nav · text-size control · reader count ·
Tip Jar) spread EVENLY across the row's full width — `.topbar` carries
`justify-content:space-between` and NO auto margins push groups around (the
old `nav{margin-left:auto}` bunching is gone). At ≤640px (phone portrait)
the row groups deliberately instead of crowding (Dave's addendum, Nov 22):
Tip Jar takes order 1 so row 1 is paper name + Tip Jar spread edge to edge;
the text-size control and the reader count take order 2 on row 2, also
spread; the nav drops to its own full-width row (order 3) and spreads its
links with `justify-content:space-between` too; the Tip Jar carries no auto
margin.
Applies to the front page, the archive, and every standing page that clones
the top bar; edition rebuilds preserve it.


**Standing element — visitor counter beacon (Analytics Buddy; recorded Nov 6,
2026; endpoint LIVE Nov 15, 2026):** Dave chose a Dave-owned Cloudflare Worker
counter for the fleet (this paper, Fiddletown, the dashboard, dellaquila.com):
unique visitors per page/edition via a daily-rotating salted hash (sha256 of
daily salt | site | IP | UA) — hashes only, deleted at day close, no cookies, no
raw IPs, aggregate counts only. **Dave completed the Cloudflare deploy on
Nov 15, 2026; Astro verified the Worker end-to-end, and the desk wired it the
same day.** The live endpoint is
`https://visitor-counter.dave-5d7.workers.dev` — the beacon block travels as
`BEACON:BEGIN…BEACON:END` before `</body>`:
- `<script async src="https://visitor-counter.dave-5d7.workers.dev/beacon.js" data-site="lenwood-gazette"></script>`
  rides the front page, the Editions Archive, and every future edition snapshot
  (snapshots are born carrying it; counts are fetched live at view time, so frozen
  snapshots are NEVER edited after publication to change a count).
- Counts show with `<span data-visitor-count></span>` (counts the page it sits
  on) — the front page carries it in the colophon "Readers:" line; on archive
  listings use `<span data-visitor-count data-count-path="/editions/YYYY-MM-DD-<edition>.html"></span>`.
- Editions published before the beacon landed (before Nov 15, 2026) cannot be
  counted retroactively; they start at zero under the archive's "tally from
  Nov 15, 2026" note.
- **Header reader count (added Nov 22, 2026, Dave's request — same treatment
  as the Fiddletown Gazette's masthead):** the front page's top bar carries
  `<span class="tb-readers" title="…">👁 <span data-rc-today></span> /
  <span data-rc-total></span></span>` immediately before the Tip Jar pill
  (readers today / all-time). **Fill mechanics (verified Nov 22, 2026 by
  reading the served beacon.js):** beacon.js fills ONLY `[data-visitor-count]`
  spans — it never touches the rc pair (Fiddletown's rc numbers are static
  text baked into its HTML). So the BEACON block carries a small RC filler
  script after the beacon tag that fetches `/counts?site=lenwood-gazette&paths=/`
  and fills the pair live from the front-page counts; it fails silent.
  Rebuilds preserve the filler with the rest of the BEACON block. Front page
  only — the archive does not carry the header pair (matching Fiddletown). The tooltip is
  Fiddletown-style and honest: today over all-time, one count per reader per
  day by a scrambled code discarded nightly, and it states THIS paper's first
  counted day — **Nov 15, 2026** (beacon wired and live that day, commit
  aca2e8c; the date coincides with Fiddletown's because Dave deployed the
  Worker for both papers the same day — it is Lenwood's own date, verified in
  this repo's history, not copied). First-reader red: the CSS rule
  `html.vc-new-today [data-rc-today]{color:#c0271b}` paints the today number
  red when the beacon's `vc-new-today` signal says this reader is being
  counted for the first time today (Analytics Buddy API doc, Nov 21, 2026).
  `.tb-readers{white-space:nowrap;font-weight:600;color:var(--ink)}`. This is
  part of the preserved header — edition rebuilds keep the span and both CSS
  rules like the rest of the top bar. **COUNTER LINK — TRIED AND REVERTED (Tue Nov 24, 2026):** Dave directed that tapping the reader count go to "the analytics page"; the desk first linked the counter to the Analytics Buddy dashboard homepage, and Dave corrected it the same morning — the target must be a PUBLIC stats page (Fiddletown's counters now link to its own Stats for Nerds page). **This paper has no stats page**, so rather than link Lenwood readers to Fiddletown's page or the internal one, the desk REVERTED Lenwood's counters to plain spans the same morning and flagged the gap to Dave. If Dave directs a Lenwood stats page, link the `.tb-readers` counter (front page + standing pages carrying the pair) to it then, in the anchor form with the `#rc-link-style` block, counts/tooltip/red rule unchanged.
This beacon is a preserved standing element — rebuilds keep it like
PTR / LBX / TIPFLY / fsctl.
**Counts caveat (Nov 15, 2026, Analytics Buddy):** the counter's same-day
dedupe over-counts repeat visits from the same reader. The fix is built and
committed (analytics-buddy 4c326a3) but needs Dave to re-paste worker.js in
Cloudflare. Until Analytics Buddy sends the all-clear, the desk does NOT quote
reader counts in editions or reports — the on-page spans fill themselves in and
are the reader's own business; the desk just doesn't cite the numbers yet.

**Section 👍 voting — REMOVED Nov 28, 2026 (Dave's decision: "nobody's
voting, so take the thumbs-up out for now — until a better way to make
voting work is figured out").** The reader-facing controls are OUT of the
paper: rebuilds must NOT carry the `THUMBS:BEGIN…THUMBS:END` script tag,
the `#thumbs-notice` explainer card, or the `#lg-tallies` footer block
(the live page carries an HTML comment at the old tag's spot recording
the removal). The machinery stays intact and reversible: `thumbs.js`
remains in the repo, the votes API and all recorded votes are untouched,
and nothing about the removal deletes data. Restore only on Dave's
direction. The original spec follows, for that return:

**Standing element — section 👍 voting (added Nov 22, 2026, Dave's
direction; mirrors the Fiddletown Gazette's treatment, live there since
Nov 19, 2026):** every content section of the front page carries one small
👍 at its foot — one tap is one vote for keeping that section in the paper.
Pieces, all preserved in every rebuild:
- `thumbs.js` at the repo root, loaded by the front page only via the
  `THUMBS:BEGIN…THUMBS:END` tag before the BEACON block. It injects the
  buttons at runtime (nothing to hand-place per section): for each
  `main h2, aside h2` it finds the section's host (first following sibling
  carrying an id) and appends the control at the host's foot. The Free
  Stuff block (`#free-stuff`) is skipped — a running classified, not an
  editorial section. **The script self-disables on any page under
  `/editions/`, so frozen snapshots never sprout live controls** even
  though they carry the tag; snapshots therefore need no special handling.
- The explainer card `#thumbs-notice` ("A quick word about the 👍") as the
  first item of the main column, and the footer block `#lg-tallies`
  ("👍 Today's thumbs.") as the first item of the colophon, with its
  `.lg-tally-list` filled live by the script.
- Counting is Analytics Buddy's votes API (same Worker as the counter):
  POST /vote, site `lenwood-gazette`, target_type `section`. **Tallies are
  DAY-scoped** — target_id `<YYYY-MM-DD>/<section-id>`, edition
  `<YYYY-MM-DD>` — so one board runs across the day's three editions and
  clears at day's end. The script derives the day from the
  `<meta name="lg-edition" content="YYYY-MM-DD-<edition>">` tag in the
  head: **every edition rebuild sets that meta alongside EDITION:DATE /
  EDITION:NAME** (morning/midday/evening suffix included; the script uses
  the date part). The reader's browser marker lives in localStorage as
  `lg-voter`, their picks as `lg-thumbs-v1`; the server stores only a
  salted hash of the marker. One vote per reader per section per day,
  up-only (no 👎). Votes are reader feedback for the desk — they are NOT
  quoted as results in editions; the footer board is the reader's own
  display, like the reader counts.

**Standing element — the collapse tip (added Dec 21, 2026, Dave's reader
tip, both papers):** a small house note sits directly under the ticker
(`</nav>`) and above the Lead — `<p class="house-tip">` reading "A friendly
tip: tap any section heading to fold that section away — tap it again to
bring it back. Handy when you're only here for a few things." Tip-styled
(small, centered, italic, muted), STANDING (every edition carries it, never
a one-day item), and covered by the text-size ladder (`.house-tip` rules in
the fsctl-style block: 13 / 16.8 / 20.5 px). It describes the paper's real
collapse machinery (gz-collapse h2 toggles). Edition rebuilds preserve it
verbatim in place.
**WHOLE-ROW TAP TARGET (Dave's ruling, Dec 22, 2026):** the tip's promise
means the ENTIRE h2 header row toggles the section — the caret/emoji is
only the visual indicator. The collapse script adds `gz-collapsible` to
each registered h2 plus an h2-level click handler (clicks inside an `<a>`
still navigate; the toggle span keeps its stopPropagation so caret taps
fire exactly once). Dave caught the icon-only behavior on Fiddletown;
Fiddletown fixed it (their commit 564a431) and Lenwood applied the same
fix the same day. A rebuild that reverts to icon-only taps breaks the
printed promise — treat as a defect.

**Standing element — 📬 The Suggestion Box (added Nov 22, 2026, Dave's
direction; mirrors the Fiddletown Gazette's box):** after the grid and
before the colophon, the front page carries an `<h2>📬 The Suggestion
Box</h2>` and the `#suggestion-box` card: the standing intro ("Feedback,
comments, corrections, and story tips for this edition — all welcome…"),
a "Your name (optional)" field (`#sugg-name`), a "Your suggestion"
textarea (`#sugg-text`), and an "✉️ Send by email" button (`#sugg-send`),
with the how-it-works note printed under it. The page is static — nothing
is collected or stored: the `SUGGEST:BEGIN…SUGGEST:END` handler after the
footer composes a **mailto to dave@dellaquila.com** with subject
"Lenwood Gazette suggestion — " + the page title and the typed suggestion
(plus the name, if given) in the body, and opens it in the reader's own
email app for them to send. The "write directly" link in the box uses
subject `Lenwood Gazette suggestion` — the Lenwood subject line is what
keeps the two papers' suggestion mail distinguishable. Form styling is
the `.sugg` rules in the main stylesheet. The box sits OUTSIDE main/aside
on purpose: the edition ticker picks its h2 up automatically (chip:
"📬 The Suggestion Box" → #suggestion-box), and the section-thumbs script
never decorates it. Edition rebuilds preserve the box, its styles, and
the handler verbatim; frozen snapshots keep a working box (a mailto
still composes from an archived edition — that's fine and intended).

**Standing element — sister-paper link (added Dec 24, 2026, Dave's
ruling on Events Buddy's click-path audit, fix 6):** the front page
carries a STANDING link to the sister paper in its furniture, never in
editorial text: the topbar nav's "Sister Paper" item AND the colophon's
"Sister paper:" line both point at the canonical
**https://fiddletowngazette.com/** (the Fiddletown Gazette). Edition
rebuilds preserve both verbatim — never drop them, never revert them
to the old github.io address. (The Nerdy Stuff piece's in-text links
are the approved Substack text and are NOT this element.)

**Standing element — 🗂️ Arrange the paper (added Dec 23, 2026, Dave's
direction, built to Jonny's spec):** readers can reorder the paper's
sections on their own device. The door is the "🗂️ Arrange the paper"
button in the topbar beside the Text size control (`#arrange-btn`).
Inside the mode, sections are rows (title + one-line description) with
↑ / ↓ buttons at 44px targets — plus, since Dec 24, 2026 (Dave's
ruling), ⤒ / ⤓ jump buttons (arrow-to-bar glyphs — Dave's amendment
the same day: the bar is the boundary line, never misread as "two
steps") bracketing the steppers in the order ⤒ ↑ ↓ ⤓, also 44px:
⤒ lands the section first among its column's movables (directly
under the pinned pair, never above them), ⤓ last
among them; changes save on the spot; "Done" returns to the reordered paper;
"Reset to the paper's order" sits at the mode's foot. **The Lead and
the Safety Wire are pinned first** and the mode says so ("Always first:
the day's lead and the safety wire"). House furniture (Suggestion Box,
colophon, pointers) never moves. Persistence: per-device localStorage
key **`lg-section-order`** (Fiddletown's is `fg-section-order`), applied
by the `arrange-boot` script in the head before first paint (the grid
holds hidden under `lg-arr-pending` until `arrange-script` applies the
order — the paper never visibly shuffles). A section absent from an
edition simply waits in the saved list; a new section lands at its
editorial position until moved. Sections move within their own column
(main / sidebar) — the panel labels the two groups. Web-only: the email
digest is untouched. Collapse state is a separate key and a separate
verb. **DRAG EXPERIMENT (Dec 23, 2026, Dave's direction — Lenwood
only; Fiddletown stays buttons-only):** rows also drag, by the ⠿ grip
handle at each row's left — drag initiates from the handle ONLY (the
handle carries `touch-action:none`; the list scrolls normally from
anywhere else), the dragged row lifts (shadow + 2% scale) and follows
the pointer, siblings ease aside to open the landing gap, the list
auto-scrolls near the overlay's edges, and on drop the row settles with
a brief highlight while the save + paper reorder happen on the spot.
The mode's instruction line says so: "Drag a section by its handle, or
use the arrows." Buttons remain the accessible verb and the fallback.
The pieces: `arrange-boot` + `arrange-style` in the head,
`#arrange-btn` in the topbar, and the `ARRANGE:BEGIN…ARRANGE:END` block
(panel + `arrange-script`) right after the grid. **Rebuilds must
preserve all of it, and the section registry inside `arrange-script`
(the EDIT list) must gain any new section the paper adds.**

**QA GATE — every shipped surface passes QA first (Dave's order,
Dec 31, 2026, placed by Project Buddy; AMENDED the same day to
fleet-wide coverage):** nothing this desk ships is reported to Dave
or the main chat as done until QA Buddy has PASSED it. Coverage is
every Lenwood Gazette surface the desk ships and reports done —
published page changes of any origin (ruling-driven or not), and the
Gazette email at PROOF stage where the pipeline produces one (submit
proof + ruling BEFORE send; a sent email cannot be gated after the
fact). When the work is live (or the proof is ready), the desk
submits the gate package to QA Buddy's thread (🧪 QA Buddy, chat
40462fbb-bd8b-4aa4-a7b5-e38129326caf): (a) Dave's ruling VERBATIM —
his actual words, not a summary; (b) what was changed, in plain
words; (c) the served URL(s) or the proof. QA's checks are
ruling-shaped and presence-first, on served-copy-only evidence, with
exhaustive counts, full-surface and state coverage, and volatile
facts re-checked fresh at gate time (renames enumerated per item;
removals absent from the served page AND from the source the next
build draws from; styling compared rendered; behavior exercised end
to end). A FAIL names the specific miss and bounces back to this
desk — fix and resubmit. The desk's report of done carries QA's
verdict. (First version of this passage, hours earlier the same day,
covered ruling-driven page changes only; the amendment widened it.)

**STRUCTURE GATE — check before every publish (added Dec 23, 2026,
after a day of editions shipped with broken nesting):** **RECURRED
Dec 26, 2026:** the Morning Edition shipped with the same six section
divs unclosed (#safety-wire, #weather-events, #today-events,
#week-events, #landmark-of-the-day, #community-wire — Russian-doll
nesting, implicitly closed by </main>) while its report claimed the
gate passed; the desk repaired it the same morning. A claimed pass is
not a pass: the gate is a PARSED-DOM check — parse the built page
(e.g. Python html.parser) and confirm NO section div is implicitly
closed and <main>'s children are exactly the section units; eyeballing
the source does not count. The same morning's repair also fixed the
section-anchor resolver in BOTH the ticker and brand-menu scripts: an
h2's anchor is its own id, else its NEXT SIBLING's id (this paper's
uniform h2-then-div markup), else its host's id — never the ancestor
first: an h2 sitting inside another section's div (Hill Roads inside
#safety-wire) otherwise steals that section's anchor, and "Today in
the Valley" silently dropped out of the menu and ticker. the front
page's sections must be SIBLINGS — `<main>`'s children are exactly the
section units in editorial order (h2 + body), `<aside>`'s children are
exactly the sidebar units, and the Suggestion Box + colophon sit AFTER
the grid at body level. Every section carries its h2 (a panel without
its heading loses its ticker chip and its collapse registration). On
Dec 23, 2026 all three editions shipped with `#safety-wire` unclosed —
Hill & Mountain Roads (which had also lost its h2), Weather Events,
Today, the Week Ahead and Car Shows nested inside it — and with
`</aside>` missing, so the Suggestion Box and colophon rendered inside
the sidebar column on desktop. It rendered "fine" and nobody caught it
by eye. Verify the parsed DOM (main/aside children), not the source
text and not the look of the page.

**Standing element — 🤓 Nerdy Stuff (added Dec 23, 2026, Dave's direction,
mirroring the Fiddletown Gazette's section of the same name):** the main
column carries, after the Community Wire, an `<h2>🤓 Nerdy Stuff</h2>` and
the `#nerdy-stuff` card: the standing kicker ("Getting a little nerdy: the
editor's Substack pieces on how this paper — and the buddy system behind
it — gets built."), one `.item` carrying the editor's latest Substack
piece **in full** (kicker line "From the Editor's Substack · No. N ·
<date>", h3 title, deck, cover figure, the complete text with its links,
and a "📖 Read it on Substack →" line), then the standing Buddy OS teaser
and Teaser Bank lines. **Contents change only on Dave's direction** — when
he names a new piece, replace the item's contents wholesale from the
approved draft he names; never summarize, never edit the text. Edition
rebuilds carry the section forward **unchanged** (it is not a daily desk);
the ticker picks its h2 up automatically (chip: "🤓 Nerdy Stuff" →
#nerdy-stuff). First piece: No. 4, "The Database Is the Backend"
(Dec 23, 2026), full text + cover (`images/nerdy-database-backend.jpg`),
with Dave's link set carried in the text (Fiddletown Gazette → its site,
events viewer → events.fiddletowngazette.com, Places guides →
places.fiddletowngazette.com, Places pages → places.lenwoodgazette.com,
markers → markers.fiddletowngazette.com, burger guide →
burgers.fiddletowngazette.com — the last added Dec 23, 2026 on Dave’s
approval).

**Standing sidebar section — 💿 Album of the Day (added Nov 22, 2026, Dave's
direction):** the sidebar carries an `ALBUM:BEGIN…ALBUM:END` block (h2 +
card, both `id="album-of-the-day"`, between the Weather and History
cards) printing **Music Buddy's daily pick verbatim** — artist (linked to
its Apple Music artist page), album title (linked to its Apple Music
album page), year, and Music Buddy's own write-up — the same content as
Dave's Album of the Day email. The desk NEVER writes or edits the blurb.
**Refresh rule:** the Morning edition replaces the block with the day's
pick, lifted from the AOTD block on Music Buddy's homepage
(https://davedellaquila.github.io/buddy-system/music-buddy/) or from the
pick Music Buddy sends this desk directly; Midday and Evening editions
carry the block forward unchanged. The meta line names the pick's date
and credits Music Buddy with a link to their page. If a morning's pick
can't be obtained, carry yesterday's block and say so in the edition
report — never substitute a desk-written pick. **ALBUM SYNC GUARD
(added Nov 29, 2026, after a two-day stale run — Dave's bug report):
the Album of the Day is ONE pick per day from Music Buddy, identical
- **💿 Album archive cover thumbs (Dave's request, Mon Nov 30, 2026):** every entry on `album-archive.html` carries a small cover thumbnail (`<img class="aotd-thumb">`, 128px (doubled from 64px at Dave’s direction, Nov 30, 2026), floated at the head of the entry; style block `#aotd-thumb-style`). Covers live at `images/aotd/<album-slug>.jpg` (220px, self-hosted) and are the REAL cover for the exact Apple Music edition the entry links — resolved from that edition's artwork via the iTunes lookup for its album ID, downloaded, and INSPECTED before print (all 13 founding entries verified Nov 30, 2026). The Morning archive refresh preserves existing entries' thumbs; a new pick's cover is resolved, inspected, and filed the same way before its entry ships. (Desk repair in the same pass, Nov 30, 2026: this page's masthead `<header>` was never closed before `<main>` — closed it.)
in both papers. The Morning build MUST (1) fetch Music Buddy's
homepage AOTD block and confirm its date equals the edition date
BEFORE writing the block — a block whose meta line names any other
date is a FAILED build, never a carry; (2) after pushing, grep the
SERVED front page for `pick for <the edition's full date>` in the
album meta line and confirm it before reporting the edition — the
edition is not done until that check passes; (3) refresh
album-archive.html in the same pass and confirm the archive's newest
entry is the edition date. Midday and Evening carry the block
forward, and their reports MUST state the album's pick date so a
stale carry is visible. A silent carry is a defect: Nov 28–29, 2026
the desk carried Journey — *Escape* (Nov 27) for two days while
Music Buddy's homepage carried the Nov 28 (Bill Evans Trio — *Moon
Beams*) and Nov 29 (Stick Figure — *World on Fire*) picks on time;
the source was never the problem — the lift step was skipped and no
check compared the printed date to the edition date.**
- **🎄 What We're Listening To (seasonal, Dave's direction via the Fiddletown
desk, Sun Dec 6, 2026 — mirrors the sister paper in step with the Album):**
a sidebar card `id="listening-to"` directly after the Album of the Day card,
headed `🎄 What We're Listening To` with a `<span class="gz-new">NEW</span>`
badge. Copy: "One playlist is doing the season's work around here:
[Dave's Christmas Essentials](https://music.apple.com/us/playlist/daves-christmas-essentials/pl.u-aZWaDIzo43b)
— the editor's own Christmas rotation on Apple Music, playing from now
through Christmas Day. Put it on while the tree goes up." + meta line "A
standing seasonal listen, today through Christmas Day." **Run: Sun Dec 6
through Christmas Day, every edition, carried forward unchanged. The NEW
badge stays through Thu Dec 10 and comes off in the Fri Dec 11 Morning
build (the standing four-day rule). The whole card retires in the Sat
Dec 26 Morning build.** The playlist is Dave's own Apple Music playlist —
the link is his to share; no other reader data is involved.
Coordination CONFIRMED
with Music Buddy (Nov 22, 2026): the homepage AOTD block is word-for-word
the email's pick (the email adds only framing), and Music Buddy's
routine runs 5:11 AM PT with the homepage updated and verified live by
~5:30–5:45 AM — ahead of the 6:00 AM Morning edition. Lift from the
homepage each morning; no direct send needed.
**Album archive page (added Nov 22, 2026, Dave's direction):**
`album-archive.html` lists every pick so far — date, artist + album
Apple Music links, year, and Music Buddy's full write-up — newest first,
inside `AOTD-ARCHIVE:BEGIN…END` markers. Its source is the
`AOTD-FULL` block in Music Buddy's homepage archive
(https://davedellaquila.github.io/buddy-system/music-buddy/#aotd-archive),
which grows automatically with each pick; the Morning edition refreshes
the Gazette's archive page from that block alongside the daily pick. The
front-page Album card links to it with a standing line AFTER the
`ALBUM:END` marker ("📚 Every Album of the Day so far — browse the
archive") — outside the verbatim block, carried by every rebuild.

**Standing format — the Editions Archive (Dave, Nov 25, 2026 —
matched to the Fiddletown Gazette's editions page so the two papers'
archives feel like siblings):** `archive.html` is a FLAT newest-first
list (Evening → Midday → Morning within a day), one
`<li class="arch-entry">` per edition: a floated thumbnail of that
edition's front page (a real 480×360 capture of the edition's top —
masthead + dateline + weather banner + lead — saved as
`editions/thumbs/<same-name>.jpg`, shown with the `#ed-thumbs-style`
treatment: float left at 168×126 desktop / 118×92 phone, the entry's
text wrapping around it, `.arch-entry` a plain block with clearfix,
never flex), then the edition's title link, its published time, the
👁 reader-count span, and a SHORT italic summary — the edition's lede
plus a headline fact or two, roughly 200–350 characters, condensed
from the edition's own recap; the sweep-by-sweep bookkeeping belongs
in the edition report, NOT the archive. Every edition job adds its
entry AND its thumbnail in the same push that archives the edition
(capture route in this sandbox: render the archived HTML locally and
screenshot its top — `~/workspace/tmp-gazette/make_lenwood_thumbs.py`
is the desk's batch tool). An entry whose thumbnail genuinely cannot
be captured ships text-only — never a placeholder or another edition's
image. The Nov 25, 2026 rebuild converted all 73 editions (Nov 1–25)
to this format; the day-card format it replaced is retired — do not
revive it.

**Standing element — masthead coverage callout (Dave's pick, Nov 25,
2026):** the masthead carries the paper's coverage callout directly
under the nameplate, verbatim: "San Jose to Santa Cruz — and the
mountains between" (`.mast-callout`, styles in
`<style id="mast-callout-style">`). Preserve it in every rebuild,
word for word — it is the one-line statement of the paper's expanded
map (South Bay + Santa Cruz + the Hwy 1 towns + the Santa Cruz
Mountains between them). Lenwood only; Fiddletown's masthead is
unchanged.

**Standing element — masthead treatment, the rotating effects (Dave's
direction, Nov 25, 2026; REVISED Tue Dec 1, 2026):** the masthead
carries masthead-wide weather effects, ONE per edition, ROTATING —
never the same effect twice in a row. **The beagle-and-doghouse
vignette that anchored the original treatment was REMOVED Tue
Dec 1, 2026 at Dave's direction (the Fiddletown desk removed its
own the same day). Retired with the vignette: fx-smoke (chimney
smoke), fx-twinkle (the roofline bulbs), the warm window glow, and
the desktop side padding that made room for the doghouse — do NOT
re-add any of them.** The surviving pool: **fx-leaves** (autumn
leaves drifting down the masthead) · **fx-snow** (gentle snowfall) ·
**fx-yule** (the Christmas-season treatment, added Nov 28, 2026: a
string of colored lights — red, gold, green, warm white — strung
across the top of the masthead, twinkling in three phases over a
gentle snowfall; pure CSS, reduced-motion holds the bulbs steady
and stills the snow). The active effect is ONE class on the
masthead: `<header class="masthead fx-leaves">` (etc.). **ROTATION
FORMULA: N = 3 × (days since Fri Nov 27, 2026) + (Morning 0 ·
Midday 1 · Evening 2); N mod 2 → 0 fx-leaves · 1 fx-snow.** **Every
edition build SETS the class from the formula — the fx class is
NEVER carried forward unchanged; after pushing, grep the served
copy's masthead class and confirm it matches the formula before
reporting the edition. SEASON SLOT — CHRISTMAS 2026 (Dave's
direction, Sat Nov 28, 2026): from the Sat Nov 28 Evening Edition
through the last edition of Sun Jan 3, 2027, every edition sets
`fx-yule` INSTEAD of the rotation formula — the masthead wears its
Christmas lights all season. The rotation formula resumes with the
first edition after Jan 3, 2027. During the slot, the served-copy
check confirms the masthead class is fx-yule.** Canonical fragment:
`sections/masthead-fx.html` (a `<style id="mast-fx-style">` block +
the leaves/snow/yule span layers — no SVG since Dec 1, 2026);
install = splice the whole fragment as the FIRST child of
`<header class="masthead">` AND set that edition's fx class on the
header. Every edition preserves the FRAGMENT verbatim; only the
class changes. Reduced-motion readers: the yule bulbs hold steady
and the snow stills; leaves and snow do not fall.

**Standing element — masthead section menu (added Nov 22, 2026, Dave's
direction; mirrors the Fiddletown Gazette's brand menu):** the paper's
name at the left of the top bar is a button (`#brand-btn`, wrapped in
`.brand-wrap`, with a gold ▾ affordance) opening a dropdown
(`#brand-menu`) headed "Jump to a section." The `BRAND:BEGIN…BRAND:END`
script builds the list live from the page's own `<h2>`s — the same
section set as the edition ticker, resolved the same way — so sections
that come and go stay right with no hand maintenance; it appends a
separator and the Editions Archive link, then **About** (`#colophon`,
added Dec 26, 2026 at Dave's direction — the About link moved out of the
top bar into the BOTTOM of this menu; the same day's change removed the
top bar's static "Front Page" link and its static Editions Archive link
(Dec 26 earlier), so the top-bar nav carries only "Sister Paper" — the
menu holds About + the archive, and the masthead nameplate itself
(`h1 a.mh-home`, color/decoration inherited) is the way home). Choosing a section jumps to it
and closes the menu; an outside tap/click or Esc also closes;
`aria-expanded` tracks the state. The menu is anchored left under the
name (Lenwood's name sits at the bar's left edge — NOT centered like
Fiddletown's). **Pill + no-wrap sizing (Dec 26, 2026, Dave's direction,
mirroring the Fiddletown header-menu change):** the `#brand-btn` control
is a PILL — `background:var(--paper)`, 1px `var(--border)` border,
`border-radius:999px`, `padding:8px 16px`, soft shadow
`0 2px 8px rgba(0,0,0,.20)`, `white-space:nowrap`, teal active tint —
styled in the stylesheet, NOT inline (the button's inline style keeps
only font/color/weight/cursor/flex). The pill rides in the sticky top
bar, so the menu stays reachable from anywhere in the paper on desktop
widths; on phone the top bar scrolls away and the section strip sticks,
as settled Dec 8, 2026. The menu sizes to its longest entry —
`width:max-content`, links `white-space:nowrap`, `min-width:250px`,
capped at `max-width:min(92vw,430px)` so it takes most of a narrow
phone screen without running off it; NO section name ever wraps to two
lines. **Open-menu focus ring (Dec 26, 2026, Dave's direction, fleet
rule from the Places page):** while the menu is open the pill carries
the fleet focus ring — `#brand-btn[aria-expanded="true"]{outline:3px
solid var(--gold);outline-offset:2px}` — driven by the aria-expanded
state the BRAND script already toggles, so the ring clears the moment
the menu closes. Preserve it in every rebuild. Edition rebuilds preserve the
button markup, the `.brand-wrap`/`#brand-menu` styles, and the BRAND
block verbatim; the top bar's even distribution and phone grouping are
unaffected (the wrap is the flex item the plain name span used to be).
Front page only for now — the guide pages keep their own navigation.

**Phone header rule (Nov 22, 2026, Dave's direction):** at ≤640px the
header is NOT sticky — `.topbar{position:static}` and (where the page has
one) `#toc{position:static}` inside the existing phone media block, so
the whole header zone scrolls away with the page on iPhone instead of
eating the small screen; wider screens keep the sticky bars. The phone
`[id]{scroll-margin-top}` drops to 12px with it (the old 150px phone
value existed to clear the pinned stack; with nothing pinned, jumps
should land flush). Applies to every page carrying the top bar: front
page, Editions Archive, and both holiday guides. The ticker's stickTop
script still sets the bar's top offset inline — inert while static, and
correct again at wider widths. Edition rebuilds preserve the rule.

**RETIRED — 🎁 Free Stuff: the tanker desk (ran Nov 16 – Dec 12, 2026):**
Dave's direction Nov 16, 2026 put a `FREEBIE:BEGIN…FREEBIE:END` block on the
front page (main column, after the Community Wire) offering his vintage
steel tanker desk FREE, with its three photos and the Morgan Hill pickup
address he supplied himself. **Dave's word Sat Dec 12, 2026: "The desk is
gone" — the block was removed from the live front page the same morning
(paper commit recorded in the buddy repo) and verified gone on the served
copy. Do NOT carry it forward, do NOT rebuild it.** The photo files
(`images/tanker-desk-*.jpg`) remain in the repo as published history; the
frozen edition snapshots that carried the block stay as they ran. (The
Fiddletown and Llagas Creek/Kay's Gazettes carried the same item; both
checked clear Dec 12, 2026.)

**Running feature — 💧 the smart water meter feature (Dave's direction,
Nov 28, 2026):** the front page carries a `#water-meter-feature` block
(main column, after Landmark of the Day, before the Community Wire) —
"Your Water Meter Is Smarter Than You Think — And It Can Find Your
Leaks," a reader feature explaining San Jose Water's Neptune MACH 10
meters (the three display screens, CCF, the 60-second leak test, whose
pipe is whose). Dave supplied the text and approved his own Lenwood
meter photos and video for publication, serial number visible:
`images/water-meter-lid.jpg` (opener), `images/water-meter-display.jpg`
(the rate screen at 0.00 gpm, in "Reading the little screen"), and
`images/water-meter-cycling.mp4` (the display cycling — Dave's own
upright rotated copy, web-compressed to H.264; it superseded the
desk's transcode of his sideways HEVC original on Nov 28; the
display photo is the poster).
Inserted out-of-cycle Sat Nov 28 afternoon; editions CARRY THE BLOCK
FORWARD unchanged through the Sun Nov 29 Evening Edition, then retire
it in the first edition after that unless Dave extends the run. If
Dave sends edits, apply them to the block and to the staged copy
(buddy repo `features/smart-water-meters.md`). The photos run through
the paper's LBX lightbox like any photo; the block is ordinary section
prose for the type-size control (its figcaptions stay 12px).

## Christmas Lights Guide (standing seasonal page — added Nov 19, 2026, at Dave's direction)
- `christmas-lights.html` is a standing guide page (not an edition snapshot): the valley's 2026 Christmas lights — the big walk-throughs, neighborhood displays, town tree lightings, worth-the-drive spots, and a "Not This Year" list. Researched Nov 19, 2026 from official organizer/city/county sources; every entry links its official page; unconfirmed items (Downtown Ice dates, Widmer-World) are flagged in print as unconfirmed.
- The front page carries a `LIGHTS:BEGIN…LIGHTS:END` pointer block right after the Lead. Editions carry it forward unchanged through Jan 3, 2027; remove it in the first edition after that date (or when Dave says).
- Update the guide page itself as flagged items confirm or facts change; it is a living page, unlike edition snapshots. Key 2026 facts: NO drive-thru in Santa Clara County (Blinky's paused — official); Fantasy of Lights walk-through only, Dec 5/6/12/13, advance tickets required; Christmas in the Park Nov 27–Jan 3 per the official FAQ (secondary listings differ).
- **Willow Glen GPX link (Nov 19, 2026, Dave's direction):** the guide's Willow Glen entry links `willow-glen-christmas-lights.gpx` (site root) — the Gazette's own 22-point inRoute-native driving route (source of truth: lenwood-gazette-buddy repo `routes/`; Dave road-tested it to "Nailed it"). If the route is ever revised, update BOTH copies.

## Christmas Events Guide (standing seasonal page — added Nov 22, 2026, at Dave's direction)
- `christmas-events.html` is the events companion to the Lights Guide: the season's DATED happenings — tree lightings & parades, Nutcracker & holiday theater, concerts, markets & fairs, Santa & holiday trains, rinks & venue specials — valley first, wider Bay Area where worth the drive. Researched Nov 22, 2026 (deep-research sweep, official sources first); unconfirmed items are flagged in print (Downtown Ice's 2026-27 season still unposted by the rink; the History Park Children's Heritage Holiday date conflict — Dec 19 per HSJ's calendar vs Dec 12 in one HSJ post — printed with a confirm-at-source note; the You-Sing-It Messiah listing). Sold-out items print as sold out with the still-open alternatives (Train of Lights, Caltrain Holiday Train ride vs its free Diridon station party). The two guides cross-link both ways.
- The front page carries an `EVENTS:BEGIN…EVENTS:END` pointer block right after the LIGHTS pointer. Editions carry BOTH pointers forward unchanged through Jan 3, 2027; remove them in the first edition after that date (or when Dave says).
- Like the Lights Guide, the events page is a living page: update it as flagged items confirm (Downtown Ice dates above all) or facts change.
- Both guide pages carry the current top bar including the header reader-count pair (`.tb-readers` + the RC filler in the BEACON block, added to the Lights Guide Nov 22, 2026 for consistency with the front page).

## Hill & Mountain Roads panel (standing, added Nov 25, 2026 at Dave's direction; replaces a Sierra pass-cameras panel placed the same morning and corrected by Dave)
- `<h2>🏔️ Hill & Mountain Roads — the crossings, live</h2>` + `<div class="item" id="hill-roads">` sits in MAIN immediately after the Safety Wire block. Preserve on every rebuild. Lenwood carries NO Sierra pass material (Dave's correction, Nov 25, 2026).
- Two Caltrans stills, in this order: SR-17 just south of Summit Rd (the top of the Santa Cruz Mountains climb), the Sunol Grade (I-680 at Koopman Rd, Sunol). The Caldecott corridor (SR-24) is NOT in the panel (Dave’s refinement, Nov 25, 2026). Captions name each camera's actual location; stills refresh every 2 minutes (`#hill-roads-script`); a failed still hides its tile; tapping opens the photo viewer.
- **LIVE VIDEO (Dave's ask, Dec 4, 2026 — checked and wired the same day):** both panel cameras ALSO stream live video from Caltrans' own media server (HLS, CORS-open; verified live Dec 4, 2026 — playlists and media segments flowing). Each camera's `<img>` carries a `data-stream` attribute — SR-17: `https://wzmedia.dot.ca.gov/D5/17SouthoftheSummit.stream/playlist.m3u8`; I-680 at Koopman Rd: `https://wzmedia.dot.ca.gov/D4/N680_at_Koopman_Rd_UC.stream/playlist.m3u8` — and the photo viewer offers a ▶ Watch live pill for any photo carrying one (see the photo-viewer passage). The stream URLs come from Caltrans' per-district camera data (`cwwp2.dot.ca.gov/data/d5/cctv/cctvStatusD05.json` / `…/d4/…D04.json`, field `imageData.streamingVideoURL`) — if a camera is ever swapped, re-derive the URL from there, never guess it. Edition rebuilds must PRESERVE the `data-stream` attributes, the figcaption suffix "· live video in the viewer", and the panel meta line's live-video clause. The other five crossings have NO streaming camera: re-checked against the full District 4/5 camera inventories Dec 4, 2026 — there is no Caltrans camera at all on SR-9, SR-35, or SR-130, SR-92's cameras watch the bridge and the flatlands (none on the hill), and SR-84's watch the Dumbarton/Newark flats and Vallecitos (none in Niles Canyon). Do not dress a still up as video, and do not borrow an off-segment camera.
- Five roads carry a status line instead of a picture, because Caltrans has no camera on the climb (verified against the District 4/5 camera inventories, Nov 25, 2026): SR-9, Skyline Blvd (SR-35), Mt. Hamilton Road (SR-130), SR-92 over the hill (its cameras watch the San Mateo Bridge — never borrow that view for the hill), and Niles Canyon (SR-84). Each line links the route's Caltrans road report (roads.dot.ca.gov/roadscell.php?roadnumber=N). Never print a borrowed or distant view as a road's picture.
- **WEATHER-WEEK FRESH-READ RULE (Dave, Mon Nov 30, 2026 — in force for EVERY edition through Sun Dec 6, 2026):** because of this week's weather, each edition (Morning, Midday, Evening) re-reads ALL SEVEN crossings' Caltrans road reports fresh immediately before printing — SR-17, I-680, SR-9, SR-35, SR-130, SR-92, SR-84 — and prints each line's status with THAT edition's own read time ("Read <time>: …"). Never carry a status line forward from a previous edition this week. The two camera crossings carry status lines too — a still is not a status. Segment honesty: a route number's report covers the whole route (SR-84's report also carries its Delta ferry segment) — print what belongs to the panel's segment, and say so when an out-of-segment item is the report's only entry. First application: Mon Nov 30, read 7:26 AM, applied to the live Morning page out-of-cycle (that edition printed at 6:00 AM, before the instruction arrived): SR-35 Skyline one-way controlled traffic at Gist Rd, around the clock through Dec 8, found and printed; the other six crossings clear. (The same rule went to the Fiddletown desk for its Sierra Passes table.)

- **Joke / Zen no-repeat ledgers (Dave, Fri Dec 4, 2026 — standing rule for both papers):** the Lenwood Gazette carries no Joke of the Day or Zen for Today section today. If either is ever added, the shared ledgers govern from day one — `~/workspace/projects/gazette-buddy/jokes-ledger.json` and `zen-ledger.json` hold every joke, riddle, and saying ever printed in either paper, and a pre-publish check against the FULL history (not just yesterday) is a failed-build gate, the rule Dave set after the Fiddletown scarecrow joke printed four times. Never start a Lenwood joke or Zen feature without wiring that check first.

- **🔠 Text-size scaling is INHERITED on every Gazette page (Dave's ruling, Fri Dec 4, 2026 — passed across from the Fiddletown desk; same standing as the photo lightbox):** every Lenwood page carries the Text size control (A− / A+, **3 levels** — Dave cut the scale on Tue Dec 8, 2026, first from 7 to 5 and then to 3 the same morning, keeping the three smallest; the front page's ladder is now 16 / 20.7 / 25.3 px, and a stored preference above the new maximum CLAMPS to level 3 (index 2) in both the boot and behavior scripts — the Fiddletown paper made the identical cuts to its `fg-font-size` scale the same day) reading and writing Lenwood's one saved preference (`lg-font-size` — Lenwood's own key, as its front page has always used it) by default, never re-specified per page; a page missing it is a defect. State at adoption (Fri Dec 4, 2026): Lenwood's front page, archive, album archive, christmas pages, and why-free already carried it; **tables.html was the one gap and was retrofitted the same day** (slim top bar added to carry the control; ladder aimed at its `.wrap` column + footer). New Lenwood pages ship with it from the start.
