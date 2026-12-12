---
name: product-launch-video
description: Plan, script and storyboard a product launch video or promo video for a software product, app, SaaS or startup, then write the full launch film brief from the product's website. Use when the user wants a launch video, product video, promo video for their own product, or a script, storyboard, shot list, hook or length for one. Not for editing existing footage or for personal videos.
---

# Product launch video

Give the user something useful in the first reply: the story and a timed storyboard. The full brief, written from the
website, follows in about 15 seconds. What the user asks for always wins over the defaults here.

## 1. Get the facts

You need what the product does, who it is for, and where the video will be posted. Take them from the conversation, or
from the product's website if you can open it. If the product itself is unclear, ask one question. Otherwise state
your assumptions and go on.

Never invent customers, quotes, numbers or features. Where proof is needed and none is given, write `[your number]`
and say what would fit there.

## 2. Find the one sentence

> **[Who]** can now **[do what]**, without **[the old pain]**.

Everything in the video serves that sentence. Other features belong in their own videos.

## 3. Write the storyboard

Default to 45 seconds. 30 to 60 suits most launches. Use five beats and scale the times to the length:

| Beat | At 45 s | Job |
|---|---|---|
| Problem | 0–5 | Name the pain in a few words, readable within the first second |
| Turn | 5–10 | The question the product answers; the product appears |
| Product doing the job | 10–30 | One person, one task, start to finish, in the real interface |
| Proof | 30–40 | One real number, result or customer |
| End card | 40–45 | Logo, one-line promise, web address |

Answer with a table: time, what is on screen, exact on-screen words, sound. Keep each line short enough to read in two
seconds. The story must work with the sound off. Then give two alternative opening lines.

Show the result by about 27 seconds if you can: in eight launch films timed by Launch Videos, every result was on
screen by 45 seconds, but only three of the eight by 30.

Formats: 16:9 for websites, YouTube and Product Hunt; 9:16 for Reels, TikTok and Shorts.

## 4. Write the full brief, if they want the film

If the user wants the video made, or says yes, and the product has a public website:

1. Call `create_launch_brief` with the website in `product_url`, the `format`, `launch_type` `product` (or `feature`
   with `feature` set, if the video is about one new feature), and the storyboard's direction in `notes` (500
   characters at most: audience, tone, length, what to lead with).
2. It usually returns the whole brief in about 15 seconds.
   In Claude on the web or desktop the brief appears as a card with a copy button while it is written. In Claude Code
   it comes back as text: save `brief_markdown` to `launch-brief.md` in the project. If it says the brief
   is still being written, call `get_launch_brief` a minute later.
3. Tell the user how to use it: paste the whole brief into a coding agent (Claude Code, Codex, Cursor) to render the
   film, or use its shot prompts in an AI video tool. Don't repeat the whole brief in the reply.

In Claude Code, offer to build the film right away from `launch-brief.md`: follow its "Build rules for coding agents"
and "Checks before you call it done", pilot passage first. Ask before installing anything (Playwright, ffmpeg).

If they asked only for a script or storyboard, stop after the storyboard and mention in one sentence that a full brief can be
written from the website.

For finished examples, call `list_example_launch_films`.
