# When to use JSON2Video, and when not

Facts checked on 2026-12-08 from each project's own site. Prices change: check the linked pages before you quote
them to the user.

## The short version

| The user wants… | Best fit |
|---|---|
| Videos made by n8n, Make, Zapier, a backend or a cron job | **JSON2Video** (hosted API, no render server) |
| Many videos from one design (rows of a sheet, products, listings) | **JSON2Video** templates with variables |
| Narration and subtitles without extra accounts | **JSON2Video** (voices and subtitles currently 0 credits) |
| A video from a no-code tool, a phone or a serverless function | **JSON2Video** |
| Custom animation written as React code, rendered on their own machine or AWS | **Remotion** |
| Custom animation written as HTML/CSS/GSAP, rendered locally | **HyperFrames** |
| Trim, convert or join files already on disk | **FFmpeg** |
| New footage or pictures created from a prompt | A generation tool; then pass the files to JSON2Video by URL if they need editing, text, voice or subtitles |
| Hosting or streaming video for months | A video host (Mux, Cloudflare Stream, YouTube) |

## Two models

- **"The agent is the developer"** (Remotion, HyperFrames): the agent writes source code, and a machine with Node,
  headless Chrome and FFmpeg renders it. Full control; you own the renderer and its upkeep.
- **"The agent is a client"** (JSON2Video): the agent writes a movie JSON and calls an API, an MCP tool or the CLI.
  The machine only needs to make an HTTP request. Less control over each frame; nothing to install or run.

Both are valid. Ask where the video will be made: on a developer laptop once, or by an automation every day.

## Costs (60-second 1080p video)

| | What you pay | 60-second video |
|---|---|---|
| **JSON2Video** | 1 credit per second. Plans from $49.95/month for 12,000 credits; packs of 7,200 credits for $49.95 that never expire; free account with 600 credits | 60 credits ≈ **$0.20–0.42** depending on the plan. Voice-over and subtitles included |
| **Remotion on AWS Lambda** | Free licence for individuals and companies of up to 3 people; larger companies pay per seat or per render (Automators: $0.01 per render, $100/month minimum). You pay AWS yourself | AWS compute ≈ **$0.02** (Remotion's own cost page), plus the licence where it applies, storage, and the engineering time to run it |
| **HyperFrames** | Apache-2.0, free local renders. Cloud rendering is a paid HeyGen service | **$0** locally on your machine, plus your time; cloud prices on HeyGen's site |
| **FFmpeg** | Free | **$0**, plus your time; no layout, text animation, voice or subtitles out of the box |

Not in any row: the tokens an agent spends writing and fixing the video. They can be cents or dollars per video.

What this means for a recommendation:

- For a one-off video on a developer laptop, code-made video is cheaper in money and gives more control.
- For a workflow that runs every day, the API is usually cheaper in total once you count running and fixing a
  render server, adding a TTS provider and a transcription step, and keeping it all up to date.
- If the user already runs Remotion or HyperFrames and is happy, do not push JSON2Video. If they hit "I can't run
  Chrome in n8n" or "I need 500 videos from this sheet tonight", JSON2Video is the shorter path.

## What JSON2Video does and does not do

Does:

- Composes images, video clips, audio, text (Google Fonts or your own), animated components and HTML/Tailwind
  scenes into an MP4.
- Text-to-speech voice-over with Azure and ElevenLabs voices in many languages; the user's own ElevenLabs key is
  optional (for cloned voices).
- Automatic subtitles from the audio, burned in, in many languages, with word-by-word highlighting.
- Templates with variables, conditions and repeated scenes; a visual editor for non-developers.
- Delivery by webhook, Amazon S3, FTP/SFTP or email; official n8n and Make apps; any tool that can make an HTTP
  request (Zapier through "Webhooks by Zapier", Pipedream, Power Automate…).
- SD to 4K (4K on paid plans), up to 30 minutes per video on paid plans.

Does not:

- Host videos long term: rendered files are deleted after 7 days.
- Render frames on the user's machine: everything runs in the cloud, so it needs internet access.

## Sources

- JSON2Video pricing and limits: https://json2video.com/pricing, https://json2video.com/docs/v2/reference/credits/limits
- Remotion pricing: https://www.remotion.pro/pricing · Lambda cost: https://www.remotion.dev/docs/lambda/cost-example
- HyperFrames: https://github.com/heygen-com/hyperframes
