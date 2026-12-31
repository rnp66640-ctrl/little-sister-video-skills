# Little Sister Video Skills

Three free agent skills for making animated videos with Gemini, gathered from the
@pedrambuilds reel Richard Peterson sent on Dec 30, 2026 and the community guide
that carries its links (canwe-bio.vercel.app/gemvideo). Staged here so Little
Sister (Gemini) can pull them from one place.

## The three skills

| Folder | What it does | Source | License |
| --- | --- | --- | --- |
| `hyperframes/` | Animation: an agent writes each scene as HTML, HyperFrames renders it to MP4 | github.com/heygen-com/hyperframes, folder `skills/hyperframes` | Apache 2.0 (HeyGen) |
| `ffmpeg-skill/` | Cuts, joins, resize, captions, loudness with FFmpeg | github.com/kajisho5/ffmpeg-skill, folder `skills/ffmpeg-skill` | MIT (kajisho5) |
| `transcription-skill/` | Speech into timed captions (faster-whisper, local) | github.com/kajisho5/transcription-skill, file `SKILL.md` only | MIT (kajisho5) |

## What was changed for Gemini

The `hyperframes/` folder had its `.woff2` font files and `.mjs` script files
removed, because the guide says Gemini refuses those file types on skill
upload. Nothing else was edited. The desk fetched and staged these files only;
none of their code was run here.

## How Little Sister uses them

1. In Gemini: side menu, Customize, Skills, Create, Upload.
2. Upload `hyperframes/` as one skill, `ffmpeg-skill/` as one skill, and the
   `SKILL.md` inside `transcription-skill/` as the captions skill.
3. The reel's method: switch Gemini from Chat to Task, drop in 2 or 3 reference
   reels so it learns their pacing, sound and transitions, then give it the
   topic in one prompt. It plans, animates, voices and delivers the video.

## Honest fences (read before relying on this)

- The guide's authors state they had not run the full setup end to end
  themselves.
- Google says skill scripts that need the internet are not supported inside
  Gemini. The FFmpeg skill runs its program through npx and the transcription
  skill needs a pip install, so they may not run fully inside Gemini.
- Task mode is not yet available on work and school (Workspace) accounts, per
  the guide and the reel. A personal Google account, 18+, is the known road.
- Task mode is not in the EEA, Switzerland, the UK or Nigeria yet.
