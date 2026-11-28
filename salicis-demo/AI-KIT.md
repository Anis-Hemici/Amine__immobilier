# Salicis: AI image and video kit (Gemini / Google Flow)

Goal: make the missing visuals for the Salicis demo site, in the style of the
reference video:
1. One photoreal **3D dollhouse** of a T4 apartment (ceiling removed, seen from above).
2. Short **fly-in videos**: camera dives from the dollhouse into each room.

Reference images: the 7 Salicis interior renders, from `bbg-media.zip` →
`images/salicis/int_all/int01.jpg` … `int07.jpg`.

| File | Room |
|---|---|
| int01.jpg | Kitchen + dining (oval wooden table) |
| int02.jpg | Living room (L sofa, wood-slat TV wall) |
| int03.jpg | Master bedroom (pink throw, upholstered headboard) |
| int04.jpg | Kids room (two single beds, yellow + grey) |
| int05.jpg | Girl's room (pink, two beds) |
| int06.jpg | Kitchen + dining (rectangular table) |
| int07.jpg | Living room (round sofa, coffee table) |

---

## Step 1: Dollhouse image (Gemini → image / Nano Banana)

Attach int01–int07, then paste:

```
Using the attached interior renders as exact references for furniture,
materials and colors, create a photorealistic 3D cutaway "dollhouse" view
of one T4 apartment (about 120 m²): ceiling removed, walls cut at 2/3 height,
3/4 view from above. Layout: open living room with L-shaped cream sofa and
wood-slat TV wall, open kitchen with light cabinets and wooden dining table,
master bedroom with upholstered headboard, kids room with two single beds,
girl's room in soft pink, one bathroom, entrance hall, balcony along the
living room. Light beige porcelain floors, warm evening light, soft shadows.
The apartment sits on a clean white base over a deep green gradient
background. No text, no logos, no people. Straight walls, realistic
proportions. 16:9.
```

Generate 2–3 versions. Reject any with warped walls, extra rooms, text or
furniture that doesn't match the references. Keep the best: `dollhouse.jpg`.

## Step 2: Room crops

From `dollhouse.jpg`, crop each room (16:9) as seen from above:
`crop-sejour.jpg`, `crop-cuisine.jpg`, `crop-suite.jpg`.

## Step 3: Fly-in videos (Google Flow → Frames to Video, Veo)

For each room: **start frame** = the crop, **end frame** = the matching render.

| Video | Start | End |
|---|---|---|
| fly-sejour.mp4 | crop-sejour.jpg | int02.jpg |
| fly-cuisine.mp4 | crop-cuisine.jpg | int01.jpg |
| fly-suite.mp4 | crop-suite.jpg | int03.jpg |

Prompt:

```
Smooth cinematic camera move: starting from the top-down dollhouse view,
the camera glides down and forward into the room until it reaches eye level,
ending exactly on the final frame. One continuous shot, steady, no cuts.
The furniture, materials and lighting stay identical. No people, no text.
```

4–8 s, 16:9, 720p or 1080p, no audio.

## Step 4: Deliver

Put the files in `salicis-demo/assets/ai/` (or send them in the Claude
session): `dollhouse.jpg`, `fly-sejour.mp4`, `fly-cuisine.mp4`,
`fly-suite.mp4`. The site will use them in place of the drawn plan.

Note: no official Salicis floor plan yet, so the dollhouse layout is
illustrative. Label it "plan illustratif" until the promoter sends the real plan.
