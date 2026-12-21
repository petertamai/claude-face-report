# Face scan: one selfie, one prompt, an honest audit from Claude

Give Claude a selfie and the prompt below. It builds you a small animated app: a scanner that maps your face, then a report with what works, what does not, a fix list you can start today, and a score out of 10.

<p align="center"><img src="example/face-scan.gif" width="390" alt="The example: a scan line and a face mesh over a photo, score chips landing, then the report"></p>

This recording is the real answer Claude gave for the photo in [example/photo.png](example/photo.png). Sharper version: [example/face-scan.mp4](example/face-scan.mp4).

## How to use it

1. Take a selfie: face the light, camera at eye level, no filter.
2. Open Claude (claude.ai or the app), start a new chat and attach the photo.
3. Paste the prompt from [prompt.md](prompt.md) and send it.
4. When the app appears, press "Add your selfie" and pick the same photo. It is read on your device only; the app cannot send it anywhere.

## The prompt

```
This is a selfie of me. I want an honest, specific and kind audit of how I look in THIS photo, shown as an animated face-scan report.
Work like three people in one: a portrait photographer, a grooming stylist and a skin-care consultant.

RULES
- Judge only what you can see in this photo. Say what the photo hides (glasses, hat, angle, light, low resolution).
- Do not guess my age, health, origin or anything medical. No surgery, no injections, no medication.
- Separate what I can change this week (grooming, light, angle, expression, skin care) from what is simply my face.
- Scores are your opinion of this one photo, 1 to 10 with one decimal. Do not flatter me and do not insult me.

STEP 1 - THE AUDIT (work it out first, do not print it as a long text)
1. Face map: four scores with one short line each: Symmetry, Eye area, Bone structure, Skin.
2. Six scores: Symmetry, Proportions, Bone structure, Eye area, Skin, Grooming.
3. Strengths: the 3 best things, each under 8 words.
4. Weaknesses: the 3 weakest things, each under 8 words.
5. Honest notes: Best feature (2 sentences), Quick win (2 sentences), Photo limits (1 sentence).
6. Fix list: 5 actions, biggest effect first, each under 10 words, all doable without a doctor.
7. Overall score out of 10 for this photo, and a verdict of 4 words or fewer.
8. Landmarks: look closely at the photo and estimate where these points are, as percent of the image width (x) and height (y): both pupils, inner and outer end of each eyebrow, nose bridge, nose tip, both nostril edges, both mouth corners, middle of the upper lip, middle of the lower lip, chin, both jaw corners, both cheekbones, both temples, top of the forehead at the hairline, and 16 points around the outline of the face from hairline down to chin and back up. Also the width / height ratio of the photo.

STEP 2 - THE APP (one artifact, one self-contained HTML file, no libraries, no external files)
Build it like the face scanner of a product from 20 years in the future: calm, precise, premium. Light theme: warm white page, near-black text, one strong accent colour, green for strengths, amber for weaknesses. Made for a phone screen first (390 px wide), also fine on a desktop.

A. Scanner (the hero, at the top, about one screen high)
- A tall rounded panel with the aspect ratio of my photo. You cannot put my photo into the artifact yourself, so the panel has a clear "Add your selfie" button: I pick the same photo, it is read in the browser only and fills the panel. Until then the panel shows the face drawn from the landmarks alone on a soft gradient.
- Draw over the panel, in SVG, placed with the landmarks from step 1: a face mesh (thin lines connecting the points into triangles, small glowing dots on the points), the outline of the face, brows, eyes, nose and lips as fine contours, and a vertical symmetry axis through the nose bridge and chin.
- Animate it as a sequence of about 7 seconds that then holds: corner brackets lock on, a bright scan line sweeps down twice, the dots appear from top to bottom, the mesh lines draw themselves, the contours trace, the symmetry axis drops, then four chips land one by one, one in each corner of the panel so they never cover the eyes, nose or mouth, each with a thin leader line to its place on the face: Symmetry (axis), Eye area (an eye), Bone structure (jaw), Skin (cheek), and its score counting up.
- A status line under the panel types the stage: "Locking on", "Mapping 40 points", "Reading symmetry", "Scoring", then "Done".
- Chips and all text have a solid background and at least 7:1 contrast. No text over the bare photo. Body text at least 16 px.

B. Report (cards that animate in when they scroll into view)
- Overall score first: a big ring that fills while the number counts up, the verdict under it.
- Six scores: a radar chart that grows from the centre (all six labels fully visible, nothing cut off), plus six thin bars with the numbers.
- Strengths (green) and Weaknesses (amber): rows tick in one by one.
- Honest notes: three short blocks.
- Fix list: five numbered rows that light up one by one.
- A "Scan again" button that replays everything. Buttons show a pointer cursor.
- Footer line: "An opinion about one photo, not a measurement."

Details that make it feel expensive: soft depth (layered shadows, a faint grid behind the scanner), smooth easing, numbers in a mono font, small uppercase labels, nothing jumps or shifts when things appear (reserve the space). Respect "reduce motion". Use the hyphen, never long dashes.

After the artifact, write me three lines only: my overall score, my best feature, and the first thing to fix.
```

## The example in this repository

- [example/face-scan.html](example/face-scan.html) is the file Claude wrote, unchanged. Download it, open it in a browser, press "Add your selfie" and pick example/photo.png.
- It was made on 21 December 2026 by Claude Sonnet 5.5 running as a helper inside Claude Code, not in the claude.ai app. We ran the prompt twice: both runs gave 7.1 out of 10 and a working app, with a different design each time. Yours will look different too.
- After that run we added two small lines to the prompt (score chips in the corners, chart labels not cut off). The example was not made again.
- The photo is a studio portrait cut down to the head, 664 x 798 pixels, not retouched by us.

## Read this before you trust the number

- **It is an opinion about one photo, not a measurement.** The mesh and the scan line are a drawing of where Claude sees your features. Claude places the points by eye; nothing is measured with a ruler. Change the light or the angle and the score moves.
- **Use your own face only.** Do not upload photos of other people.
- **It is not medical or psychological advice.** The prompt tells Claude to skip surgery, injections and medication. If a number about your face would hurt you, skip this one.
- **Your photo goes to Anthropic** when you attach it to the chat, like anything else you send to Claude. Check your own privacy settings there.
- Claude may decline, or answer in a softer way than the example. That is its call.

## Credits

The idea of a selfie audit by Claude comes from a reel by Avi Grondin: https://www.instagram.com/p/DeXsLq8O2Cy/ . The prompt and the example in this repository are our own.

Not sponsored. Not connected to Anthropic. All names and trademarks belong to their owners.

**Paid consultation: pt@petertam.pro**

MIT licence.
