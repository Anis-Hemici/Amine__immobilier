# Project context: interactive 3D real estate websites (full handoff)

> Give this file to any new Claude session. It contains everything decided so far,
> so the user does not have to explain again. Read it fully before doing anything.

---

## 1. Who the user is and what they want

- The user runs a **real estate agency in Algeria** (Algiers).
- They want to offer **interactive "3D-style" websites to property developers**
  (promoteurs immobiliers), to show off their new residences and sell apartments.
- **Language:** reply in **Arabic** (simple; Algerian darija is fine). They sometimes write
  English or mixed; answer in Arabic unless they clearly switch. Keep explanations simple
  and step by step: the user is not technical.
- They want to be guided step by step, and are willing to get data from the promoter.

## 2. The two reference videos (what "like this" means)

**Reference 1** (a site that sold for $3,350, "Maison Aurelle"):
1. Hero: photoreal tower at sunset, sea and city behind.
2. A photoreal **3D dollhouse** of the apartment: ceiling removed, seen from above (3/4 view),
   fully furnished, on a gradient background.
3. Click a room → the camera **flies down into** a photoreal room image (living room, kitchen…).
   Bottom tabs switch rooms; a "Back to floor plan" button returns to the dollhouse.
4. A penthouse info card next to the dollhouse (beds, baths, m², features, contact button).
5. Amenities: rooftop pool, terrace, lounge.

**Reference 2** (a tutorial: "Interactive luxury tower website, Claude + Higgsfield"):
- Step 1: connect **Higgsfield** (an image/video AI) to Claude.
- Step 2: one long prompt. Images: a master tower shot; **dollhouses** ("photoreal 3D
  cutaway, ceiling removed, 3/4 view from above, gradient background", master tower used as
  the reference for materials); then **for every room, crop that room out of its dollhouse
  and use it as the reference so the furniture matches exactly**. Review before moving on;
  redo any with warped floors, extra furniture or logos.
  Videos (about 5 s each): **start frame = the room cropped from the dollhouse, end frame =
  the room photo** → a fly-in transition.
- Step 3: review the images. Step 4: Claude builds the site.

**Key insight:** it is **not real-time 3D**. It is still images + short AI videos + a website
with clickable hotspots. That is why it looks photoreal and loads fast.

## 3. Advice already given to the user (do not repeat unless asked)

- Two production routes: **A) AI images and videos** (fast, cheap; must be checked against
  the real plans) or **B) classic 3D** (Blender, SketchUp, D5, Lumion, V-Ray; exact but
  slow and expensive). Start with A; always label images "Images non contractuelles".
- Checklist of what to ask the promoter: floor plans (DWG/PDF) for every apartment type;
  façades, sections, site plan, north; finishes and materials; location, GPS, drone photos;
  list of units (lot, floor, type, m², orientation, price, status); amenities; delivery date
  and payment plan; logo, colours, fonts; contacts; languages (FR/AR/EN).

## 4. First target client: BBG Promotion (bbgpromotion.com)

The user is preparing a pitch for this promoter. The site was scraped:
**53 images + 4 videos**, in `bbg-media/` (the user has `bbg-media.zip`).
These belong to the promoter: **never push them to GitHub** (they are in `.gitignore`).

| Project | Location | Facts |
|---|---|---|
| **Salicis** | Safsafa, Birkhadem | 149 apartments, 7 blocks, T3/T4/T5/Duplex, delivery end 2027, 224 parking spots |
| **Oléa** | Médina Djedida, Dar El Beïda | 60 apartments, 2 blocks R+8 + attic, T3/T4/T5/Triplex, 92 parking spots, 74 storage boxes. **Has a 3D top-down floor plan image** (`olea/int_all/int09.jpg`) |
| **Maria Dream** | Hydra | 16 apartments, T3/T4/Penthouse, prestige |

- Contact: phone/WhatsApp **0556 00 02 22** (wa.me/213556000222), office Cité des
  Travailleurs N°23, Dar El Beïda; Saturday to Thursday, 8:00–17:00.
- Payment plan: 20% reservation, 15% infrastructure, 35% structural work, 25% finishing,
  5% keys. Self-financing or bank loan (BBG prepares the file).
- Brand: logo = gold mark on deep green. Colours **#0f2f2a** (green) + **#c9a45c** (gold).
  Fonts on their site: Cormorant Garamond + Jost. Their site is in French.
- Broken links on their own site (404): `salicis/int/t3/t3_02.jpg`, `videos/int-temoin.mp4`,
  `videos/marya-video.mp4`. The parking images are identical across all three projects.
- Their site is a plain gallery: the value we add is the dollhouse, the room fly-ins and
  the availability grid.

## 5. Current task: the Salicis demo site (`salicis-demo/`)

The user chose to build a demo for **Salicis**, in French, in BBG's brand style.

| File | Status |
|---|---|
| `salicis-demo/index.html` | ✅ Done |
| `salicis-demo/style.css` | ✅ Done (responsive, phone layout included) |
| `salicis-demo/app.js` | ❌ **Not written yet: this is the next step** |
| `salicis-demo/AI-KIT.md` | ✅ Prompts for the dollhouse image and fly-in videos |
| `salicis-demo/assets/` | ✅ Local only (the user has `salicis-assets.zip`) |

**Page sections (in `index.html`):** nav (`#nav`) → hero with stats → résidence + exterior
viewer (`#extViewer`) → **3D explorer** (`#planStage`, `<svg id="plan">`, `#rotL`/`#rotR`,
`#typeTabs`, `#roomList`) + **room viewer** overlay (`#room`, `#roomImgs`, `#roomTabs`,
`#roomPrev`/`#roomNext`, `#roomBack`, `#roomName`, `#roomArea`, `#roomDesc`, `#roomDots`)
→ availability (`#blockTabs`, `#filters`, `#onlyFree`, `#tower`, `#lotCard`) → prestations
(`#presta`) → location (map image) → film (video + `#strip`) → payment plan → contact form
(`#form`, `#fType`, `#fMsg`) → footer → floating WhatsApp button → `#lightbox`.
CSS classes `.reveal`/`.in` for scroll reveal, `.nav.solid` on scroll.

**What `app.js` must do:**
1. Exterior viewer: images hero, ext01–03, tower, playground, aerial; captions,
   thumbnails, prev/next, click → lightbox.
2. Until the AI dollhouse exists: draw an **isometric T4 plan in SVG** (extruded low walls,
   floors, simple furniture blocks, glass railing on the balcony), with **pulsing hotspots**
   on the rooms, rotation (⟲ ⟳ / drag) and hover highlight linked to `#roomList`.
   Show "Plan illustratif". Tabs T3/T5/Duplex → a message "plan to be received from the
   promoter".
3. Click a room → zoom/blur the plan towards the hotspot (`.plan-zoom.diving`), then open
   `#room` (`.open`) with images zooming in (`img.on`), tabs for all rooms, prev/next,
   back. Escape key closes it.
4. Availability: blocks A–G, about 21 apartments each (149 in total), 7 floors × 3 units,
   types T3/T4/T5 + a few duplexes; statuses libre/réservé/vendu from **seeded fake data**,
   clearly marked "Données de démonstration". Filters by type and "available only".
   Clicking a unit shows a card with a WhatsApp button prefilled with the lot number.
5. Prestations (from BBG's site): high-performance lifts, multi-split air conditioning,
   first-choice porcelain, central heating, aluminium double glazing, kitchen imported from
   Italy, modern sanitary ware, designer false ceilings, intercom/videophone/digicode,
   gated residence guarded 24/7, backup generator + water tank, master suite with dressing,
   home automation as an option.
6. Film strip (chantier, aerial, playground, map) → lightbox. Form → opens WhatsApp with
   the name, phone, type and message.

**Room → image mapping** (in `assets/img/`):
séjour → int02, int07, sejour-v · cuisine & repas → int01, int06 · suite parentale → int03,
suite-v · chambre 2 → int04 · chambre 3 → int05 · salle de bain → sdb · hall → hall ·
balcon → balcon.
Other files: hero.jpg, ext01–03.jpg, tower.jpg, aerial.jpg, map.jpg (shows "Rocade Sud 8 min"),
playground.jpg, chantier.jpg, pk01–03.jpg (parking), logo.jpg, logo-mark.jpg,
video-poster.jpg, `video/salicis.mp4` (their film, about 2 min). Frames such as sejour-v,
suite-v, sdb, hall, balcon, map, aerial, playground, chantier and tower were extracted
from the Salicis film.

**Important:** there is no official Salicis floor plan yet, so any plan or dollhouse is
illustrative. Areas are indicative (the T4 is about 120 m²).

## 6. AI visuals (the dollhouse + fly-in videos), still to do

- Full prompts: `salicis-demo/AI-KIT.md` (summary below).
- **Dollhouse:** attach the 7 Salicis interior renders (`int01`–`int07`) as references.
  Prompt: photoreal 3D cutaway dollhouse of a T4 (about 120 m²), ceiling removed, walls cut
  at 2/3, 3/4 view from above; L sofa + wood-slat TV wall, open kitchen + wooden table,
  master bedroom, kids room with 2 beds, pink girl's room, bathroom, hall, balcony;
  beige porcelain floors, warm light, white base on a deep green gradient; no text,
  logos or people.
- Then crop séjour, cuisine and suite from the dollhouse → **fly-in videos** with
  first frame = crop and last frame = the matching render (int02, int01, int03).
  4–8 s, 16:9, no audio.
- Put the results in `salicis-demo/assets/ai/` and switch the explorer from the SVG plan to
  the dollhouse image (hotspots over it) + play the fly-in video before opening the room.

**How to generate (the user's preference):**
- The user has a **Google One AI Pro** plan and wants Claude to **drive Gemini (images) and
  Google Flow / Veo "Frames to Video" (videos) in their own Chrome** using the **Claude in
  Chrome** extension. They log in themselves. **Never ask for or accept their password.**
- Fallback: the **SpyBox** MCP can generate. Prices quoted: Nano Banana Pro 2K image =
  270 SBC; Veo 3.1 Fast 4 s 720p = 900 SBC; Wan 3.0 5 s 720p = 1,200; Kling 4 1080p 5 s =
  3,525. Balance 50,900 SBC, but **the monthly cap left was about 4,995 SBC**.
  Proposed plan: 3 dollhouse tries (810) + 3 videos (2,700), about 3,500 in total.
  **Nothing spent yet. Do not spend without the user's explicit OK.**

## 7. Repository and environment

- GitHub: `Anis-Hemici/Amine__immobilier`, branch **`claude/session-3jp8ta`** (the default
  branch has only the README).
- Committed: `.gitignore`, `salicis-demo/index.html`, `style.css`, `AI-KIT.md`,
  this file.
- Not committed (promoter media): `bbg-media/`, `salicis-demo/assets/`, and the zips.
- The user's local folder: `D:\anes\real estate websites\clauds` (Windows).

## 8. Next steps, in order

1. Write `salicis-demo/app.js`; run a local server (`npx serve salicis-demo` or
   `python -m http.server`) and test on desktop and phone width.
2. Generate the dollhouse + 3 fly-in videos (Gemini/Flow in Chrome, or SpyBox if the user
   approves the cost).
3. Plug them into the explorer.
4. Show the user screenshots; prepare a zip or hosting to present to BBG.
5. Later: the same thing for Oléa (it already has a 3D top-down plan image) and
   Maria Dream; consider an Arabic version.
