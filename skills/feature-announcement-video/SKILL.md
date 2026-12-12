---
name: feature-announcement-video
description: Plan and script a short feature announcement video or product update video for an app or SaaS. Use when the user shipped a new feature, release or update and wants a video, script, storyboard or launch post for it.
---

# Feature announcement video

One feature, one example, 20 to 30 seconds. If the user names several features, pick the one that changes most for
their customers, say why, and suggest separate videos for the rest.

## What you need

The feature, who it helps, what they did before, and where to find it in the product. Use the conversation; ask one
question only if the feature itself is unclear. Never invent results or customers.

## Storyboard for 30 seconds

| Time | Part | On screen |
|---|---|---|
| 0–5 | The problem | One line the user's customer would say, from the first frame |
| 5–20 | The feature working | One real example, start to finish; show the cursor doing it, skip the settings |
| 20–25 | The result | The number, file or answer, held long enough to read |
| 25–30 | Where to find it | The menu, plan or link |

For 20 seconds, shorten the second part. Give the exact on-screen words for each part, and leave out the company story
and other features.

## Finish with the post

Write a short launch post to go with the video: what changed, who it is for, where to find it. Offer a landscape
(16:9) and a vertical (9:16) framing note if they post to Reels, TikTok or Shorts.

## The full brief

If they want the video made and the product has a public website, call `create_launch_brief` with `launch_type`
`feature`, the new feature in `feature` (what it is and does, in their words), the `format`, and any direction in
`notes`. It is usually ready in about 15 seconds: in Claude on the web or desktop it shows as a card; in Claude Code
save `brief_markdown` to `launch-brief.md`. They can paste the brief into a coding agent (Claude Code, Codex, Cursor) to
render the film, or use its shot prompts in an AI video tool.

In Claude Code, offer to build the film right away from `launch-brief.md`: follow its "Build rules for coding agents"
and "Checks before you call it done", pilot passage first. Ask before installing anything (Playwright, ffmpeg).
