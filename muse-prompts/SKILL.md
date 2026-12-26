# MusePrompts Skill

Build a fullstack Space named MusePrompts / AI提示词画廊 from `prompts.json`.

## UI
- Header title, search box, bilingual 中文/English toggle
- Topic chips (9): Portrait, Selfie Vlog, Cinematic, Fashion, Dance, Oriental Aesthetics, Winter Snow, Night, Creative Style
- Tag filters, type filter Image/Video, ratio filter 9:16/16:9/3:4/4:3/1:1
- Card grid: title, type, ratio, tags; click opens detail
- Detail: copy-prompt button (generate an original template from title/tags/ratio, do not copy source prompt text), favorite toggle
- Favorites view, empty states, mobile-first

## Data
Load `prompts.json` (48 verified entries; source total 132). Allow adding entries in same schema.

## Verify
Search, topic/tag/type filters, copy, favorite persistence all work.
