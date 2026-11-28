# Project context: handoff for a new Claude session

Read this file first. It covers what has been discussed so far, so the user does not have to explain it again.

## Who and what
- **Repository:** `Anis-Hemici/Amine__immobilier`, a website for a real estate agency's listings (immobilier).
- **What the user wants now:** help **editing real estate videos** (property tours, listing ads, reels).
- **Language:** the user writes in Arabic and English. Answer in the language of their last message.

## State of the repository
- It holds only `README.md` and this `CONTEXT.md`.
- **No videos, code or assets have been uploaded yet.**
- The earlier cloud session worked on branch `claude/real-estate-video-editing-qbetyt`.

## What happened in the previous session
1. The user asked (in Arabic): "Can you help me edit real estate videos?"
2. Claude said yes and offered five kinds of video. Each one maps to a `majed-video` skill, if that plugin is installed:

| # | Video type | Skill |
|---|------------|-------|
| 1 | Property tour cut to the beat: clips with no speech set to music, vertical 9:16 for Instagram and TikTok | `majed-video:montage-video` |
| 2 | Agent talking to camera: cut silences, word-timed Arabic captions, motion overlays (price, area, rooms, location) | `majed-video:video-ad-editor` |
| 3 | Voiceover over property footage: spec cards, zooms on details, an offer or price card, the agency logo | `majed-video:review-video` |
| 4 | Motion-graphics video with no filming, made from a script or idea (project promo, buying-process explainer) | `majed-video:motion-video` |
| 5 | Reel cover or YouTube thumbnail | `majed-video:thumbnail-video` |

3. Claude asked the user for:
   - the raw clips (uploaded to the repo or sent as direct links)
   - which of the five video types they want
   - the details to show on screen: price, area (m²), number of rooms, location, contact number
   - optional extras: logo and brand colors, music or voiceover
   - the dialect for captions and voice: Gulf, Maghrebi/Algerian, or Modern Standard Arabic

**Still waiting on the user for all of the above.** Nothing has been edited yet.

## Next steps for the new session
1. Ask the user for the clips, or find them locally, and ask which video type they want (1 to 5) if they have not said.
2. Collect the property details and branding listed above.
3. Use the matching skill if it is available. If not, edit with `ffmpeg`.
4. Default output: vertical 9:16, 1080x1920, H.264 MP4, captions in Arabic.

## Notes
- Do not commit large video files to git. Keep raw footage and renders outside the repo, or add them to `.gitignore`.
