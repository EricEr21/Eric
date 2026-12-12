# PRD — Law Applicant Portfolio (Single-Page, One-Day Build)

**Version** 1.0
**Owner** Applicant (content) / Builder (design + front-end)
**Build budget** 1 working day (≈ 9 hours)
**Deliverable** One public URL, static single-page site
**Status** Repositioned to interests-first; all three project cards use the same passion narrative (origin → became → gave), and all three are now written. One gated asset (Chair Guide PDF) remains. Build ready.

---

## 1. Objective

### 1.1 Problem

The applicant's raw record is strong and consistent across several activities — 16 MUN conferences (10 awards, 6 committees chaired, a conference he now leads), two debate titles, and two John Locke awards. The risk is not a thin profile; it is a strong profile that could be read as one-dimensional. Model United Nations is one strand, not the whole identity: debate and writing are separate activities, and the site must leave room for more (languages, hobbies, other commitments).

The site must present *a person with evidence*, not *a list of MUN achievements*.

### 1.2 Goal

Within **15 seconds** of landing, a reader should be able to state, unprompted, one claim about this applicant:

> **This person wants to understand how the world works — its ideas, its institutions, its conflicts — and pursues it actively.**

Within **90 seconds**, the reader should be able to verify that claim through the concrete interests named in About and through the three strands — Model UN, debate, writing.

### 1.3 Memory targets

The three requested keywords must be *demonstrated*, never *asserted*. The word "passionate", "organized", "rigorous" must not appear as self-description anywhere on the site.

| Target impression | How the site proves it (not claims it) |
|---|---|
| 组织能力强 Strong organizer | Model UN is the clearest evidence — rose from logistics (2025) to Secretary-General (2027), chaired 6 committees, ran out-of-city delegations — but it is presented as one strand among several, never as the whole page |
| 逻辑严谨 Rigorous reasoning | The site's own structure is the argument: an indexed 19-entry record with tabular-nums alignment; two John Locke awards with an argument map |
| 热爱兴趣 Genuine interest | Leads with curiosity, not trophies: philosophy, geopolitics, institutions, football, fiction — each backed by a concrete habit (books read, news followed, a club played for) |

### 1.4 Success criteria (definition of done)

1. Thesis is readable above the fold at 1440×900 and 360×640 without scrolling.
2. Exactly 7 homepage sections, exactly 3 case studies. No additional pages.
3. Every factual claim is backed by a linked artifact, a photo, or a certificate. Zero invented numbers.
4. Each case is reachable within one nav click and one screen of scrolling.
5. No horizontal scroll from 360px to 1920px; Lighthouse Performance and Accessibility both ≥ 90.
6. Live public URL, Open Graph card renders correctly when pasted into an email or chat.
7. A printable version (Ctrl+P) is legible and self-contained.

### 1.5 Non-goals

Not a personal blog. Not a CV. Not a design showcase. Not a replacement for the Common App / UCAS materials — it is a **linkable evidence repository** for readers who want proof.

---

## 2. Audience

### 2.1 Primary — Admissions officer (first read)

- Reads 40–80 applications per week; average first pass on a link: **under 60 seconds**.
- Skimming pattern: headline → subhead → numbers → images → back out.
- Cares about: is this verifiable, is this specific, is this the applicant's own work.
- Failure modes to design against: unclear what the site is for; too much text before the point; unverifiable superlatives.

### 2.2 Secondary — Faculty reader / interview assessor

- Will read the writing section closely and may open the handbook PDF.
- Cares about: quality of argument, whether the applicant can describe their own method.
- Needs: the argument map, the abstract, and a downloadable excerpt — not the full submitted essay.

### 2.3 Tertiary — Peers and conference partners

- Arrive from a link in an email or a conference site.
- Need: name, role, dates, contact.

### 2.4 Reading context assumptions

Desktop first (laptop, 1440×900), mobile second (phone, 360×640, on a commute). Possibly printed. Possibly read with sound off, in a browser tab among 12 others. Assume **no patience and no prior context**.

---

## 3. Content

### 3.1 Institutional record — BRITMUN

| Edition | Year | Committees | Schools | Delegates | Reach |
|---|---|---|---|---|---|
| I | 2025 · 13–14 April | 7 | 6 | ≈110 registered; **≈80 attended** | Beijing |
| II | 2026 · 13–14 March | 8 | 8 | ≈150 | + Xi'an (outside Beijing) |
| III | 2027, in preparation | 8 planned | 7 confirmed · **70+ invitations extended** | — | + Tokyo (confirmed) |

**The sentence that may be written once, in Case 01, and nowhere else:**

> *"110 delegates registered for the first edition. A sandstorm forced the education bureau to close the school that weekend. The Secretariat decided together to reschedule rather than cancel — to 13–14 April 2025 — and 80 delegates attended."*

Do not split this into separate claims, do not round 80 up, do not write "over 100 delegates", do not write "I decided" (it was a joint Secretariat decision), and do not use the rescheduled date as the edition's original date.

**Growth framing:** committees 7 → 8; attendance ≈80 → ≈150; reach Beijing → Xi'an → Tokyo. Edition III is *not* larger than II — 7 schools are confirmed against 70+ invitations sent. Present III as outreach and international reach, never as size. Lead with confirmed schools; mention invitations second, in the same sentence, so neither number is read alone.

**Two hard rules:**
- The 2025 figure has two values (≈110 registered, ≈80 attended). Never mix them in one sentence. Never claim 110 attended.
- Edition I was disrupted, not cancelled. That distinction is the strongest single fact in the portfolio and must be stated plainly, without drama.

### 3.2 MUN record — the three acts

This is the **Model UN record only**, read as three acts, never as a flat list. Totals (16 conferences · 10 awards · 6 chaired) are MUN-only, computed from this table, and shown inside the Model UN card as its metric — never narrated as a sentence. Debate (Global Campus) is excluded: it is a separate activity and lives in its own card (§03).

**Act I — Argue (delegate, 2024–2026):**

| Year | Conference | Award | Committee |
|---|---|---|---|
| 2024 | SISMUN | Honorable Mention | GA1 |
| 2024 | BEIMUN Jr. II | Most Passionate Delegate | GA1 |
| 2024 | WYMUN | Honorable Mention | HRC |
| 2025 | DIMUN XV | Best Delegate | ECOSOC |
| 2025 | BRITMUN 2025 | Most Outstanding Delegate | SC |
| 2025 | CANMUN IV | Outstanding Delegate | UNDC |
| 2025 | BEIMUN Jr. III | Best Delegate | SC |
| 2026 | TIANMUN XIII | Most Improved Delegate | DA |
| 2026 | WYMUN II | Honorable Mention | ECOSOC |
| 2026 | CISSMUN XV | Honorable Mention | UNICEF |

**Act II — Enforce (chair, 2026):**

| Year | Conference | Role | Committee |
|---|---|---|---|
| 2026 | BRITMUN II | Deputy Secretary-General + President | GA1 |
| 2026 | BCISMUN III | President | HRC |
| 2026 | CANMUN V | Deputy President | GA |
| 2026 | BEIMUN Jr. IV | Deputy President | SC |
| 2026 | SEOMUN XXIX | Deputy Assistant President | UNOOSA |
| 2026 | WYMUN III | President | GA2 |

**Act III — Write (Secretariat, 2025–2027):**

| Year | Conference | Role |
|---|---|---|
| 2025 | BRITMUN 2025 | Logistics support (also competed as delegate — Act I) |
| 2026 | BRITMUN II | Deputy Secretary-General |
| 2027 | BRITMUN 2027 | Secretary-General |

**Confirmed future:** BEIMUN XXXIV (Deputy President, GA1) · DIMUN XVII (President, ECOSOC) · BRITMUN 2027 (Secretary-General). Rendered muted with a "confirmed" tag.

**Debate — separate card (not part of this record):**

| Year | Event | Result | Role |
|---|---|---|---|
| 2025 | Global Campus Week 1 Debate | Second Place | Prime Minister |
| 2026 | Global Campus Week 2 Debate | First Place | Leader of Opposition |

Entered through Model UN experience, but it is British Parliamentary debate — a different activity. Rendered in its own card (§03), never mixed into the MUN record or its totals.

**Award tiering rule:** lead with Best Delegate / Most Outstanding / Outstanding. "Most Passionate" and "Most Improved" are soft awards; they never appear alone, never in the hero, and never open Act I — they live only inside the full record.

**Reconciliation — resolved:**

- BRITMUN 2025: delegate + logistics support under the then-Secretary-General. Not founder, not Secretary-General that year.
- SISMUN: 2024 (year corrected from 2025), Shenzhen.
- TIANMUN: Tianjin (out of Beijing); CANMUN: Beijing.
- FOBISIAMUN: helped prepare (taught delegates, planned logistics); did not attend.

**Sandstorm chain (resolved):** a sandstorm forced the education bureau to close the school that weekend; the Secretariat — including him — decided together to reschedule rather than cancel. He is credited as a co-decision-maker, never as the sole decider. The 2026–2027 growth (committees 7 → 8, schools 6 → 8, delegates ≈80 → ≈150, reach Beijing → Xi'an → Tokyo) is his: the outside-school outreach (Xi'an, Tokyo) was found by him and the expansion was his initiative.

**Framing rules:**
- The record renders once, inside the Model UN card (§03), grouped by act and filterable by role — never as a flat case block.
- Expand acronyms only where verified; never guess an expansion.
- Do not narrate totals ("I won 10 awards"). The totals sit in the Hero blocks and speak for themselves.

**Narrative anchor for Case 02:** November 2026. He chaired at SEOMUN in Seoul (13–15 Nov) while, four days later, the club's delegation to FOBISIAMUN in Shanghai (19–21 Nov) ran without him — he had taught the delegates and planned the logistics in advance. The proof is that a delegation he did not attend went off successfully; the constraint was that he could not be in two places.

### 3.3 Essay record — John Locke

| Entry | Question | Result | Subject |
|---|---|---|---|
| Earlier (less experienced) | "Since 1920, twenty-one presidents and prime ministers from nine countries have been graduates of Philosophy, Politics & Economics (PPE) at Oxford. Would it have been better if they have studied history?" | **Commendation** | PPE / history |
| Later (more experienced) | "Should vaccination be mandatory in a public health emergency?" | **High Commendation** | Public policy / public-health law |

**Arc to express:** progression in both experience and subject. The second essay is the legally loaded one — state coercion, individual liberty, proportionality, legitimacy of emergency powers. Foreground it in the Writing card (§03 Projects); use the first to show range and to date the trajectory.

**Wording rule:** name the awards precisely — "Commendation" and "High Commendation". Do not downgrade to "shortlisted" (weaker) and do not upgrade to "winner".

### 3.4 Resolved facts, remaining gaps, and one publication gate

**Resolved**
- Host institution: **The British School of Beijing, Shunyi**. Publishable as plain text.
- BRITMUN I rescheduled date: **13–14 April 2025**; ≈80 is attendance at the rescheduled edition.
- BRITMUN II date: **13–14 March 2026**.
- Edition III, Tokyo schools: **confirmed**.
- Contact address: **eric09xiao@gmail.com**, final.
- Chair Guide: cleared for publication, but **gated** (below).
- Sandstorm chain: the education bureau closed the school that weekend after the sandstorm; the Secretariat (including him) decided jointly to reschedule.
- Growth attribution: the Xi'an/Tokyo outreach and the 2026–2027 expansion were his.
- MUN narrative: got in through a friend (already interested in politics/government but afraid of public speaking); MUN gave confidence in public speaking, research and critical-thinking skills, and understanding of politics and country stances.
- Debate narrative: a teacher suggested it, and he wanted to broaden his horizons; gained impromptu and persuasive skills, building on MUN.
- Writing narrative: intrigued by the John Locke essay questions online and researched them; broadened his horizons and learned to research and cite sources.

**Personal profile (interests-first, locked)**
- Languages: Mandarin (first) · English C2 (Edexcel IGCSE predicted 9, English Scholar) · French B1 (IGCSE course + self-initiated external courses).
- Outside class: club football (Club Football FC, full-back/winger; lunchtime games with friends) — an important part of his life, a way to relieve stress; reading fiction.
- Reading now (first philosophy): Sophie's World, L'Étranger, Thus Spoke Zarathustra.
- News followed: The Economist "The World in Brief", AP News. Also writes a weekly article for the school newspaper, The Watcher, reporting on and analyzing the week's biggest events.
- Named interests: philosophy, geopolitics / international affairs, how institutions work.
- Year 10, confirmed. These three interests map onto the three strands — ideas → Writing, institutions → Model UN, conflicts → Debate/geopolitics.

**Still missing**

| ID | Missing | Fallback |
|---|---|---|
| `[U-1]` | Original pre-sandstorm date of Edition I | Never mentioned; §3.1's sentence needs only the rescheduled date |

**Publication gate — Chair Guide.** Approved, but must not appear until the site structure is final. Implementation: one constant `PUBLISH_CHAIR_GUIDE = false` in `main.js` hides the PDF card and its download link; the five-rule HTML excerpt ships on day one regardless. Flip to `true` after the final structural review, then redeploy. The PDF URL must not be hardcoded in markup, or the gate is decorative.

**Rule:** if a number cannot be sourced, the number does not ship. A missing metric is acceptable; a wrong one is fatal.

### 3.5 Content inventory (what ships)

| Asset | Used in | Required treatment |
|---|---|---|
| Conference photos (≈ 6–10) | Model UN card (Case A 2, Case B 2) | WebP, ≤ 200KB, 3:2 crop, mono caption with edition + city, alt text written by applicant |
| Chair Guide (PDF) | Model UN card — Case A | Gated per §3.4: the five-rule HTML excerpt always ships; the PDF card renders only when `PUBLISH_CHAIR_GUIDE = true`. Redact names, budgets, internal notes. |
| Edition comparison table (from §3.1) | Model UN card — Case A | Rendered as HTML table, not an image; keeps numbers selectable and printable |
| John Locke certificate images (both awards) | Writing card | Cropped to the award block only; no address or candidate ID visible |
| BRITMUN conference website link | Model UN card — Case A | Outbound link, `rel="noopener"`, opens new tab |
| External conference photos | Model UN card — Case B | Grouped by city; the Seoul/Shanghai pair must sit side by side with their dates |
| Argument map (new, 30 min to draw) | Writing card | Simple SVG: claim → 3 supports → counter → rebuttal; one map for the vaccination essay only |

### 3.6 Copy rules

1. **No adjectives about oneself.** Replace "passionate", "dedicated", "strong leadership" with a decision that was made and its consequence.
2. **Numbers only when sourced.** Times, counts, cities, award levels.
3. **One claim per screen.** Each section opens with a sentence a reader could repeat.
4. **Active voice, first person, past tense** for what happened; present tense for what is being studied.
5. **Word budget:** §01 Hero ≤ 40 words of body copy; §02 About ≤ 180 words; each Model UN case ≤ 300 words; Debate and Writing cards ≤ 80 words each. Total page copy ≈ 1,200 words.
6. **No legal claims.** The applicant has no moot court, clinic, or law-firm experience. Do not imply otherwise. The site's legal relevance is *institutional design and procedural fairness*, nothing more.

### 3.7 Section-by-section content spec

**§01 Hero — interests first, awards demoted**
- Name: **Eric** (first name only, everywhere). Title (h1): *"Hi, I'm Eric."* (no illustration next to it).
- Subtitle (lead — the thesis): *"I want to understand how the world works — its ideas, its institutions, its conflicts."*
- Background: a full-bleed **photo collage** (all 33 photos — photo-1…photo-10 + collage-1…collage-23 — in an interleaved order so similar photos are spaced apart, 4 columns on desktop / 2 on mobile) under a dark gradient overlay; hero text is cream for contrast.
- No activity line, no role/location/age line, no languages line, no interests line, no award numbers in the hero. The three activities live in the project cards.

**§02 About — who I am (curiosity, not trophies)**
- Bio: Year 10, Beijing, applying for law; interested in how the world works — ideas, institutions, conflicts.
- Interests render as **three static sections** (no dropdowns) — a name + one-line teaser heading, with the detail always visible:
  - Literature — intro line "Reading has been an integral part of my life. These books below changed my perspectives and how I thought of the world."; a realistic wood bookshelf of nine books (Sophie's World, L'Étranger, Thus Spoke Zarathustra, The Three-Body Problem Trilogy, Lord of the Flies, The Hobbit, The Boy in the Striped Pajamas, A Long Walk to Water, Macbeth), each spine showing only the title (no author); hovering a book lifts it out and shows a one-line "what it changed for me" in a popup above the book. Books flex to fill the full shelf width with no empty gaps.
  - Geopolitics / institutions — a newspaper-themed block ("The World This Week · a weekly world-news column by Eric Xiao"), with the intro "I follow the news most days — The Economist's 'The World in Brief' and AP News"; four dated excerpts (Edition 044 · 9 March 2025, 047 · 6 April 2025, 060 · 6 July 2025, 078 · 9 November 2025 — dates inferred from the events), laid out in two newspaper columns; carries a "Read all my articles ↗" hyperlink (URL to be supplied).
  - Football — the applicant's soccer-ball image (ball.webp, transparent background) with five large arrow zones around it, each arrow pointing toward the ball; hovering a zone reveals: How it started (started at 8 with friends at school, joined a club in Hong Kong), How I play (Club Football FC), What it changed in me (an important part of my life, relieves stress), What I've learned (teamwork, never giving up), Where I'm going (varsity when old enough, keeping his love for the game). No teaser, no text below the image.
- No Languages or Outside-class side blocks (removed).

**§03 Projects — three expandable cards**

Each card renders collapsed (title + one-line subtitle + one metric) and expands on click; accordion, one open at a time, keyboard-accessible (`aria-expanded`).

The three narratives form one cumulative arc: Model UN gives confidence and research; Debate builds impromptu and persuasion on top; Writing turns that research into written, cited argument. Each "What it gave me" ends by pointing at the next, so the three read as one progression rather than three parallel awards.

- **Card 1 — Model United Nations** · subtitle "four years, delegate → chair → Secretary-General" · metric `16 conferences · 6 chaired`. Expanded: a passion narrative in three moves — *How I got into it* (origin), *What it became* (a four-row vertical timeline styled as a gavel: the vertical line is the wooden handle, with a wooden gavel head at the top (cylindrical barrel, rounded knobs, and a gold band around the middle); nodes are 2024 Delegate — first conferences and first out-of-city trip (SISMUN, Shenzhen) · 2025 Delegate + logistics · 2026 Deputy Secretary-General + chair · 2027 Secretary-General, each with a short description), *What it gave me* (how it opened his worldview) — followed by the 19-entry record (filter Delegate / Chair / Secretariat). No case-study blocks; the sandstorm and other event details are de-emphasized.
- **Card 2 — Debate** · subtitle "British Parliamentary, came through Model UN" · metric `2 titles`. Expanded: the same three-move narrative — *How I got into it* (through Model UN), *What it became* (two debates in one academic year — second place, then first place), *What it gave me*.
- **Card 3 — Writing** · subtitle "two John Locke essay competition entries" · metric `Commendation · High Commendation`. Expanded: the same three-move narrative, with the two full essay questions kept verbatim inside *What it became*; certificates, abstracts, argument map. Each essay carries a "Read the essay ↗" hyperlink (target URL to be supplied by the applicant).

Each card carries a **"Photos & certificates"** block of hyperlinks (URLs supplied later): Model UN — "Photos ↗" (opens the Gallery overlay) + "View all certificates ↗", placed *before* the record; Debate — "View certificates ↗" only (no Photos link); Writing — 2 certificate slots (Commendation, High Commendation), no photo. The two John Locke "Read the essay ↗" links also await their URLs.

**§04 Currently — right now**
- A short list of what he's doing now, with an accent dot per item: Preparing for BRITMUN 2027 · Writing The Watcher on weekends · Playing football during lunch and twice a week at his club · Preparing for IGCSE mocks.

**§05 Map — places I've been**
- A real world map (Leaflet + OpenStreetMap tiles, desaturated with a CSS filter to match the palette) with 19 city markers at their correct geographic coordinates: Beijing, Tianjin, Sanya, Tokyo, Seoul, Jiangyin, Guilin, Harbin, Chongqing, Chengdu, Los Angeles, Singapore, Hong Kong, Macau, Guizhou, Changbaishan, Xi'an, Shenzhen, Shanghai.
- No connecting lines. Hovering a marker shows the city name plus a picture placeholder ("Photo — to add"). The map is interactive (pan/zoom, scroll-wheel zoom disabled); world wrapping is disabled (`noWrap` + `minZoom: 2` + world `maxBounds`) so continents never repeat.

**§06 Gallery overlay — photos**
- A fixed full-screen overlay (`#gallery`, hidden by default) with a close button and a "Gallery" heading (no "Photos" title); opens only when the "Photos ↗" link is clicked, and locks body scroll while open.
- One flat grid of 10 photos (photo-1.jpg … photo-10.jpg), 3:2 crop with object-fit cover. No subcategories.
- Only the Model UN card carries a "Photos ↗" link (opens the overlay). The Debate card has no Photos link. The overlay is not reachable by normal scrolling.

**§07 Contact**
- Eric · `eric09xiao@gmail.com` · The British School of Beijing, Shunyi · Beijing. School name text only; no crest, no conference logo without written permission.

**Extensibility rule:** a new activity becomes a 4th card in §04 (or a new section before Contact). The About interests list gains a dropdown (with a photo slot); the hero interests line gains a term.

---

## 4. Information Architecture

### 4.1 Structure

Single page, linear scroll, sticky top nav with anchor links. No subpages. No modal-only content except image lightbox and PDF preview.

```
/  (index.html)
├── §01  Hero            #top
├── §02  About           #about      (interests as static sections)
├── §03  Projects        #projects   (3 expandable cards: Model UN / Debate / Writing)
├── §04  Currently       #currently  (what he's doing right now)
├── §05  Map             #map        (places visited: Leaflet world map with city markers)
└── §06  Contact         #contact
        + Gallery overlay (#gallery) — fixed full-screen, opened ONLY via the "Photos ↗" links, not in the scroll flow
```

### 4.2 Rules

- **Six sections, three project cards.** Model UN, Debate, and Writing are the three cards inside §03 Projects. They carry equal weight at the card level (title + one-line + one metric), while the Model UN card is honestly the deepest when expanded.
- **MUN is one card of three.** No strand narrates the whole page; the hero names no awards.
- Nav labels stay constant and short: `About · Projects · Currently · Map · Contact`. Section numbers `§01–§06` are decorative and always scrolled to their anchor. The Gallery is an overlay, reachable only from the Photos links, so it has no nav entry.
- Depth is **1**: every piece of evidence is at most one click from the card or section that supports it.
- The reader's path is not enforced; every section must stand alone if screenshotted.

### 4.3 Narrative, not case study

All three cards use the same three-move narrative: `HOW I GOT INTO IT` → `WHAT IT BECAME` → `WHAT IT GAVE ME`. The Model UN card ends with the record. Debate and Writing fold their entries (or full essay questions) into *What it became*. Event details (the sandstorm, individual logistics calls) are de-emphasized. The former five-block case template (SITUATION / ROLE / DECISION / OUTCOME / EVIDENCE) is retired.

### 4.4 Navigation behavior

- Sticky bar 56px, appears after hero, hides on scroll-down, shows on scroll-up.
- Active section tracked by IntersectionObserver; current item marked with a dot, not a background fill.
- Mobile: nav collapses to a single `§` button opening a 3-item list; anchor jumps close it.
- Skip link as first focusable element.

---

## 5. Visual Design

### 5.0 Selected direction — "Case File + Docket" (A+B)

Decision (chosen by applicant): A's case-file aesthetic + B's index discipline. Base = A; the four items below are the only B borrows.

- **Base = A (case file):** serif body, hairline rules, asymmetric marginalia, paper/ink/oxblood palette, 18px/1.65 body, 120px/72px section rhythm.
- **Borrowed from B (docket):**
  1. A left index rail (≈120px, inside columns 1–3) in the Model UN card's record, holding per-entry numbers 01–19, so every record line is citeable.
  2. `font-variant-numeric: tabular-nums` on all numbers; right-aligned numeric columns in tables.
  3. Hero fact-block count-up (600ms, `cubic-bezier(.2,.7,.2,1)`, once).
  4. Record filter row transition (120ms opacity + translateY 4px).
- **Kept from A (not B):** a serif for body/display (not Public Sans); oxblood `#7A1F2B` is the only accent (B's cinnabar `#C73E1D` and cool `#2E3A48` are dropped); A's grid and spacing.
- **Fonts:** Fraunces (500/600/700/800) + IBM Plex Mono (400/500). Two families. Mono weight 500 allowed for the index rail only. Fraunces replaces Source Serif 4 — thicker, per the applicant's request.
- **Palette:** unchanged from §5.3. Oxblood carries both "link" and "data highlight" duties.
- **Motion (exactly 3):** ① reveal (opacity 0→1 + translateY 8px, 180ms ease-out, 60ms stagger, once) site-wide; ② Hero count-up (600ms, once); ③ Record filter row transition (120ms). Link underline is a hover state, not a motion class.
- **Consistency rule:** the Model UN card's record does not get a second grid — it uses A's 12-column grid and only adds the 120px index rail inside columns 1–3; the rest of the strand reads like any other section.
- **Mobile:** single column; index rail collapses to an inline `№01` prefix; tables stack to key/value; count-up disabled (final values shown); filter becomes a horizontal chip row.

### 5.1 Concept

**Legal document, not landing page.** The page should feel like a well-set case file: serif body text, numbered sections, hairline rules, marginal labels, generous white space. The aesthetic argument is that the applicant respects the reader's attention.

### 5.2 Typography

| Role | Face | Size / spec |
|---|---|---|
| Display (hero thesis) | Fraunces, 800 | `clamp(34px, 5.6vw, 72px)`, line-height 1.06, tracking −0.015em |
| Section title | Fraunces, 700 | 40px / 1.12 |
| Case block heading / entry title | Fraunces, 600 | 24px |
| Body | Fraunces, 500 | 18px / 1.6 |
| Label / meta / numbers | IBM Plex Mono, 400/500 | 11px, uppercase, letter-spacing 0.12em |
| Caption | IBM Plex Mono, 400 | 11px, sentence case, muted |

Loaded via Google Fonts with `preconnect` and `font-display: swap`. Two families only. Fraunces replaces Source Serif 4 — thicker and warmer, with optical sizing; body weight raised to 500 and display to 800 for more presence.

### 5.3 Color

| Token | Hex | Use |
|---|---|---|
| `--paper` | `#FBFAF7` | Page background |
| `--ink` | `#15171A` | Body text |
| `--muted` | `#6B6862` | Captions, labels, secondary meta |
| `--rule` | `#DAD5CA` | Hairlines, dividers, table borders |
| `--accent` | `#7A1F2B` | Oxblood: links, current-section dot, award marks only |

Accent is used **at most 12 times on the whole page**. No gradients. No pure black. No pure white.

### 5.4 Layout

- 12-column grid, 24px gutter, max width 1180px, page margin 5vw.
- Asymmetry is required: body copy occupies columns 1–8; labels, captions, and small artifacts occupy columns 9–12 as marginalia.
- Section rhythm: 120px vertical padding desktop / 72px mobile; each section opens with `§NN` + title + 1px rule.
- Imagery: uniform 3:2 crop, 90% saturation, no drop shadows, no rounded corners, caption below in mono.

### 5.5 Motion

- Final motion set is the three classes in §5.0 (reveal, Hero count-up, Record filter transition). The single-effect rule below is the base; count-up and the filter transition are the only additions.
- Single effect: opacity 0→1 with translateY 8px, 180ms, ease-out, staggered 60ms, triggered once per element.
- Nothing else moves. No parallax, no scroll hijack, no hover scale on images.
- `prefers-reduced-motion: reduce` disables all transitions.

### 5.6 Anti-patterns (explicitly banned)

Purple gradients, glassmorphism, large-radius cards, icon grids, auto-rotating carousels, hero video, skill bars, "download my CV" as the primary CTA, typing animations.

### 5.7 Accessibility

WCAG 2.1 AA: ink on paper ≈ 15:1; muted on paper ≥ 4.6:1 verified; visible focus rings (2px accent offset 2px); semantic landmarks (`header/nav/main/section/footer`); one `h1`; alt text on every photo; keyboard-operable nav and lightbox; PDF links state file type and size.

---

## 6. Scope: Must / Should / Won't

### Must (day-one, no exceptions)

| # | Requirement | Why |
|---|---|---|
| M1 | 4 sections and 3 project cards (Model UN, Debate, Writing) as specified in §4.1; a new activity becomes a 4th card or a new section before Contact | MUN is one card of three, not the whole page; the structure stays extensible |
| M2 | The Model UN card is a passion narrative (origin → arc → impact) plus the indexed record, not a case study | The reader meets a person, not a logbook |
| M3 | Hero thesis legible above the fold at 1440×900 and 360×640 | First 15 seconds decide the read |
| M4 | Zero unsourced numbers; `[U]` items rendered per fallback | Credibility is the product |
| M5 | Chair Guide evidence: five-rule HTML excerpt always visible; PDF card hidden behind `PUBLISH_CHAIR_GUIDE = false` | Applicant gates publication; the page must be complete without the PDF |
| M6 | John Locke certificate image + argument map | Backs the strongest credential visually |
| M7 | Photos WebP ≤ 200KB, lazy-loaded, with captions | Performance on mobile |
| M8 | Sticky anchor nav with active state; skip link | Orientation in a long page |
| M9 | Responsive 360–1920px, no horizontal scroll | Admissions officers read on phones |
| M10 | Open Graph + favicon + meta description | The link will be shared, not typed |
| M11 | Print stylesheet: white background, visible URLs, no nav | Readers print |
| M12 | Deployed to a public HTTPS URL | Unlinked work does not exist |
| M13 | Model UN record (19 entries) renders grouped by act inside the Model UN card, filterable by Delegate / Chair / Secretariat; never as a flat block and never as a narrated total | A flat list reads as padding; the arc is the argument |
| M14 | Global Campus debates render as a separate Debate card, never inside the Model UN record | Debate is a different activity; mixing it over-weights MUN |

### Should (only if time remains)

| # | Requirement | Why |
|---|---|---|
| S1 | Record filter (All / Delegate / Chair / Secretariat) | Lets a reader isolate one act; no Writing filter until dated John Locke entries exist |
| S2 | Image lightbox with keyboard support | Better photo inspection |
| S3 | 300-word excerpt of one John Locke essay, folded | Depth without copyright exposure |
| S4 | "Evidence" links open with visible file size/type | Reader trust |
| S5 | Anchor-aware page title updates on scroll | Shareable deep links |
| S6 | Self-hosted font subset instead of Google Fonts | Privacy and speed |

### Won't (out of scope, this version)

| # | Excluded | Reason |
|---|---|---|
| W1 | CMS, backend, database, login | Static site; content changes are edits |
| W2 | Chinese/English toggle | One language, one voice; doubles copy time |
| W3 | Full John Locke essays published | Submission integrity and copyright risk |
| W4 | Contact form with server handling | `mailto:` only; no data collection |
| W5 | Analytics or tracking scripts | Applicant privacy; no third-party requests |
| W6 | Blog, notes, reading list | Scope creep; belongs to a later version |
| W7 | Dark mode | Doubles visual QA on a one-day budget |
| W8 | Any claim of legal practice, moot court, internship, or clinic | Applicant has none; must not be implied |
| W9 | Motion library, 3D, WebGL, scroll-jacking | Contradicts the document aesthetic |
| W10 | A second MUN-only page, or a flat 16-row MUN block on the homepage | MUN is one strand, not the site |

---

## 7. Technical Constraints

- **Stack:** `index.html` + `styles.css` + `main.js`. Three files maximum. No framework, no build step, no npm.
- **JS budget:** ≤ 150 lines, vanilla. Only: nav show/hide, active-section tracking, record filter (S1), lightbox (S2).
- **Images:** pre-cropped offline to 3:2, WebP, ≤ 200KB each, `loading="lazy"`, explicit `width`/`height` to prevent layout shift.
- **Fonts:** two families — Fraunces 500/600/700/800 + IBM Plex Mono 400/500.
- **Deploy:** Netlify Drop or GitHub Pages. Custom domain optional, not required.
- **Targets:** LCP < 2.5s on simulated 4G; total page weight < 2.5MB; Lighthouse Perf/A11y ≥ 90.
- **Browser support:** last two versions of Chrome, Safari, Firefox, Edge; no IE.

---

## 8. Build Plan (one day)

| Window | Work | Output |
|---|---|---|
| 0:00–1:00 | Asset audit: pick 8 photos, crop, compress; export both certificates; check images for identifiable minors | `/assets` folder, final image set |
| 1:00–2:30 | Write all 7 sections + 3 cases from the locked facts in §3; resolve `[U-1]` or accept the fallback | Copy deck, ~1,300 words |
| 2:30–3:00 | Draw argument map SVG (vaccination essay) | `map.svg` |
| 3:00–5:00 | HTML skeleton + typography + grid + section rhythm | Readable page, unstyled images |
| 5:00–6:30 | Cases, evidence cards (excerpt now, PDF card behind flag), photos | Complete content |
| 6:30–7:30 | Responsive pass, nav, a11y, reduced motion | Mobile clean |
| 7:30–8:15 | OG card, favicon, meta, print stylesheet | Share-ready |
| 8:15–8:45 | Deploy, QA checklist, proofread | Live URL, PDF still hidden |
| 8:45–9:00 | Final structural review; if approved, flip `PUBLISH_CHAIR_GUIDE = true` and redeploy | Gate released |

**Cut order if running late:** S2 → S5 → S1 → S3. Never cut M4, M5, M6, M12.

---

## 9. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| 2025 numbers invite a subtraction test (110 − 80) | A reader sees a conference that collapsed and overlooks the rescheduling | Use the single locked sentence in §3.1: 80 attended, and the sandstorm is named in the same breath |
| Edition III: 70+ invitations against 7 confirmed schools | Invitations read as attendance; the conversion looks weak if isolated | Never print the invitation count without the confirmed count in the same sentence; frame as outreach, not size |
| Edition III presented as achieved rather than in preparation | Overclaiming on a live document; easily checked | Verb tense enforced: "in preparation"; confirmed vs invited kept distinct |
| November 2026 double delegation reads as travelogue | Strongest organizational proof is wasted | Every sentence in Case 02 must reference a decision or a constraint, never a city |
| Two essays, one subject register (policy/history) | Profile reads as pre-law rather than law-curious | Foreground the vaccination essay's legal content; state the research question in §02 |
| 16-entry record listed flat | Reads as padding; "MUN kid who did nothing else" | Group by act (argue → enforce → write); never narrate totals; never a 16-row case block |
| Sandstorm chain told as "I decided" instead of a joint Secretariat decision | The core claim collapses under one interview question | State the causal chain (sandstorm → bureau closure → joint reschedule) and credit him as co-decider |
| Won Most Outstanding Delegate at a conference he helped organize | A skeptical reader sees a conflict of interest | State the 2025 role as delegate + logistics support, not Secretariat; the chairs awarded it, he was not in the Secretariat that year |
| "Most Passionate" / "Most Improved" awards led with | Reads as a participation trophy | Tier awards; soft awards appear only inside the full record, never in the hero |
| Photos contain students (he is Year 10 himself) | Privacy; identifiable faces; no consent forms on file | Wide or stage shots only, or blurred faces; never a close-up identifiable face |
| School crest or conference logo used without permission | Implied institutional endorsement; trademark issue | Name the school in text only; logos require written permission |
| Chair Guide contains internal or personal data | Leak risk | Publish only the rules section, redact names and budgets |
| PDF published before the structure is final | Breaks the applicant's own gate | `PUBLISH_CHAIR_GUIDE` defaults to false; flip only after final review |
| John Locke publication rules | Disqualification risk | Abstract and ≤300-word excerpt only, no full text |
| One day overruns | Incomplete site ships | Cut Should items; ship a clean 7-section page |
| Thesis reads as pretentious | Reader distrust | Ground it in one concrete observation from a real conference |

---

## 10. Open Items

**Resolved, recorded for traceability:** host school · BRITMUN I 13–14 April 2025 · BRITMUN II 13–14 March 2026 · 80 of 110 registered attended · Tokyo confirmed · Chair Guide gated · email · role path (logistics + delegate 2025 → DSG 2026 → SG 2027) · SISMUN 2024 · TIANMUN Tianjin / CANMUN Beijing · FOBISIAMUN prep-only · sandstorm chain (sandstorm → bureau closed the school → joint Secretariat reschedule) · growth attribution (outreach + expansion his) · Seoul/Shanghai sequence (mostly pre-completed; bus→taxis decided remotely).

**Still open — none block the build:**

1. Optional: one procedural difference observed between two host conferences. Works without it; do not invent.
2. `[U-1]` Original pre-sandstorm date of Edition I — never published, never needed (now de-emphasized on the site).
3. Photo handling: photos contain students (he is Year 10 himself). Wide/stage shots or blurred faces.
4. Interest photos: the three About dropdowns each need a photo. Placeholders ship until supplied.
5. Essay links: the two John Locke "Read the essay ↗" hyperlinks need their target URLs.

---

## 11. QA Checklist

- [ ] Thesis visible without scrolling at 1440×900 and 360×640
- [ ] Exactly 7 sections, 3 cases
- [ ] Every number traceable to a source; `[U]` fallbacks applied
- [ ] 2025 numbers appear only in the locked sentence: 110 registered, 13–14 April 2025, 80 attended
- [ ] Edition II dated 13–14 March 2026 everywhere, never March 2025 or April 2026
- [ ] Case 02 names a constraint (chaperones vs. budget), not an itinerary
- [ ] Record grouped by act; no flat 16-row list; no narrated totals; soft awards never in the hero
- [ ] Logistics-support role (2025) kept separate from Secretariat roles (2026–2027); no "founder" claim anywhere
- [ ] Sandstorm chain stated as a joint Secretariat decision; he is co-decider, never sole decider; bureau closure named as the mechanism
- [ ] No close-up identifiable minor faces; wide/stage shots or blurred faces only
- [ ] Acronyms expanded only where verified; unverified acronyms printed as given
- [ ] 2027 described as "in preparation"; confirmed schools and invitations appear in one sentence, never alone
- [ ] Awards named exactly: Commendation, High Commendation — no "shortlisted", no "winner"
- [ ] School named as text only; no crest, no conference logo unless permission is on file
- [ ] `PUBLISH_CHAIR_GUIDE` is `false` at launch; PDF URL absent from markup and from the JS bundle
- [ ] Handbook excerpt renders correctly with the PDF card hidden
- [ ] No empty filter state: `Delegate / Chair / Secretariat` each have ≥ 2 entries; no `Writing` filter exposed
- [ ] All 5 case blocks present in all 3 cases, same order, same labels
- [ ] Every case has ≥ 1 clickable evidence artifact
- [ ] No horizontal scroll at 360 / 768 / 1024 / 1440 / 1920
- [ ] Tab order reaches nav, every link, every lightbox control
- [ ] Alt text on all images; captions include edition and city
- [ ] `prefers-reduced-motion` verified with OS setting
- [ ] Print preview: no nav, no black background, URLs visible
- [ ] OG card preview correct in a chat app
- [ ] No console errors; Lighthouse Perf and A11y ≥ 90
- [ ] Proofread by a second reader; no adjective self-praise remains
- [ ] Live URL loads on a phone over cellular
