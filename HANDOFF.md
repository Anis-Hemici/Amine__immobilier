# Handoff: where the project stands

Read this first if you are a new Claude Code session continuing this work.

## Who and what
- The user runs a real estate agency in Algeria. They want to sell **interactive 3D-style
  websites for property developers** (promoteurs), like the reference videos they shared:
  a hero shot of the tower → a photoreal **3D dollhouse** floor plan (ceiling removed, seen
  from above) → click a room → camera **flies into** a photoreal room photo → room tabs,
  "Back to floor plan", unit info card, amenities, contact.
- The method in the reference: an image/video AI (Higgsfield) connected to Claude makes the
  images and fly-in videos; Claude builds the site that stitches them together. It is
  images + short videos + a website, not real-time 3D.
- Talk to the user in **Arabic** (simple, Algerian is fine) unless they write English.

## First client target: BBG Promotion (bbgpromotion.com)
Three projects in Algiers: **Salicis** (Safsafa, Birkhadem; 149 apartments, 7 blocks,
T3/T4/T5/Duplex, delivery end 2027, 224 parking spots), **Oléa** (Dar El Beïda, 60 apts),
**Maria Dream** (Hydra, 16 apts). Phone/WhatsApp 0556 00 02 22.
All their images and videos were downloaded into `bbg-media/` (local only; the user has
`bbg-media.zip`). These are the promoter's property: **never commit them** (they are in
`.gitignore`).

## Current task: Salicis demo site (`salicis-demo/`)
- `index.html`: done (sections: hero, résidence gallery, 3D explorer + room viewer,
  availability grid, prestations, location, film, payment plan, contact → WhatsApp).
- `style.css`: done. Brand colours from the BBG logo: deep green #0f2f2a + gold #c9a45c;
  fonts Cormorant Garamond + Jost.
- `app.js`: **NOT written yet. This is the next step.** It must provide:
  - exterior viewer (`#extViewer`): hero.jpg, ext01–03, tower.jpg, playground.jpg, aerial.jpg
  - isometric apartment plan in `<svg id="plan">` (until the AI dollhouse exists), with
    clickable room hotspots, rotation buttons, and a room list in `#roomList`
  - room viewer `#room`: full-screen images with zoom-in transition, tabs per room,
    prev/next, back button
  - availability (`#tower`, `#blockTabs`, `#filters`, `#lotCard`): blocks A–G, demo data
    clearly labelled "Données de démonstration"
  - prestations grid, film strip, lightbox, nav solid on scroll, reveal on scroll,
    form → WhatsApp wa.me/213556000222 with prefilled message
- Assets live in `salicis-demo/assets/` (local only; the user has `salicis-assets.zip`).
  Room image mapping: séjour → int02, int07, sejour-v; cuisine → int01, int06;
  suite parentale → int03, suite-v; chambre 2 → int04; chambre 3 → int05;
  salle de bain → sdb; hall → hall; balcon → balcon. Video frames came from the
  Salicis film.
- No official Salicis floor plan yet: label any plan "plan illustratif".

## AI visuals (dollhouse + fly-in videos)
- Prompts and steps: `salicis-demo/AI-KIT.md`.
- The user has a **Google One AI Pro** plan and wants Claude to drive **Gemini / Google Flow
  in their Chrome** (Claude in Chrome extension) to make the images and videos. Never ask
  for their password; they log in themselves.
- Fallback: the **SpyBox** MCP can generate (paid credits). Prices quoted: Nano Banana Pro
  2K image 270 SBC, Veo 3.1 Fast 4 s 720p video 900 SBC, Kling 4 1080p 5 s 3,525 SBC.
  The monthly cap left was about 4,995 SBC. **Nothing spent yet. Do not spend without the
  user's explicit OK.**

## Next steps
1. Write `salicis-demo/app.js` and test the site (local server, desktop + phone width).
2. Make the dollhouse + 3 fly-in videos (séjour, cuisine, suite) via Gemini/Flow.
3. Put them in `salicis-demo/assets/ai/` and switch the explorer to use them.
4. Send the user screenshots / a zip to show BBG.
