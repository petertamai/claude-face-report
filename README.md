# Face report: one selfie, one prompt, an honest audit from Claude

Take a selfie, give it to Claude with the prompt below, and get a full report on how you look in that photo:
what works, what does not, a fix list you can start today, and a score out of 10.

![Example report](example/report.png)

## How to use it

1. Take a selfie: face the light, camera at eye level, no filter.
2. Open Claude (claude.ai or the app), start a new chat and attach the photo.
3. Paste the prompt from [prompt.md](prompt.md) and send it.

## The prompt

```
This is a selfie of me. I want an honest, specific and kind audit of how I look in THIS photo.
Work like three people in one: a portrait photographer, a grooming stylist and a skin-care consultant.

Rules:
- Judge only what you can see in this photo. Say what the photo hides (hat, glasses, angle, light, low resolution).
- Do not guess my age, health, origin or anything medical. No surgery, no injections, no medication.
- Separate what I can change this week (grooming, light, angle, expression, skin care) from what is simply my face.
- Scores are your opinion of this one photo, 1 to 10 with one decimal. Do not flatter me and do not insult me.

Give me exactly these 7 parts:
1. Face map: four scores with one short line each: Symmetry, Eye area, Bone structure, Skin.
2. The breakdown: six scores: Symmetry, Proportions, Bone structure, Eye area, Skin, Grooming.
3. Strengths: the 3 best things, each under 8 words.
4. Weaknesses: the 3 weakest things, each under 8 words.
5. Honest notes: Best feature (2 sentences), Quick win (2 sentences), Photo limits (1 sentence).
6. The fix list: 5 actions, biggest effect first, each under 10 words, all doable without a doctor.
7. Overall score: one number out of 10 for this photo, and a verdict of 4 words or fewer.

Then show all of it as a clean one-page visual report (an artifact): one card per part, a radar chart for part 2 and a ring for the overall score.
```

## The example in this repository

- [example/report.json](example/report.json): the answer Claude gave for the photo in [example/photo.png](example/photo.png), word for word.
- [example/report.html](example/report.html): that answer laid out as a page. The layout is ours; every score and sentence is Claude's.
- It was made on 21 December 2026 by Claude Sonnet 5.5 running as a helper inside Claude Code, not in the claude.ai app. Your report will look different: another model, another day, and Claude designs the page itself.
- The photo is a studio portrait cut down to the head, 664 x 798 pixels, not enlarged and not retouched by us.

## Read this before you trust the number

- **It is an opinion about one photo, not a measurement.** No ruler, no face scan. Change the light or the angle and the score moves.
- **Use your own face only.** Do not upload photos of other people.
- **It is not medical or psychological advice.** The prompt tells Claude to skip surgery, injections and medication. If a number about your face would hurt you, skip this one.
- **Your photo goes to Anthropic** when you upload it, like anything else you send to Claude. Check your own privacy settings there.
- Claude may decline, or answer in a softer way than the example. That is its call.

## Credits

The idea of a selfie audit by Claude comes from a reel by Avi Grondin: https://www.instagram.com/p/DeXsLq8O2Cy/ . The prompt and the example in this repository are our own.

Not sponsored. Not connected to Anthropic. All names and trademarks belong to their owners.

**Paid consultation: pt@petertam.pro**

MIT licence.
