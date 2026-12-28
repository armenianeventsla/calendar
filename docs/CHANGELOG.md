# Armenian Events of LA — Changelog & Work Log

A running record of changes made to the website (`index.html`) and the event calendar.
Newest entries first. Each dated entry corresponds to a snapshot saved in
`/deploy-previews/<date>/` so we can always see what the site looked like at that point.

---

## How this project works

- **Live site:** https://armenianeventsla.com (hosted on Netlify, project `amazing-cranachan-4cc940`).
- **Source of truth:** `index.html` — a single self-contained page. All events live in a
  JavaScript array named `EVENTS` near the bottom of the file. Posters live in `/images`.
- **Google Calendar:** events are also added to the public Google Calendar
  (`...@group.calendar.google.com`, timezone America/Los_Angeles) so the "Subscribe" button stays in sync.
- **Deploys:** done manually (to conserve deploy credits). Each working version is snapshotted
  into `/deploy-previews/<date>/` before/when we deploy, so there is a dated paper trail.
- **Event sourcing:** new events are found from the Instagram account's **likes** activity, filtered
  to upcoming Armenian community events in greater LA.

---

## 2026-12-28 — 30 new events + posters (13 → 33)

> Production was unchanged since the 2026-12-11 deploy (13 events); this branch built directly
> on that state. Gohar uploaded a large batch of flyers to branch
> `claude/cowork-session-context-t7bjj1`. All 30 were already on the Google Calendar (created
> 2026-12-28), so no calendar changes were needed this round.

- **Removed 10 past events** (all ended before Dec 28): Surj & Cookie, Armenian Frame Drum
  Workshop, ArevaHike Placerita, Christmas Cupcake Workshop, Flavors of Armenia, Speed Dating
  (Christmas), AESA Christmas Party, AGBU LA Choir, "2026 You Hot Mess" × Serov, Christmas at
  Cascad. (Past events auto-hide; this is source cleanup.)
- **Rolled forward** the recurring **St. Mary's Ladies Guild — Armenian Circle Dance Class**
  to its next Sunday (Jan 3, 2027). Description is date-agnostic ("Every Sunday · 6:30 PM").
- **Added 30 new events** with Gohar's uploaded flyers:
  - **New Year's Eve (Dec 31):** Jivalagian Youth Center — Nidal Nasr (Gala); Happy New Year
    2027 at Arbat — Martin Mkrtchyan & Hripsime Hakobyan (Gala); NYE 2027 with Kristine Pepelyan
    & Gor Yepremyan (Gala); NYE Party — Holy Cross Cathedral (Gala); NYE with Joseph Krikorian
    (Gala); New Year's Gala with Martik (Gala).
  - **The Bear's New Year — Children's Christmas Show (Masha and the Bear)** — Dec 28–30 (Cultural).
  - **Armenian Christmas:** Mount Bible Church service — Jan 3, FREE (Community); St. Leon
    Christmas Eve Candlelight Liturgy — Jan 5, FREE (Community); St. Leon Christmas / Blessing
    of Water — Jan 6, FREE (Community).
  - **Concerts & shows:** Sibil — Acoustic Encore (OIA 50th) — Jan 3 (Music); St. Mary's 45th
    Anniversary Christmas Concert — Jan 4, FREE (Music); Shirvanian 10th Anniv. — Nune Yesayan —
    Jan 24 (Music); "Anoush" Opera — Sound of Children — Feb 7 (Music); Titiano Arson — Voice of
    Aznavour — Apr 18 (Music); System of a Down — Rose Bowl — Jun 5 (Music).
  - **Theater & comedy:** "Arizona" — Vahé Berberian — Jan 22–24 (Cultural); "The Passionate
    Guest" — Feb 12 (Comedy); Kev Orkian — "No Sheet" — Feb 26 (Comedy); Guram Amaryan —
    "New and Best" — Apr 10 (Comedy).
  - **Galas:** Hamazkayin Shahan Shahnour 40th — Jan 16; Homenetmen Massis Chapter — Feb 20;
    FAST 10th Anniversary — Mar 11; ARS Western USA (Save the Date) — Mar 14.
  - **Community & culture:** Armenia Basketball Winter Camp — Jan 4–6 (Sports); Hye Notes in
    NoHo karaoke — Jan 8, FREE (Social); Bronze Age Armenia lecture — Jan 21 (Cultural);
    Homenetmen Shant New Year Breakfast — Jan 24 (Community); Hrant Dink's Legacies conference —
    Jan 30, FREE (Cultural); South Bay Annual Dinner Dance — Feb 6 (Social).
- All 30 uploaded flyers used as-is (all render full-frame; none were Reel screenshots). The AMAA
  Child Care Luncheon (Apr 17) was on the calendar but had no uploaded poster, so it was skipped.
- **Footer social links:** added **Facebook** (`facebook.com/ArmenianEventsLA`) and **X/Twitter**
  (`x.com/ArmenianEventLA`) icons to the footer row, alongside the existing Email · Instagram ·
  TikTok · YouTube icons (order: Email · Instagram · Facebook · X · TikTok · YouTube).
- Net: 13 → **33 events**. Preview: `deploy-previews/2026-12-28/preview.html`.
- ✅ **Deployed to production 2026-12-28** (Netlify project `amazing-cranachan-4cc940`,
  deploy `6b32d6e5affb021a9df068b6`). Verified live at https://armenianeventsla.com — 33 events,
  new footer Facebook/X links serving. `main` fast-forwarded to match.

## 2026-12-28b — Poster fix: crop wide promo cards to their content

> Follow-up to the 2026-12-28 deploy. Six uploaded flyers were wide/landscape promo cards
> (Arbat, Kristine & Gor, Martik, Anoush, Kev Orkian, FAST), so they rendered as short "tiny"
> cards next to the tall portrait flyers. Per Gohar's direction, cropped each to its content
> only (no blurred padding / fluff).

- **Arbat, Kristine & Gor, Martik** — each had a real portrait flyer centered on a decorative
  blurred background; cropped to the flyer (446–486 × 675).
- **Kev Orkian, Anoush** — wide promo images with no inner flyer; cropped to the key subject
  (Kev at the piano; the Anoush painting) → clean 504×630 portraits.
- **FAST** — only art was a low-res wide text banner with no portrait content; dropped the poster
  and let the event use its themed gradient title-card instead (clean list row + gradient card).
- Originals backed up; `index.html` event entries unchanged except removing FAST's `poster`.
- **Second pass — trim blank margins.** Several supportarmenian.com share-cards had blank
  padding around the flyer. Trimmed the dead space so they render as proper portraits:
  Joseph Krikorian (cropped black bars), Jivalagian, St. Mary's 45th, Hamazkayin, Shirvanian/Nune,
  South Bay, Guram, Titiano. Mount Bible, Hrant Dink and ARS fill their frame (near-square/wide
  by design) with no margin to trim — candidates for a portrait re-upload if desired.
- ✅ **Redeployed to production 2026-12-28** (Netlify deploy `6b32ed1e9039716361ba7f96`).
  Verified live: trimmed/cropped posters serving (e.g. Joseph 444×600, Jivalagian 401×600,
  Arbat 446×675), FAST on its gradient card. `main` fast-forwarded to match.

## 2026-12-11 — 10 new events + posters (16 → 13)

> Production had advanced to 16 events (deployed 2026-11-29 by another session). This branch
> was restarted from the latest `main` and builds on that state.

- **Added 10 new events** with Gohar's uploaded flyers (branch `claude/cowork-session-context-t7bjj1`):
  - **Surj & Cookie Decorating Party** (NAMI Glendale) — Sat Dec 12, FREE (Community).
  - **ArevaHike — Placerita Canyon & Waterfall** — Sun Dec 13, FREE (Community).
  - **Christmas Cupcake Decorating Workshop** (Homenetmen Massis) — Sun Dec 13, $100 (Community).
  - **Flavors of Armenia Cooking Class** (AYF Artsakh × Esso Bistro) — Sun Dec 13, $30 (Cultural).
  - **Armenian Circle Dance Class** (St. Mary's Ladies Guild) — ongoing Sundays, FREE (Cultural).
  - **Armenian Speed Dating — Christmas Edition** (Urartu Coffee) — Wed Dec 16, $35 (Social).
  - **AESA Christmas Party** — Thu Dec 17, Burbank (Social).
  - **"2026, You Hot Mess!" × Serov** — Sun Dec 20, El Portal Theatre, NoHo (Comedy).
  - **Christmas at Cascad** (ugly sweater party) — Wed Dec 23, Glendale (Social).
  - **Western Armenia: Our Roots. Our Return.** (String Harmonies) — Sat Feb 20, 2027, Santa Ana
    (Music) — note: Orange County.
- **Removed 13 newly-past events** (Nov 28 – Dec 9), including the Burbank Sipan dance series
  (listed Dec 9; runs Wednesdays through Jan 13 — can be re-added rolled forward).
- Total now **13 events**.
- **Deploy:** preview saved to `/deploy-previews/2026-12-11/`. **DEPLOYED to production on
  2026-12-11** (Netlify deploy `6b1c5a20`) after Gohar's green light — verified live at
  armenianeventsla.com (13 events).

---

## 2026-11-28 — 7 new events + posters (19 → 16)

- **Added 7 new events** from Gohar's Nov 28 poster upload and calendar entries: ArevaHike
  Friendsgiving (Nov 29, FREE), CSUN ASA Candlelight Vigil for Artsakh (Nov 29, FREE), Arvest × ACA
  holiday card-making (Dec 3), AAMS Christmas Soirée (Dec 4), St. Leon Christmas Market (Dec 6,
  FREE), Homenetmen Sipan Armenian dance classes (Wednesdays from Dec 9; one card), and AGBU
  Pasadena-Glendale New Year's Eve (Dec 31).
- **Removed 10 newly-past events** (Nov 17–26).
- **Area filter:** added Sylmar, San Fernando, Mission Hills and Pacoima to San Fernando Valley.
- The site now has **16 event cards**.
- **Deploy:** preview saved to `/deploy-previews/2026-11-28/`. **DEPLOYED to production on
  2026-11-29** (Netlify deploy `6b0b76c6`) after Gohar's green light. The live index.html was
  checked against the repo and matches it byte-for-byte. It shows 15 upcoming cards, because
  Queernissage (Nov 28) now hides itself as past. `main` was fast-forwarded to match.

---

## 2026-11-17 — 14 new events + posters (23 → 19)

- **Kept Gohar's Nov 9 edit** on `main` (the schema.org Person search tag in the page head).
- **Added 14 new events** from Gohar's Nov 17 poster upload and calendar entries: Boba for Change
  (Nov 16–22), Becca Melkonian & Friends (Nov 17), USC ASA Friendsgiving (Nov 19), LuysHike #6
  (Nov 21), Sing Yerevan Sing (Nov 22), Grateful Hearts virtual speed dating (Nov 22),
  Zhengyalov Hats Cooking Night (Nov 23), Yeraz Turkey Trot (Nov 26), Cascad Friendsgiving
  (Nov 29), Echoes of Artsakh (Nov 30), APS Professional Forum (Dec 5), Stitch & Brew (Dec 5),
  Massis Paint & Sip (Dec 6), and the AGBU LA Choir holiday celebration (Dec 20).
- **Removed 18 newly-past events** (Oct 30 – Nov 14).
- **Skipped:** GCC Armenian Culture Day (Nov 17, 12–2 PM, already over).
- **Area filter:** added Canoga Park / West Hills / Winnetka to San Fernando Valley, and an
  "Online" area.
- **Fix:** event cards without a poster photo keep a 4:5 poster shape instead of collapsing.
- The site now has **19 event cards**.
- **Deploy:** preview saved to `/deploy-previews/2026-11-17/`. **DEPLOYED to production on
  2026-11-17** (Netlify deploy `6afcd056`) after Gohar's green light. The live index.html was
  checked against the repo and matches it byte-for-byte (19 event cards). `main` was
  fast-forwarded to match.

---

## 2026-10-30 — 5 new events + posters, GiniFest & GHOSTED updates (28 → 23)

- **Added 5 new events** from Gohar's Oct 30 poster upload and calendar entries: Jack Jr
  Halloween Party at Lé Brand (Oct 31), ArevaHike Sturtevant Falls (Nov 1, FREE), APS "Fall Into
  Good Company" (Nov 5), AGBU YPLA Mixer (Nov 13), and Armenian Speed Dating at Urartu (Nov 19).
- **Updated GiniFest 2026**: rescheduled to Sun Dec 6 at the Glendale Civic Auditorium
  (indoors), with the new "New Date" poster.
- **Updated GHOSTED**: venue moved indoors to Vertigo, 400 W Glenoaks Blvd, Glendale.
- **Removed 10 newly-past events** (Oct 23–25).
- **Fixed late-night times**: events ending after midnight now show the right AM time (e.g.
  "8 PM - 1 AM"), events ending at 11:59 PM read "Late", and the "+ Calendar" link carries the
  end time over to the next day.
- **Added an area filter** (📍 Glendale / Burbank / North Hollywood & San Fernando Valley /
  Pasadena & SGV / Los Angeles / Orange County) to Calendar of Events. North Hollywood and the
  San Fernando Valley split into separate buttons automatically when both have upcoming events.
- The site now has **23 event cards**.
- **New look:** a cream background, a red / blue / orange (Armenian flag) stripe frame around
  the window, and a thin burgundy border on every event card. The styles from
  `deploy-previews/2026-10-30/cream-theme.css` were added to `index.html`.
- **Archived** the last dark-design version (`site-history/v7_…`) and this first cream-design
  version (`site-history/v8_…`).
- **Deploy:** preview saved to `/deploy-previews/2026-10-30/` (the approved one is
  `preview-cream.html`). **DEPLOYED to production on 2026-10-30** (Netlify deploy `6ae4ecee`)
  after Gohar's green light ("deploy events + cream"). The live index.html was checked against
  the repo and matches it byte-for-byte (23 event cards, cream design). `main` was
  fast-forwarded to match.

---

## 2026-10-24 — 7 new events + posters (35 → 28)

> Production had advanced to 35 events (deployed 2026-10-12 by another session). This branch
> was restarted from the latest `main` and builds on that state.

- **Added 7 new events** with Gohar's uploaded flyers (branch `claude/cowork-session-context-t7bjj1`):
  - **ArevaHike — Griffith Park Hike** — Sat Oct 24, FREE (Community).
  - **Surj & Paint — NAMI Glendale** — Sat Oct 24, Verdugo Park, FREE (Community).
  - **Spooky Afternoon Tea — WanderCrust** — Sat Oct 24, Chatsworth (Social).
  - **Harvest Festival — UACC** — Fri Oct 30, FREE (Festival) — in-style poster (upload was a
    Reel screenshot with a ▶ overlay).
  - **Walk to End Alzheimer's — ACA L.A.** — Sun Nov 1, Santa Monica, FREE (Community).
  - **Spooky Halloween Hike — Beaudry Loop** — Sun Nov 1, Glendale, FREE (Community) — in-style
    poster (upload was a dark Reel screenshot).
  - **Armenian Frame Drum Workshop** — Sun Dec 13, Glendale, FREE (Music).
- **Removed 14 newly-past events** (Oct 13–23): SOAD exhibition, Sip N' Carve, Gata Making,
  Trivia Night, Speed Dating (Oct 15), ACA Craft & Chat, Mesrobian Cultural Night, Kataro Wine
  Tasting, Surj & Stories, LuysHike #5, Vinyl Night, Yerevan 90's Night, Laughing Lavash, APS
  "Perform Without Burning Out".
- **Skipped:** *Gini Aratashen Wine Tasting* and *Poker Night — SFV* (both Oct 23, already past).
- Total now **28 events**.
- **Deploy:** preview saved to `/deploy-previews/2026-10-24/`. **DEPLOYED to production on
  2026-10-24** (Netlify deploy `6adbfffd`) after Gohar's green light — verified live at
  armenianeventsla.com (28 events).

---

## 2026-10-12 — 8 new events + posters (34 → 35)

- **Added 8 new events** from Gohar's Oct 12 poster upload and calendar entries (branch
  `claude/cowork-session-context-t7bjj1`): Sip N' Carve (UCLA ASA, Oct 14), Gata Making
  (USC ASA, Oct 14), ACA Craft & Chat (Oct 15), Kataro Wine Tasting at Gini (Oct 16), Homenetmen
  Sipan "Let's Take a Hike" (Oct 24), AAMS Brand Park Hike (Oct 24), Hye Notes #11 (Nov 6,
  FREE), and Vartoush Loves You! (Nov 12).
- **Updated GiniFest 2026**: moved to Sun Nov 1 (rain postponement).
- **Updated The Diary of an Armenian Comedian**: 7:30 PM showtime, new poster, and a Tickets link.
- **Removed 7 newly-past events** (Oct 6–11).
- **Skipped:** AREVAHIKE Sturtevant Falls (Oct 10) and Cascad Craft'd (Oct 11), which have
  already passed.
- The site now has **35 event cards**.
- **Deploy:** preview saved to `/deploy-previews/2026-10-12/`. **DEPLOYED to production on
  2026-10-12** (Netlify deploy `6acd60af`) after Gohar's green light. The live index.html was
  checked against the repo and matches it byte-for-byte (35 event cards). `main` was
  fast-forwarded to match.

---

## 2026-10-06 — 15 new events + posters (30 → 34)

- **Added 15 new events** from Gohar's Oct 6 poster upload and calendar entries (branch
  `claude/cowork-session-context-t7bjj1`): UCLA Trivia Night (Oct 6), Vigen Hovsepyan concert
  (Oct 9), NAMI Glendale Summer Party (Oct 11), Armenian Speed Dating at Urartu (Oct 15),
  LuysHike #5 (Oct 17), Armenian Vinyl Night at MOMED (Oct 21), Yerevan's 90's Night at
  L'Avenue (Oct 21), APS "Perform Without Burning Out" (Oct 22), Peto Poghosyan solo show
  (Oct 23–25), AGBU LA Choir "Love & Homeland" (Oct 24, Costa Mesa), Serov × TRU8 (Oct 24),
  Arbat Fall Fest (Nov 8, FREE), Homenetmen Day (Nov 13), AGBU Scouts Cars & Coffee (Nov 14),
  and Queernissage (Nov 28).
- **Updated Golden Autumn Festival**: the end time is now 7 PM, matching the calendar edit.
- **Removed 11 newly-past events** (Sep 26 – Oct 4).
- The site now has **34 event cards**.
- **Deploy:** preview saved to `/deploy-previews/2026-10-06/`. **DEPLOYED to production on
  2026-10-06** (Netlify deploy `6ac554ab`) after Gohar's green light. The live index.html was
  checked against the repo and matches it byte-for-byte (34 event cards). `main` was
  fast-forwarded to match.

---

## 2026-09-26 — 11 new events + posters (31 → 30)

- **Added 11 new events** from Gohar's Sep 25 poster upload and calendar entries (branch
  `claude/cowork-session-context-t7bjj1`):
  - **Brothers Coffee Grand Opening — RTUN Coffee Rave**: Sun Sep 27, Burbank, free latte (Social).
  - **Dice House — Backgammon Tournament (Genätz × Reserve)**: Sun Sep 27, Glendale (Social).
  - **Surj & Stories — Coffee, Stories & Hope (NAMI Glendale)**: Sat Oct 3 / 10 / 17, FREE
    (Community). One card per session.
  - **Orran Annual Gala — Honoring Haig Bagerdjian**: Sat Oct 3, Petersen Museum (Gala). Tickets
    link goes to orran.org/events-list.
  - **Open Mic Night — Hamazkayin Artee Society**: Sun Oct 4, Glendale (Art).
  - **Armenian Coffee Ritual Experience — Kavat Cafe**: Sat Oct 10, Eagle Rock (Cultural).
  - **System of a Down: 25 Years of Toxicity — Exhibition**: Oct 13–18, Beyond the Streets, FREE (Music).
  - **Cascad Halloween Party**: Sat Oct 31, Glendale (Social).
  - **GHOSTED Halloween Party (Genätz × Kyank × Ascenseur House)**: Sat Oct 31, PARC Glendale (Music).
  - **Golden Autumn Festival (Voske Ashun)**: Fri Nov 6, North Hollywood, FREE (Festival).
  - **Après Ararat — Yeraz Blend Fundraiser for Orran**: Thu Nov 19, La Cañada (Gala).
- **Updated Holy Cross Armenian Food Fair & Fest**: added that international performer Suro
  is featured, matching the calendar edit.
- **Removed 14 newly-past events** (Sep 16–25).
- **Skipped:** AESA Leadership Panel (Sep 25, already past) and the Early Birdz "Family Rave"
  (Oct 4), which is still a placeholder.
- The site now has **30 event cards**.
- **Deploy:** preview saved to `/deploy-previews/2026-09-26/`. **DEPLOYED to production on
  2026-09-26** (Netlify deploy `6ab711d4`) after Gohar's green light. The live index.html was
  checked against the repo and matches it byte-for-byte (30 event cards). `main` was
  fast-forwarded to match.

---

## 2026-09-15 — 6 new events + posters (34 → 31)

- **Added 6 new events** with Gohar's uploaded flyers (branch `claude/cowork-session-context-t7bjj1`):
  - **Mexican & Armenian Comedy — Jack Jr & Friends** — Fri Sep 18, HaHa Club, NoHo (Comedy).
  - **CSUN ASA × AEO — Back to School Party** — Sat Sep 19, Porter Ranch, $10 (Social).
  - **The Sixth Glass — Immersive Tasting** (L'Avenue Glendale) — Thu Sep 24, 21+ (Social).
  - **Coffee & Conversation — Meet Arin & Midya** (Urartu Coffee) — Sat Sep 26, FREE (Community).
  - **Soorj Session — GALAS** (LGBTQ+ Armenian Society) — Sat Oct 3, Glendale, FREE (Community).
  - **Trivia Night — Scholarships for Armenia** — Thu Oct 15, Hero House Glendale (Community).
- **Removed 9 newly-past events** (Sep 4–13): Gini tasting, End of Summer Hike, Vartoush, both
  Surj & Chat sessions, LuysHike #4, Mesrobian Car Show, ACA Game Night, WanderCrust Tea.
- **Skipped:** *Early Birdz "Family Rave"* (Oct 4) — calendar marks it a placeholder, Armenian
  connection not yet confirmed.
- **Removed "Opening Night — Armenian Film Festival (Rooftop Party)"** from the site and the
  Google Calendar (per Gohar — it's part of the same Armenian Film Festival entry, Sep 16–20).
- **Added "Holy Cross Armenian Food Fair & Fest"** (Sat Oct 24, Noon–10 PM, Montebello, FREE,
  Festival) to the site and the Google Calendar (from the flyer Gohar shared). Poster is an
  in-style recreation (the IG post only served a title-cropped square). The Backgammon
  Tournament is part of this same fest.
- Total now **31 events**.
- **Deploy:** preview saved to `/deploy-previews/2026-09-15/`. **DEPLOYED to production on
  2026-09-15** (Netlify deploy `6aa9c401`) after Gohar's green light — verified live at
  armenianeventsla.com (31 events).

---

## 2026-09-04 — 9 new events + posters (29 → 34)

- **Added 9 new events** with Gohar's uploaded flyers (branch `claude/cowork-session-context-t7bjj1`):
  - **Gini Armenian Indigenous-Grape Wine Tasting** — Fri Sep 4, Burbank, FREE (Cultural).
  - **Surj & Chat** (NAMI Glendale) — two sessions: Thu Sep 10 (Pacific Park Library) and Sat
    Sep 12 (Central Library), FREE (Community).
  - **Game Night — ACA × Urartu Cafe** — Sat Sep 12, Glendale (Social).
  - **Armenian Film Festival 2026** — Sep 16–20, Glendale (Film/TV), plus its featured events:
  - **Opening Night — AFF Rooftop Party** — Wed Sep 16, The Glenmark (Film/TV).
  - **Karren Karagulian: Guest of Honor** — Fri Sep 18, The Americana (Film/TV).
  - **Governance & Shared Responsibility Symposium (AAMS × MLARI)** — Sat Sep 19, Alhambra,
    FREE (Community); register mlari26.eventbrite.com.
  - **Hye Notes #10 — Armenian Karaoke Night** — Fri Sep 25, North Hollywood, FREE (Social).
- **Removed 4 newly-past events:** Galas Film Night (Aug 29), Art After Dark (Aug 29), Speed
  Dating Sep 2, Echoes of Our Ancestors (Sep 3).
- Notes: two Gini posters uploaded for the same Sep 4 event (used the elegant one); Hye Notes
  #10 flyer says "Thursday" but Sep 25 is a Friday — went with the calendar date.
- Total now **34 events**.
- **Deploy:** preview saved to `/deploy-previews/2026-09-04/`. **DEPLOYED to production on
  2026-09-04** (Netlify deploy `6a9a1279`) after Gohar's green light — verified live at
  armenianeventsla.com (34 events).

---

## 2026-08-29 — 7 new events + posters (24 → 29)

- **Added 7 new events** with Gohar's uploaded flyers (branch `ingest/2026-07-15`):
  - **Galas Film Night, Vol. III** — Sat Aug 29, Akbar, Silver Lake (Film/TV).
  - **Yoga and Coffee** (Screaming Yoga × Kavat) — Sat Sep 26, Eagle Rock, $35 (Community).
  - **Armenian Experience** (Hillside Events) — Sat Sep 26, RSVP loc., $120 (Cultural).
  - **Group Dances Masterclass with Tom Bozigian** — Sat Oct 3, Burbank, $50 (Cultural).
  - **Armenian Cultural Night** (Mesrobian School) — Fri Oct 16, Pico Rivera (Cultural).
  - **The Diary of an Armenian Comedian** (Antic) — Fri Nov 6, Pasadena, time TBA (Comedy).
  - **AECP Annual Gala** (Honoring Dr. Roger V. Ohanesian) — Fri Nov 14, Balboa Bay Resort,
    Newport Beach (Gala) — note: Orange County, outside greater LA.
- **Removed 2 newly-past events:** AGBU YP Industry Spotlight (Aug 26) and Armenian Wine
  Tasting — Khachen @ Gini (Aug 28).
- Total now **29 events**.
- **Follow-up tweaks (same round):** marked the **End of Summer Hike & Waterfall Swim** as
  **FREE**; nudged the hero **banner** crop (`object-position: center 60%`) so the "IN LOS
  ANGELES" line isn't clipped on wide screens; swapped in Gohar's new **TUMO 15th Anniversary
  Gala** green/gold poster; and reworded the generated **Stoddard Falls hike poster** into
  full sentences (its IG source is a video), removing middot separators that read like dots.
- **Deploy:** preview saved to `/deploy-previews/2026-08-29/`. **DEPLOYED to production on
  2026-08-29** (Netlify deploy `6a934178`) after Gohar's green light — verified live at
  armenianeventsla.com (29 events).

---

## 2026-08-25 — Removed past events + 7 new events (66 → 24)

- **Removed all 49 past events** (date before 2026-08-25) from the `EVENTS` array — June/July,
  the World Cup watch-party series, and everything through Aug 21. The site already auto-hides
  past events at render, so this is source cleanup; history remains in `deploy-previews/`,
  `site-history/`, and the Google Calendar.
  - ⚠️ Two recurring markets were removed with the past batch (their listed date had passed):
    **Downtown Burbank Cultural Market** and **Glendale Cultural Night Market** — re-add rolled
    forward if still running.
- **Added 7 new events** with Gohar's uploaded flyers (branch `claude/cowork-session-context-t7bjj1`):
  - **Armenian Wine Tasting — Khachen Estate @ Gini** — Fri Aug 28, 6–9 PM, Gini Burbank (Cultural).
  - **Mesrobian Car Show (Montebello AYF)** — Sat Sep 12, 9 AM–1 PM, Pico Rivera, $20/$5 (Community).
  - **Armenian Bar Association — Judges' Night & Awards Dinner** — Thu Sep 17, Los Feliz,
    $75–$350 (Gala); tickets armenianbar.org/JN2026.
  - **AGBU Global Run — Team Greater LA** — Sun Sep 20, Griffith Park, 10K/5K (Sports);
    register agbu.org/global-run-2026.
  - **Armenian Speed Dating (Sep 16)** and **(Sep 23 "For All")** — Urartu Coffee, Glendale,
    $35 (Social) — Speed Dating kept as three separate dated cards (Sep 2 / 16 / 23) per
    Gohar. The uploaded Sep 16 file was actually the Sep 2 flyer, so the Sep 16 card now uses
    a **date-correct in-style poster** (yellow/pink, matching the real Sep 2 & Sep 23 flyers).
  - **Backgammon Tournament — Holy Cross Armenian Food Fest** — Sat Oct 24, 3 PM, Montebello,
    $25 (Community).
- **Skipped:** *Armenian Folk Dance Workshop* (Maple Park, Aug 23) — poster uploaded but date
  already past.
- Total now **24 events**.
- **Deploy:** preview saved to `/deploy-previews/2026-08-25/`. **DEPLOYED to production on
  2026-08-25** (Netlify deploy `6a8de4ab`) after Gohar's green light — verified live at
  armenianeventsla.com (24 upcoming events; past events removed; 7 new events with posters).

---

## 2026-08-18 — 6 new events + posters (60 → 66)

- **Added 6 events created on the Google Calendar today (2026-08-18):**
  - **Armenian Speed Dating — Ages 26–40** (Urartu Coffee) — Wed Sep 2 (also Sep 16),
    7–9 PM, Glendale, $35 (Social). *Previously a skipped category; included because it
    was added to the calendar — flagged in the preview for confirmation.*
  - **End of Summer Hike & Waterfall Swim — Stoddard Falls** — Sun Sep 6, 8:45 AM carpool,
    Angeles Nat'l Forest (Community).
  - **Vartoush Loves You! — Mary Basmadjian at Flappers** — Thu Sep 10, 7:30 PM, Burbank
    (Comedy).
  - **LuysHike #4 — Community Hike** — Sat Sep 12, 7 AM, LA area TBA (Community, FREE).
  - **WanderCrust Tea — A Magical Tea Party** — Sun Sep 13, 11:30 AM, The Valley Hive,
    Chatsworth (Social).
  - **Laughing Lavash — Armenian Comedy Night (Jack Jr @ CSUN)** — Thu Oct 22, time TBA,
    CSUN Northridge (Comedy).
- **Posters:** Gohar uploaded the real full flyers to GitHub (branch
  `claude/cowork-session-context-t7bjj1`), so the site now uses the **real posters** for
  Armenian Speed Dating, LuysHike #4, Laughing Lavash, Vartoush, and WanderCrust Tea
  (replacing the earlier IG crops / in-style stand-ins). **Stoddard Falls** keeps its
  in-style generated poster — no flyer was uploaded and its IG post is a Reel (▶ overlay).
- **Speed Dating posters:** the two uploaded files (`…-sep2`, `…-sep16`) are the same Sep 2
  flyer; kept as a single card dated Sep 2 noting Sep 16 — pending Gohar's call on splitting.
- **Real ticket links (from Gohar):** upgraded two events from their Instagram link to the
  real ticket page — **Vartoush** → Flappers Comedy (`flapperscomedy.com/site/shows.php?event_id=77352`,
  "Tickets"); **WanderCrust Tea** → the event's Canva site (`wandercrust.my.canva.site`,
  "Tickets"); **Armenian Speed Dating** → the sign-up site
  (`armenianspeeddating.com/armenian-sd-sign-up`, "Sign Up").
- **Skipped:** *Jazz Night — Trio Brio* (Homenetmen Burbank, Aug 15) — already past.
- **Poster fix:** replaced the **AGBU Gala Night** poster — Instagram only served a square
  center-crop of the portrait flyer (title/photo/date cut off, looked zoomed) — with a clean
  full-frame in-style gold-on-black poster. (Root cause of "zoomed" posters: IG only exposes
  a 640×640 center crop publicly; the full flyer needs their private API.)
- Events **appended** to the `EVENTS` array (the site sorts by date at render time). Total
  now **66 events**.
- **Deploy:** preview saved to `/deploy-previews/2026-08-18/`. **DEPLOYED to production on
  2026-08-18** (Netlify deploy `6a862347`) after Gohar's green light — verified live at
  armenianeventsla.com (66 events; real posters + real ticket links for Vartoush, WanderCrust,
  Speed Dating).

---

## 2026-08-07 — 3 new events + 2 posters (57 → 60)

- **Added 3 events that were on the "Armenian Events of LA" Google Calendar but not yet on
  the site:**
  - **Glendale Cultural Night Market** — Sat Aug 8, 5–10 PM, Artsakh Paseo, Downtown
    Glendale (Shopping, FREE). Newly-launching weekly Saturday market; modeled as a single
    card like the Downtown Burbank market. Link → Instagram (@glendaleculturalnightmarket).
  - **San Gabriel Valley Phoenix Poets — Fundraising Celebration** — Sat Aug 15, 7–9 PM,
    La Cañada (address shared on RSVP) (Community; fundraiser for the 2025–26 Anthology &
    Eaton Fire relief). Link → Instagram (@raffijoe; RSVP/donate via bio link).
  - **AGBU Gala Night — featuring Harout Pamboukjian** — Fri Sep 18 (evening), Deluxe
    Banquet Hall, Burbank (Gala; $150; proceeds benefit AGBU Camp Nairi). Link → real
    ticket page `agbu.org/gala-night-reserve` (Tickets).
- **Posters:** pulled the Glendale and AGBU Gala flyers from their Instagram posts into
  `/images` (`glendale-cultural-night-market.jpg`, `agbu-gala-night-harout.jpg`). The
  Phoenix Poets flyer is landscape and Instagram only serves a title-cropping square crop,
  so `images/sgv-phoenix-poets.jpg` is a clean **in-style recreation** (blue field, white
  angled banners, yellow "Fundraising Celebration" bar) built from the event's real
  details; dropping the organizers' real flyer at that same path will override it.
- **Marked "Armenian Frame Drum Circle" (Aug 9) as SOLD OUT** (`discount:"SOLD OUT"`),
  same red badge as the Navasartian Victory Ball.
- Events **appended** to the `EVENTS` array (the site sorts by date at render time). Total
  now **60 events**.
- **To confirm before deploy:** Glendale market launch date (flyer/calendar say "coming
  soon"); AGBU Gala exact start time (not on flyer). See preview README.
- **Deploy:** preview saved to `/deploy-previews/2026-08-07/`. **DEPLOYED to production on
  2026-08-07** (Netlify deploy `6a7648d7`) after Gohar's green light — verified live at
  armenianeventsla.com (60 events, 3 SOLD OUT, all three posters serving 200).

---

## 2026-08-01 — 5 new events + posters (52 → 57)

- **Added 5 events created on the Google Calendar today**, with posters uploaded on the
  Cowork branch and pulled into `/images`:
  - **"The Animal People" — Documentary Screening** (Armenian Vegans of LA × Center for
    Armenian Arts) — Tue Aug 4, 7 PM, Center for Armenian Arts, Glendale (Film/TV, FREE).
  - **Armenian Frame Drum Circle** (Ververi Coffee Collective × Center for Armenian Arts)
    — Sun Aug 9, 10 AM, Center for Armenian Arts, Glendale (Music; RSVP by Aug 2).
  - **AGBU YP LA — Industry Spotlight: Katherine Sarafian** — Wed Aug 26, 6:30–8:30 PM,
    Pasadena (Community; application-based).
  - **Ethno Colors — Live in Concert (Komitas 157th)** (Armenian Arts) — Sat Sep 26,
    7:30 PM, Alex Theatre, Glendale (Music; links to real ticket page tickets.armenianarts.com).
  - **Armenian Food Fest** (Armenian Arts) — Sun Oct 11, 12–9 PM, 222 N Orange St,
    Glendale (Festival, FREE).
- **Food Fest address** taken from the poster (**222** N Orange St), which differs from
  the calendar entry (211 N Orange St) — flagged in the preview README for confirmation.
- Events **appended** to the `EVENTS` array (the site sorts by date at render time).
- **Added the missing RSVP link to "Converge — Armenian Professionals Social" (Aug 13).**
  Its flyer only had a QR code; decoded it to the event's Luma page
  (`https://luma.com/nihr0c0s`, verified), added as an **RSVP** button, and updated the
  description ("RSVP via the QR code on the flyer" → "RSVP via the link below").
- **Upgraded "Echoes of Our Ancestors II" (Sep 3) from an Instagram post to its official
  Ticketmaster page** (`.../event/0900644DC8232D23`, verified — Greek Theatre, Sep 3 2026),
  labeled **Tickets**. The poster itself says "Tickets at Ticketmaster.com."
- **Armenian Paint & Chill — Masis & Sis (both Aug 7 & Aug 16 sessions)** → decoded the
  RSVP QR on the flyer to its ACA LA SignUpGenius page
  (`signupgenius.com/go/...-acalaart`, HTTP 200 verified), labeled **RSVP**.
- **APS Sunset Social (Aug 21)** → replaced the Instagram post with the official Eventbrite
  ticket page (`.../sunset-social-with-aps-tickets-1995703141820`, verified), labeled
  **Tickets** (tracking params stripped).
- **Hye Notes #9 (Aug 14)** → replaced the Instagram post with its Partiful RSVP page
  (`partiful.com/e/EZgGxxpHCdwCOMimA3ZQ`, from the post caption, HTTP 200 verified),
  labeled **RSVP**. Description already matched the caption; no change needed.
- **GiniFest 2026 (Oct 11)** → swapped the Instagram post for the official festival site
  (`ginifest.com`, HTTP 200), relabeled **Details** (was mislabeled "Tickets" on an IG link).
- The parallel Cowork branch's `index.html` edits (Jul-30 batch) were **not** merged —
  production already had those events; only the 5 new posters were taken from that branch.
- Preview: `deploy-previews/2026-08-01/`. **DEPLOYED to production (armenianeventsla.com) on
  2026-08-01** after Gohar's green light (Netlify deploy `6a6e5e21`, verified live).

## 2026-07-31 — 2 new events, Bardez SOLD OUT, rectangular UI, Art & Books categories (50 → 52)

- **Added 2 events created on the Google Calendar today** (posters pulled from the
  `ingest/2026-07-15` branch):
  - **Hye Notes #9 — Karaoke Social Mixer** — Aug 14, The Good Nite Karaoke Bar,
    North Hollywood (Social, FREE, 21+).
  - **APS Sunset Social — Networking & Scholarship Fundraiser** — Aug 21, The
    Valorian (White Rabbit Pool Deck), West Hollywood (Social, $45 members / $55
    non-members, 21+).
- **Collective Noise — Art Exhibit end date extended to Aug 21** (was Jul 31), to
  match the calendar update.
- **Marked "AGBU LA Choir 'Bardez' Karaoke Night" (Fri Jul 31) as SOLD OUT** —
  added `discount:"SOLD OUT"`, so it shows the red SOLD OUT badge like the
  Navasartian Victory Ball.
- **De-pilled the UI:** changed every pill-shaped element (`border-radius:999px`)
  to a rectangular `4px` — the top badge, filter chips, all category tags, and the
  SOLD OUT / FREE / date-range badges. Also squared the action buttons and poster
  date-chip (`.btn`, `.mini`, `.submit`, modal actions, `.datechip`: 10–12px → 4px).
  Left the round icon buttons (social links, modal ✕, carousel arrows, logo) and the
  card/container corners as-is.
- **Added an "Art" category** (indigo `#4338ca`); the filter bar picks it up
  automatically since chips are derived from the events. Recategorized 4 events:
  **Art After Dark** (was Gala — it's an art fundraiser, not a gala), **Collective
  Noise — Art Exhibit** (was Cultural), and both **Armenian Paint & Chill** sessions
  (Aug 7 & Aug 16, were Cultural).
- **Added a "Books" category** (forest green `#15803d`) for book signings / author
  talks; moved **Vahe Berberian × Anahid Oshagan — Book Signing** (Aug 6) into it
  (was Cultural). One event for now, ready for future book events.
- **Moved the FREE / SOLD OUT badges next to the category tag** (instead of beside
  the title) on the cards, list rows, and modal — grouped via a small `.ctags`
  flex wrapper. Titles are now clean.
- Snapshot: `deploy-previews/2026-07-31/preview.html`. Site now **52 events**.
  Google Calendar already had these events (they're the source); not modified here.
- ✅ **DEPLOYED to production 2026-07-31** — Netlify deploy `6a6d03b38673a307de2a2906`,
  live at https://armenianeventsla.com (Gohar green-lit "deploy it").

---

## 2026-07-30 — 6 new August events added (44 → 50)

- Gohar uploaded 5 posters (to the ingest branch) + added events to the calendar. Pulled the posters,
  matched them to the calendar events, and added to the site:
  - **Acoustic Sundaze — Aren Emirsian @ Kavat Coffee** — Aug 2, Eagle Rock (Music, free)
  - **Vahe Berberian × Anahid Oshagan — Book Signing** — Aug 6, Armenian Arts Center Glendale (Cultural)
  - **Armenian Paint & Chill — Masis & Sis (ACA LA)** — Aug 7 5PM **and** Aug 16 12PM (two sessions,
    both added; Cultural, $20, Alzheimer's Care for Armenia fundraiser)
  - **Coffee Cup Readings with Melineh @ Urartu Café** — Aug 9, Glendale (Cultural, $45 tasseography)
  - **Converge — Armenian Professionals Social** — Aug 13, The Room Santa Monica (Social)
- **Created the Converge calendar event** — its poster was uploaded but no calendar entry existed;
  built it from the flyer (Aug 13, 7 PM, The Room SM, hosted by AAMS/ABA/AESA) so the calendar (and
  "Subscribe" feed) stays complete.
- **Poster fixed (2026-07-30):** the first `vahe-berberian-book-signing.jpg` was a podcast thumbnail;
  Gohar re-uploaded the real flyer (`vahe-flyer-slide2.jpg`). Swapped it into the canonical filename,
  removed the redundant slide file, and corrected the event details it clarified — book **"Letters
  from Zaatar"** by Vahé Berberian, venue **Center for Armenian Arts, 250 N Orange St, Glendale, CA
  91203** (was 91209). Synced the Google Calendar entry to match.
- Preview only; not deployed. Site now 50 events.

---

## 2026-07-21 (cont.) — Modal close (X) moved outside the card

- Per Gohar: the event-detail modal's close **✕** was too opaque and sat on top of the poster. Moved
  it **outside the card** — now a lighter, translucent/blurred circle fixed at the top-right of the
  viewport, off the poster. Bumped the modal's top padding (30→62px) so the button clears the card on
  mobile too (where the card is near full-width). Verified on desktop and a 390px mobile viewport.
- Preview only; not deployed.

---

## 2026-07-21 — First automated Cowork ingest processed (+1 event, +1 update)

- 🎉 The **automated Cowork→GitHub pipeline worked end to end** for the first time: Cowork pushed
  `ingest/2026-07-15` (poster + manifest.json) on its own. Processed it:
  - **Added new event: "Armenian Wine Tasting — Karas Wines @ Gini"** — Fri Jul 31, 6–9 PM, Gini
    (Burbank), FREE, featuring Karas Wines; real poster from the ingest branch. Site now 44 events.
  - **Updated Echoes of Our Ancestors II** — added celebrated ballet dancer **Ludvig Ispiryan** to
    the lineup (per the calendar update in the manifest).
  - Manifest also re-listed the 6 earlier events (already live) and 12 correctly-skipped posts.
- Staged on the working branch; awaiting green light to deploy.

---

## 2026-07-15 (cont.) — Festival poster retrieved from Instagram & wired (mismatch resolved)

- Pulled the real **Armenian Independence Day Festival** flyer from the source IG post
  (instagram.com/p/DayKsSyPIx8) and wired it in — resolving the earlier wrong-file mismatch.
  Overwrote the incorrect Appreciation-Brunch image at `images/armenian-independence-day-festival.jpg`.
  **All 43 events now have real posters.**
- **How (note for future runs):** direct Instagram fetches are blocked here (post page login-walled,
  bare CDN URL 403s), but WebFetch on the post can extract the *fully-signed* scontent CDN URL, which
  then downloads via curl. Worked for this reel cover frame (640×1136). Not guaranteed for every post
  (signatures expire; some posts stay walled), but a usable route when it works.
- Staged on the working branch; **not yet deployed** (small follow-up to the main deploy below).

---

## 2026-07-15 (cont.) — 🚀 DEPLOYED to production

- On Gohar's green light ("im satisfied please deploy"), deployed the full batch to
  armenianeventsla.com. Fast-forwarded `main` b4de650 → 6b983f3; Netlify auto-published.
- **Verified live:** 43 events; new hero banner (837 KB, the redesign); Music=pink / Sports=teal
  category colors; This Month section; Winter/Spring + Comedy/Film-TV/Festival/Gala filters; all
  new posters + AUA + golf + logo favicon return HTTP 200.
- Shipped in this deploy: new banner, translucent/opaque-glyph scroll arrows, AUA gala full listing,
  golf poster, 6 new events (Karmir, WC Final, All-Stars, Pickleball, Independence Day Festival, ANCA)
  with 5 real posters, expanded category taxonomy + season filters, and the category recolors.
- **Known follow-up (not blocking):** the 27th Independence Day Festival still shows a gradient card —
  its uploaded poster was the wrong flyer (a Jan 11 Appreciation Brunch). Awaiting the correct festival
  flyer. The mismatched `images/armenian-independence-day-festival.jpg` is currently an unused file.

---

## 2026-07-15 (cont.) — Category color tweaks

- Recolored 3 category pills per Gohar: **Sports** green → **teal** (#14b8a6), **Music** violet →
  **pink** (#ec4899), **Film/TV** cyan → **brown** (#7c4a1e). (Film/TV leaving cyan also removes the
  earlier teal/cyan proximity with Sports.) Verified rendered colors. Preview only; not deployed.

---

## 2026-07-15 (cont.) — Wired 5 of 6 new-event posters; 1 flagged as a mismatch

- Gohar uploaded posters for the 6 new events. Verified each; wired the **5 that match**:
  Karmir Film Lab, World Cup 2026 Final Watch Party, Armenian All-Stars, Summer Pickleball, ANCA
  WR Gala. Also enriched two venue addresses read off the flyers (World Cup Final → 75 E Santa
  Anita Ave; Pickleball → 5155 Old Scandia Ln).
- ⚠️ **Mismatch flagged:** `images/armenian-independence-day-festival.jpg` is actually a flyer for a
  **volunteer Appreciation Brunch** (Nor Serount Cultural Association) — Sunday **Jan 11, 2026**,
  11 AM, AEBU Center, 1060 Allen Ave, Pasadena — **not** the Sept 20 Independence Day Festival at
  Verdugo Park. Left the festival on its gradient card, pending Gohar's decision (wrong file? a
  separate event? note Jan 11 2026 is already past unless the year is 2027).
- Preview only; not deployed.

---

## 2026-07-15 (cont.) — Expanded category taxonomy + Winter/Spring season filters

- Added **4 new categories** (with distinct pill colors) and re-sorted events into them:
  - **Comedy** (yellow) — Mary Basmadjian, Armenian All-Stars
  - **Film/TV** (cyan) — Armenians in Television panel, Karmir Film Lab
  - **Festival** (red) — Navasartian Games & Festival, Vartavar, GiniFest, Armenian Independence Day Festival
  - **Gala** (purple) — TUMO, Navasartian Victory Ball, AUA, ANCA Awards, Art After Dark
  - Category filter chips now: Social, Cultural, Sports, Music, Community, Festival, Gala, Shopping, Film/TV, Comedy (auto-generated from events in use).
- Added **Winter** and **Spring** to the season date filters (alongside Summer/Fall); simplified the
  season logic to month-based so Winter's Dec–Feb wrap works. (No winter events on the calendar yet,
  so the Winter chip is empty until one is added — it's ready for when they come.)
- Verified: filters work (Gala → 4 upcoming, Film/TV → 1 upcoming; past events stay hidden). Preview
  only; not deployed.

---

## 2026-07-15 (cont.) — 6 new events added from the calendar (37 → 43)

- A Cowork run added 6 new events to the Google Calendar; pulled them onto the site (calendar =
  source of truth). **No posters were uploaded for these**, so they use gradient fallback cards for
  now — real posters can be dropped into `images/` later, same flow as before.
  - **Karmir Film Lab LA — Opening** — Jul 18, Frogtown (Cultural)
  - **World Cup 2026 Final — Watch Party (Burbank)** — Jul 19, Burbank Youth Center, $50 (Sports)
  - **Armenian All-Stars — Comedy at UCB Franklin** — Aug 7 (Social); ticket link resolved from bio (linktr.ee/artoun)
  - **Summer Pickleball Fundraiser — Homenetmen Massis** — Aug 15, Calabasas, $75 (Sports)
  - **27th Annual Armenian Independence Day Festival** — Sep 20, Verdugo Park Glendale, FREE (Cultural)
  - **ANCA Western Region Annual Awards Gala 2026** — Oct 11, Taglyan Complex, save-the-date (Community)
- **Posters still pending for all 6** (gradient placeholders until uploaded). Preview only; not deployed.

---

## 2026-07-15 (cont.) — New hero banner + scroll-arrows restyled

- **New hero banner** installed: Gohar uploaded the redesigned banner (repositioned text, wider
  layout) as `images/banner.png`, replacing the original. Confirmed it renders in the hero.
- **Scroll-nav arrows** restyled per Gohar: smaller (42→32px), circle background kept **translucent
  + blurred** so it doesn't cover text, but the **white arrow glyph is now fully opaque** (dropped
  the earlier container-wide dimming) so the control stays legible. Hover still fills to apricot.
- Preview only; **not deployed** (Gohar: "deployed enough this week").

---

## 2026-07-15 — Final two posters + AUA gala fully built out (all 37 events now have real posters)

- Gohar uploaded the last two posters. Normalized the browser-mangled filenames
  (`armenian-open-2026 (1).jpg` → `armenian-open-2026.jpg`; `AUA GALA.jpg` → `aua-gala.jpg`),
  verified both are the genuine flyers, and wired them in.
- **Armenian Open 2026** now shows its real flyer (was the gradient placeholder).
- **AUA 35th Anniversary Gala** built out from a bare save-the-date into a full listing, using the
  official page (philanthropy.aua.am/aua35) + the IG post Gohar provided: real poster, venue
  (**The Beverly Hilton, International Ballroom, Beverly Hills**), **5:00 PM** cocktail reception /
  6:30 PM program, ticket link, and RSVP-by Oct 5 note. **Also synced the Google Calendar** entry
  (was a bare all-day event) to the timed event with venue, description, and ticket link.
- Result: **every one of the 37 events now has a real poster** (no gradient fallbacks remaining).
- **Still outstanding:** the new hero banner (not yet uploaded — `images/banner.png` unchanged).
- Rebuilt previews. **Deploy:** staged on the working branch; awaiting Gohar's green light for the
  follow-up production deploy.

---

## 2026-07-14 (cont.) — Real posters wired for 4 of 5 new events

- Gohar uploaded posters to the working branch. Verified each is the genuine Instagram flyer and
  wired them in: **Trivia Sunday** (`trivia-sunday-momed.jpg`), **Armenian Vinyl Night**
  (`armenian-vinyl-night.jpg`), **AGBU Bardez Karaoke** (`bardez-karaoke-agbu.jpg` — updated the
  event's poster reference to match the uploaded filename), **Art After Dark** (`art-after-dark.jpg`).
- **Still on gradient placeholders (not uploaded):** *Armenian Open 2026 — Golf Tournament*
  (`armenian-open-2026.jpg` missing) and the **new hero banner** (`images/banner.png` unchanged
  from the original).
- Note: images/ is now ~14 MB (over the historical 10 MB Netlify-Drop guardrail; not a blocker for
  git-connected deploys + lazy-loaded images, but worth a compression pass later).
- Rebuilt previews.
- **DEPLOYED to production 2026-07-14** on Gohar's green light (Option A: ship now, add the 2
  remaining images later). Fast-forwarded `main` e3d2f3c → e303725; Netlify auto-published.
  Verified live at armenianeventsla.com: 37 events, "This Month" section, and all 4 new posters +
  logo favicon return HTTP 200. Armenian Open shows its gradient (poster 404 as expected).
- **Still to add in a follow-up deploy:** `armenian-open-2026.jpg` and the new hero banner.

---

## 2026-07-14 (cont.) — Automated the poster handoff (Cowork pushes via local git)

- Gohar wants the poster handoff automated; the cloud Code session physically cannot read the
  local drive, so the push must originate from the machine that has the files (Cowork).
- Updated `docs/WEEKLY-INGESTION-PROMPTS.md`: Part 1 now saves posters into the **local git
  clone** and **`git push`es an `ingest/<date>` branch** using the computer's existing git
  login (a plain push, not the GitHub connector Cowork lacks). Part 2 pulls that branch
  automatically. Documented the one-time check (confirm local `git push` is authenticated) and
  the fallback (run Claude Code locally). This removes the manual per-run file upload.
- For the current batch, the 5 posters are still only on Gohar's local drive (not on any branch),
  so they still need a one-time push/upload before this session can wire them in.

---

## 2026-07-14 (cont.) — Assembly re-run: calendar in sync, AUA Gala added (36 → 37)

- Ran the corrected Part 2 (Code) assembly check: fetched the repo (no `ingest` branch, no
  posters uploaded) and re-diffed the Google Calendar (14 upcoming events) against the site.
  Everything already matched **except** the **AUA 35th Anniversary Gala** (Nov 7), which was on
  the calendar but not the site.
- **Added AUA 35th Anniversary Gala** as a save-the-date (Community; no time/venue/link yet —
  the calendar entry has none; gradient card, no poster). Site now at **37 events**, fully in
  sync with the calendar. Removable on request if it was intentionally held.
- Rebuilt the dated preview + the artifact preview link.
- **Deploy:** none — awaiting green light (and still: 5 event posters + new banner).

---

## 2026-07-14 (cont.) — Corrected ingestion workflow (Cowork has no GitHub access)

- Discovered from Gohar's Cowork run: **the Cowork environment cannot reach the GitHub repo**
  (which is why the poster photos never arrived as an ingest branch). Rewrote
  `docs/WEEKLY-INGESTION-PROMPTS.md` to match reality:
  - **Cowork** does Instagram + Google Calendar + saves posters to a **local folder** (no GitHub,
    no website work). It reports the folder path and filenames.
  - **Google Calendar is the automatic data bridge**; **Gohar is the image bridge** — carries the
    poster files into the Code session (drag into chat, or upload to the working branch).
  - **Code (cloud)** does all repo + website work: reads the calendar, receives the posters,
    builds the site + dated preview, and waits for the green light.
  - Documented two ways to remove the one manual step later: authorize Cowork's GitHub access, or
    run Claude Code locally (a local session sees both local files and GitHub).

---

## 2026-07-14 (cont.) — Site features: "This Month" section, favicon, compact cards

- **New "This Month" section** on the homepage, between "Happening This Week" and the full
  "Calendar of Events." Shows every event in the **next 30 days** (`renderMonth()`), with a live
  count hint ("N events in the next 30 days"). Added a "This Month" nav-menu link and wired the
  section into the up/down scroll-nav.
- **Compact cards** for the "This Month" grid at Gohar's request — ~1/3 the footprint of the
  week cards (measured area ratio 0.29): more columns (min 185px vs 320px), tighter padding,
  smaller type, description hidden; 2-up on mobile. Same card component, so posters/badges/links
  all carry over. Note: this-week events also appear here (nested time windows) — say the word if
  you'd rather "This Month" start after this week to avoid the overlap.
- **Favicon added:** the site logo (`images/logo.png`) now serves as the browser-tab icon
  (`<link rel="icon">` + `apple-touch-icon`).
- **Deploy:** preview updated in place; production? **no — awaiting green light.**

---

## 2026-07-14 — First assembly run: 5 events added, GENÄTZ updated (31 → 36 events)

**Events added** (from the Armenian Events of LA Google Calendar, populated by the 2026-07-14
Cowork collection run):
- **Trivia Sunday @ MOMED — Serov Social Club** — Sun Jul 26, 5:30 PM, MOMED Atwater Village
  (Social; RSVP via SurveyMonkey).
- **Armenian Vinyl Night — MOMED × DiscoTchari** — Wed Jul 29, 7–10:30 PM, MOMED Atwater Village
  (Music; $25/$30 bar reservation, $5 dinner cover; tickets at atmomed.com — resolved from link-in-bio).
- **AGBU LA Choir "Bardez" Karaoke Night** — Fri Jul 31, 7 PM, AGBU Manoukian Cultural Center,
  Pasadena (Social; $50/person incl. tacos & churros; RSVP by DM → Instagram post link).
- **Armenian Open 2026 — Golf Tournament** — Sun Aug 16, DeBell Golf Course, Burbank (Sports;
  divisions $150–$170; registration link). Closes the gap flagged 2026-07-02.
- **Art After Dark — Armenian American Museum × 301 AD** — Sat Aug 29, 6:30 PM, The Vault,
  Glendale (Cultural; fundraiser; tickets at armenianamericanmuseum.org, reserve by Aug 22).

**Events updated:**
- **GENÄTZ Vol. III** — full details replaced the "Lineup TBA" placeholder: 7 PM at Parc 3030
  (Glassell Park), lineup (Hrag Beko, Zolo, Karagusi), vendors, tickets from $17.49; removed
  the incorrect FREE badge.

**Posters pending:** the 5 new events reference `images/trivia-sunday-momed.jpg`,
`armenian-vinyl-night.jpg`, `agbu-choir-karaoke.jpg`, `armenian-open-2026.jpg`,
`art-after-dark.jpg` — photos are on Gohar's local drive from the collection run (no ingest
branch was pushed); art-gradient fallbacks render until the JPGs land in `/images`.

**Deliberately NOT added:** AUA 35th Anniversary Gala (Nov 7) — on the calendar since February
with no details; treated as an intentional save-the-date pending Gohar's confirmation.

**Hye Notes #8 poster fixed:** the site was showing a *generated* purple placeholder
(`images/hye-notes-8.jpg`) instead of a real flyer. Replaced it with the actual Instagram
flyer already archived at `site-history/source-flyers/ig_hye-notes-8.jpg` (blue karaoke-night
art). Verified it renders in the preview.

**Banner:** Gohar asked to swap the hero banner for a newer one "saved in the images folder,"
but the repo contains only the current `images/banner.png` (no alternate) — the new banner is
presumably on Gohar's local drive and still needs to be provided/pushed before it can be swapped in.

**Deploy:** preview saved to `/deploy-previews/2026/07-July/2026-07-14_001_5-new-events-genatz-update.html`;
deployed to production? **no — awaiting green light** (plus the 5 remaining poster photos and the new banner).

---

## 2026-07-06 — Twice-weekly ingestion schedule (Cowork collect + Code assemble)

- Added **`docs/WEEKLY-INGESTION-PROMPTS.md`** (supersedes and removes `COWORK-INGEST-PROMPT.md`):
  - **Part 1 (Cowork, Mon & Fri 11:00 AM PT):** paste-in prompt that asks the desktop session to
    schedule itself, scrub Instagram likes since the last run, qualify events, **add/update the
    Google Calendar entries directly**, save each post's photo as the poster, and push posters +
    manifest to an `ingest/<date>` branch.
  - **Part 2 (Code, Mon & Fri ~12:00 PM PT):** assembly prompt that turns calendar data + ingest
    posters into website `EVENTS` entries, builds the dated preview, and **stops for the green
    light** before any `main`/Netlify deploy.
  - Documented schedule limits honestly: in-session cloud schedules are memory-only (lost on
    container restart/rewind) and expire after 7 days; the durable path is the paste-in prompt
    (or a future GitHub Actions cron).
- Note: the first version of this change (committed earlier today) was erased by a session
  checkpoint rollback and has been recreated with the updated Mon/Fri 11 AM schedule.
- **Still blocked:** session GitHub access is read-only (403 on push); write access needed before
  Part 2 can publish branches/previews.
- **Deploy:** none (docs only; no site change).

---

## 2026-07-02 — Event-ingestion runbook; calendar/site gap check; no scheduled runs

- Added **`docs/EVENT-INGESTION-RUNBOOK.md`**: the owner's standing step-by-step procedure for
  filling in the website from the Instagram likes feed (qualify → cross-check Google Calendar →
  add/update calendar → add event + original poster to site → dated preview → green light),
  including the free/multi-day labeling rules, the "card, not poster" rule for category/date,
  the "link in bio" resolution rule, and the verified cloud-sandbox division of labor
  (Instagram needs Gohar; Google Calendar + site edits are automatable).
- Confirmed **no scheduled/recurring runs** are active in the session (cron list empty).
- **Gap check (calendar 15 upcoming vs site 31 events):** *Armenian Open 2026 — Golf Tournament*
  (Aug 16, added to calendar 2026-07-01) is not yet on the website; *AUA 35th Anniversary Gala*
  (Nov 7) is on the calendar but not the site (confirm intent). July 12 Vartavar titles differ
  between site and calendar (same event).
- Added **`docs/COWORK-INGEST-PROMPT.md`**: a paste-in kickoff prompt for a Cowork session on
  Gohar's computer that collects the week's qualifying Instagram posts (photos + manifest.json)
  and pushes them to an `ingest/<date>` branch, which the cloud Code session then turns into
  calendar entries, site events, and a dated preview.
- **Deploy:** none (docs only; no site change).

---

## 2026-06-27 (cont.) — Reinforced no-deploy rule; repo-visibility decision pending

- Added a prominent bold callout at the top of `CLAUDE.md`'s guardrails: never push to `main`/production
  or deploy to Netlify without Gohar's explicit green light.
- **Repo visibility:** owner wants the repo **private**. Note for whoever does it: changing visibility is
  an access-control setting (done by the owner in GitHub Settings → Danger Zone). Caveat — on a free
  GitHub plan, a **private repo disables GitHub Pages**, which would break the rendered preview URLs
  (`armenianeventsla.github.io/calendar/...`). Netlify deploys keep working (the Netlify GitHub app
  retains access). If going private, use Netlify deploy previews, a paid GitHub plan for private Pages,
  or self-contained local preview files for review.

---

## 2026-06-27 (cont.) — Instagram fetch script, GitHub Pages previews, deploy-credit guard

- Added **`netlify.toml`** with an `ignore` rule: production deploys are skipped unless `index.html`
  or `images/` changed — so docs, previews, scripts, and history commits don't burn deploy credits.
- Confirmed `@armenianeventsla` is a **Professional (Creator/Business) account** → qualifies for the
  Instagram Graph API.
- Added **`scripts/fetch-instagram.mjs`** + `scripts/README.md`: a read-only Graph API script that
  pulls the account's own posts and downloads each post's **exact original poster image** (`media_url`)
  for use on the site. Added `.gitignore` for the pull output and tokens.
- Enabled **GitHub Pages** (`main`/root) so deploy previews render at
  `https://armenianeventsla.github.io/calendar/...` — reviewable on any device, no Netlify credits.
- New deploy-preview folder convention in use: `deploy-previews/<YYYY>/<MM-Month>/<date>_<NNN>_<label>.html`.

---

## 2026-06-27 (later) — GitHub migration complete, reconciliation & first git deploy

- **Migrated the whole operation to GitHub** (`github.com/armenianeventsla/calendar`, branch `main`)
  with a clean structure: `index.html`, `images/`, `docs/`, `deploy-previews/`, `site-history/`,
  `README.md`, and `CLAUDE.md` (permanent deploy guardrails).
- **Found and fixed a two-copy drift:** the live/canonical site was the `E:\Calendar` copy (28 events,
  with the World Cup series, Arevahike walk, real ticket links, SOLD OUT badge, nav logo); the
  separate `C:` copy (26 events) had the 3 newest events but an older base. **Reconciled** production
  `index.html` = E: (28) + 3 new events = **31 events**, using the real Hye Notes flyer.
- **Archived everything as a rolodex** in `site-history/` (versions v1–v5, oldest→newest) plus the raw
  Instagram flyer downloads in `site-history/source-flyers/`. Nothing preferred, nothing deleted.
- **Connected Netlify to GitHub**: `amazing-cranachan-4cc940` now *deploys from GitHub `main`* (was
  Netlify Drop). Publish dir = repo root, no build command.
- **Deployed and verified** the 31-event site live at armenianeventsla.com (all posters return HTTP 200;
  new events + World Cup series + SOLD OUT all present).
- **New deploy-preview structure**: `deploy-previews/<YYYY>/<MM-Month>/<date>_<NNN>_<label>.html`.
  First: `deploy-previews/2026/06-June/2026-06-27_001_updated-calendar-3-new-events.html`.
- **Added handoff docs** for a senior developer / Claude Code: `docs/DEVELOPER-HANDOFF.md` and
  `docs/INSTAGRAM-INGESTION.md` (Instagram Graph API vs. likes/browser, and the iPhone Remote-Control workflow).
- Connected the **Netlify MCP connector**. (A GitHub MCP isn't in Claude's registry; GitHub edits use the web/API.)

> Reminder going forward: the **GitHub repo is the single source of truth.** Local drive copies are scratch.

---

## 2026-06-27 — New events + GitHub migration

**Events added** (to both the Google Calendar and `index.html`):

| Event | Date | Category | Link |
|---|---|---|---|
| Ejanish Summer Series — Moving the Needle With Embroidery | Wed Jul 1, 6:30 PM | Cultural (Free) | Instagram (DaBiO5cEs4P) |
| Mary Basmadjian — Stand-Up at Flappers Burbank | Thu Jul 2, 7:30 PM (doors 6:30) | Community | Instagram (DaBGc51p4zg) |
| Hye Notes #8 — Karaoke Social Mixer | Fri Jul 24, 7:00 PM | Social (Free) | Partiful RSVP |

**Other changes:**
- Added poster images for all three new events, plus a new poster for **APS Annual Beach Day**
  (it previously used only the gradient fallback). Files: `images/ejanish.jpg`,
  `images/mary-basmadjian.jpg`, `images/hye-notes-8.jpg`, `images/aps-beach-day.jpg`.
- Built local preview files for review without spending a deploy:
  `preview.html` (full site, images embedded) and `new-events-mockup.html` (focused card view).
- Started migrating the whole operation to GitHub for easier collaborative editing and
  documented, dated deploy previews.

**Reviewed Instagram likes — intentionally skipped** (not qualifying):
viral lemonade reel; Downtown Burbank Cultural Market posts (already listed / past anniversary);
a DJ birthday recap; Paul Karmiryan & Academy news articles; a Washington DC rooftop social;
a Simi Valley podcast recap; a London Komitas film screening; Navasartian sub-posts (festival
already on the calendar); Armenian speed-dating posts (excluded category); and sports-result news.

**Known limitation:** the original Instagram flyer images could not be saved into `/images`
automatically in this environment, so the four posters above were **generated** in the site's
style from each event's real details (title, date, time, venue). To use the original flyer art,
drop a JPG into `/images` with the same filename and it overrides the generated one.

---

## Earlier work (summary from prior sessions)

The site already contained a full calendar of ~23–28 events with posters, a hero section, a
category/date filter, "Happening This Week" cards, a details modal, a "Partner with us" sponsor
section, and social links. Prior sessions also:
- Added the full 5-date World Cup watch-party series and other events (GENÄTZ, Echoes, etc.).
- Upgraded several events from Instagram links to real ticket/RSVP links (Eventbrite, Posh,
  Partiful, venue sites) by reading the link in each account's Instagram bio.
- Marked the Navasartian Victory Ball as **SOLD OUT**.
- Consolidated everything into `E:\Calendar` as the single source of truth.

> Note: this summary is reconstructed from available logs and may not be exhaustive. From
> 2026-06-27 onward, every change is recorded here with a dated preview snapshot.

---

## Template for future entries

```
## YYYY-MM-DD — <short title>
**Events added/changed:** ...
**Other changes:** ...
**Deploy:** preview saved to /deploy-previews/YYYY-MM-DD/ ; deployed to production? (yes/no)
```
