# Office Hours: Unplugged — Editing Pipeline Tutorial

**Live page:** https://lu-yx-cie.github.io/ohu-pipeline/

An interactive, click-through tutorial for the free editing pipeline behind **Office Hours: Unplugged**, a McMaster University podcast on CFMU 93.3 that interviews professors and researchers.

The pipeline turns **one recorded interview into a week of posts**:

- a full YouTube episode with captions and name graphics
- 4–6 short vertical reels
- a YouTube thumbnail
- a 7-slide Instagram carousel

It was built so that teammates with **no coding experience**, on **Mac or Windows**, can produce all of this for free.

![Preview of the tutorial page](og.jpg)

## What the page does

- **Simulated desktop.** A pretend computer screen where a cursor moves and clicks through each step, so you can watch the whole process before doing it yourself.
- **Mac / Windows switch.** Every step shows the right instructions and screens for your computer.
- **Personalised demo.** Type in an interviewee's name and the whole demo follows it.
- **Step tracker.** 15 steps, each with *What to do* and *Behind the scenes* explanations, and Back / Next buttons so you go at your own pace.
- **Real example output.** Previews of an actual finished episode, reels, thumbnail and carousel.
- **Ask-me-a-question helper.** A small robot that answers common questions from a built-in bank of about 70 answers. It runs entirely in the browser, with no account and no server.

## How the pipeline works (in short)

1. **One-time setup (steps 1–5):** download the pipeline folder and let it install the free programs it needs.
2. **Each episode:** drop in the camera and audio files. Free software on your own laptop syncs the cameras, cuts the video, adds captions and graphics, and exports everything.
3. **AI does the choosing, not the editing.** A free AI chatbot (Claude or ChatGPT) suggests which moments become reels and drafts the titles and captions. A human always checks the result before posting.

## Tech

A single self-contained `index.html` (HTML, CSS and plain JavaScript, with images embedded) hosted free on **GitHub Pages**. No frameworks, no build step, no tracking.

## Credits

Designed and built by **Lucie Huang** for the Office Hours: Unplugged team, with help from Claude.
