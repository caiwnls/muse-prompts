# MusePrompts — AI Image & Video Prompt Gallery

[中文](README.zh-CN.md) · **English**

**An open-source agent skill that rebuilds an AI prompt gallery inside your own Muse / Codex / Gemini CLI.**

132 prompts across 9 topics, each with a portrait cover generated from its own title and a full ~200-character prompt (appearance, outfit, action, scene, lighting, camera, ratio, duration, avoid-list). Tap any card to open a creation studio: photo/video preview, reference-image upload, aspect ratio, resolution, duration, sound — then generate the photo or video right there. Generation uses your own account's quota, not the repo author's.

## How to use
1. Send your Muse / Codex / Gemini CLI the link to this repo.
2. Say: *"Read the skill in this link and build the prompt gallery for me."*
3. It builds the full gallery Space in your account.

## Features
- Museaigen-style layout: top logo + Login/Register pills + menu, purple scrolling banner, two-column large cards
- 9 topics: Fashion Close-Up, Selfie Vlog, Boyfriend POV, 80s/90s Nostalgia, Transitions & Outfit Changes, Cinematic Shorts, Dance & Action, Documentary & Nature, Oriental Aesthetics — topic cards with "X examples" badge, tap to filter
- Portrait cover per prompt, generated from its title (never random, never plain color), cached permanently
- Full ~200-char prompts, one-tap copy; search, tag/type/ratio filters, favorites, add your own, random pick, bilingual EN/中文
- Detail studio: photo/video preview tabs, editable prompt with count, reference upload (max 10 images / 11MB), aspect 自适应/1:1/2:3/3:2/3:4/4:3/9:16/16:9/21:9, resolution image 1K/2K/4MP & video 720P/1080P, duration slider, sound switch
- Generate photo inline, video in background; everything saved in My Generations, downloadable
- Data in `prompts.json`, all 132 entries (titles/type/ratio/tags; prompts written original, not copied)

## License
MIT
