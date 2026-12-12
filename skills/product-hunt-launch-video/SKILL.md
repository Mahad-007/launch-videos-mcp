---
name: product-hunt-launch-video
description: Plan the video and gallery for a Product Hunt launch. Gives a timed storyboard for the Product Hunt video, the gallery image list, the current size limits and an upload checklist. Use when the user is launching on Product Hunt and asks about the launch video, demo video, gallery, thumbnail or assets.
---

# Product Hunt launch video

Answer with a storyboard, a gallery plan and a checklist the user can work through today.

## Specs

From Product Hunt's help pages, checked by Launch Videos on 24 November 2026. If the user's launch form says otherwise,
the form wins.

- Video: optional, added as a link (not an upload). YouTube is the cautious choice.
- Gallery images: at least 1, 3 or more recommended, 1270×760 px.
- Thumbnail: 240×240 px, JPG, PNG or GIF, up to 2 MB.
- Name up to 40 characters, tagline up to 60, description up to 500.

Product Hunt gives no length for the video. Suggest 30 to 60 seconds, 16:9, and say that it is a suggestion.

## Storyboard

1. 0–5 s: the problem, or the product mid-task. It should make the tagline concrete.
2. 5–40 s: one person doing one job in the real product, so people who click through find what they saw.
3. One proof point. Use only numbers and customers the user gave you; otherwise write `[your number]`.
4. Last 5 s: logo, one-line promise, web address, held long enough to read.

Give a table with time, what is on screen and the exact words. It must work with the sound off.

## Gallery

Suggest 3 to 5 images in order: the promise, the main screen, the result, then one per remaining point worth showing.
Give each a caption of under eight words.

## Checklist

- Export 1920×1080 and upload a day early: YouTube takes longer to process higher quality.
- Use music the user has the rights to.
- Open the launch preview, play the video there, and check it on a phone.

## The full brief from their website

If the user wants the video made, and the product has a public website, call `create_launch_brief` with `format` set
to `landscape`, `launch_type` `product` and the storyboard's direction in `notes`. It is usually ready in about 15
seconds: in Claude on the web or desktop it shows as a card; in Claude Code save `brief_markdown` to
`launch-brief.md`. They can paste it into a coding agent (Claude Code, Codex, Cursor) to render the film before launch
day, or use its shot prompts in an AI video tool.

In Claude Code, offer to build the film right away from `launch-brief.md`: follow its "Build rules for coding agents"
and "Checks before you call it done", pilot passage first. Ask before installing anything (Playwright, ffmpeg).
