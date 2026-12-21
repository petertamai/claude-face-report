# Face scan: one selfie, one prompt, an honest audit from Claude

Give Claude a selfie and the prompt below. It builds you a small animated app: a scanner that maps your face, then a report with what works, what does not, a fix list you can start today, and a score out of 10.

<p align="center"><img src="example/face-scan.gif" width="330" alt="The example: a scan line and a lime face mesh over a photo, score tags landing, a score gauge, then the report"></p>

This recording is [example/face-scan.html](example/face-scan.html), made from the photo in [example/photo.png](example/photo.png). Sharper version: [example/face-scan.mp4](example/face-scan.mp4).

## How to use it

**In Claude Code or Cowork (best result)**

1. Put your selfie in an empty folder and open Claude there.
2. Paste the prompt from [prompt.md](prompt.md) and add the file name of your photo.
3. Claude saves `face-scan.html` with your photo inside and opens it in your browser. There the page loads a face tracker and draws the full 478-point mesh.

**In the Claude app or claude.ai**

1. Start a new chat and attach the selfie.
2. Paste the prompt from [prompt.md](prompt.md) and send it.
3. When the app appears, press "Add your selfie" and pick the same photo. It is read on your device only.
4. Inside the chat you get the lighter mesh, drawn from the points Claude placed by eye. For the full mesh, download the file and open it in your browser.

Selfie tips: face the light, camera at eye level, no filter.

## How it works

- The prompt holds the whole page as a fixed template. Claude only fills in one block of data: your scores, your texts and about 40 points on your face. That is why the design is the same for everyone.
- **Two kinds of mesh.** Claude places the points by eye, and the page draws triangles between them. When the page is allowed to load Google's MediaPipe face tracker (an open browser library, it runs on your device), it replaces them with a real 478-point mesh. In the example recording you see the real mesh.
- The page loads two things from the internet: the animation library GSAP (cdnjs) and, if it can, the face tracker (jsdelivr and Google storage). Your photo is not uploaded by the page.

## The prompt

The full text is in [prompt.md](prompt.md) (about 25,000 characters, because the page template is inside). Copy the whole file.

## The example in this repository

- Made on 21 December 2026. A Claude Sonnet 5.5 helper inside Claude Code got the photo and the prompt and returned the template with only the data block changed (we compared the files). We then put the photo into the file and recorded it in a browser.
- A second helper, working like Claude Code in a folder with the photo, saved the file with the photo inside; opened in a browser it drew the full mesh and reported no errors.
- **Not tested yet in the claude.ai app itself.** If the chat blocks the face tracker, you get the lighter mesh there.
- The score in the example is 7.0 out of 10. Earlier runs on the same photo gave 6.8 to 7.1.
- The photo is a studio portrait cut down to the head, 664 x 798 pixels, not retouched by us.

## Read this before you trust the number

- **It is an opinion about one photo, not a measurement.** The scores come from Claude looking at the picture. The mesh shows where the face is, it does not produce the scores. Change the light or the angle and the score moves.
- **Use your own face only.** Do not upload photos of other people.
- **It is not medical or psychological advice.** The prompt tells Claude to skip surgery, injections and medication. If a number about your face would hurt you, skip this one.
- **Your photo goes to Anthropic** when you attach it to the chat, like anything else you send to Claude. Check your own privacy settings there.
- Claude may decline, or answer in a softer way than the example. That is its call.

## Credits

The idea of a selfie audit by Claude comes from a reel by Avi Grondin: https://www.instagram.com/p/DeXsLq8O2Cy/ . The prompt, the page and the example in this repository are our own. Face tracker: MediaPipe by Google. Animation: GSAP.

Not sponsored. Not connected to Anthropic. All names and trademarks belong to their owners.

**Paid consultation: pt@petertam.pro**

MIT licence.
