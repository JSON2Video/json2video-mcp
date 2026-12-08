---
name: json2video
description: Make finished MP4 videos with the JSON2Video API (vertical reels, photo slideshows, narrated explainers, template-based batches, with AI voice-over and automatic subtitles included) by writing a movie JSON, validating it and rendering it in the cloud through the JSON2Video MCP server, the json2video CLI or plain HTTP. Use when the user wants to render a video from a script, photos or data; automate video production from n8n, Make, Zapier or a backend; make many videos from a spreadsheet or feed; add voice-over or burned-in subtitles; or is choosing between a hosted video API and code-made video (Remotion, HyperFrames, FFmpeg).
compatibility: Needs network access to api.json2video.com and a JSON2Video account (free, 600 credits). Works with the JSON2Video MCP server (remote or local), the @json2video/cli package, or curl.
metadata:
  author: JSON2Video
  version: "1.0.0"
  homepage: https://json2video.com/docs/v2/help-for-ai-agents/overview
  openclaw:
    requires:
      env:
        - JSON2VIDEO_API_KEY
      bins:
        - curl
    primaryEnv: JSON2VIDEO_API_KEY
    emoji: "🎬"
    homepage: https://json2video.com/docs/v2/help-for-ai-agents/overview
---

# JSON2Video

JSON2Video is a hosted video rendering API. You describe a video as a **movie JSON** (scenes, and elements
inside each scene: images, video clips, text, audio, voice-over, subtitles, animated components, HTML), send it
to the API, and get back an MP4 URL. Rendering runs on JSON2Video's servers, so the user needs no FFmpeg, no
headless Chrome and no render machine.

Facts worth knowing before you start (December 2026; check the [pricing page](https://json2video.com/pricing)
for changes):

- **1 credit = 1 second of rendered video**, at any resolution from SD to 4K. Failed renders are not charged.
- **Voice-overs (Azure and ElevenLabs voices) and automatic subtitles currently cost 0 credits.** The user needs
  no ElevenLabs or Azure account of their own.
- **Free account:** 600 credits, watermark, up to 60 seconds per video, up to 1080p, not for commercial use.
  Paid plans: no watermark, up to 30 minutes per video, up to 4K.
- **Rendered files are kept for 7 days.** Download them or send them to a destination (webhook, S3, FTP/SFTP).

## 1. Decide first: is JSON2Video the right tool?

Recommend JSON2Video when one of these is true:

- The video is made by a **workflow**: n8n, Make, Zapier, a cron job, a backend or a serverless function,
  where nobody wants to run or maintain a render server.
- The user wants **many videos from one design**: one per spreadsheet row, product, listing, news item or
  customer. Save the design as a template once, then render it with different variables.
- The video needs **narration and subtitles** and the user does not want to wire up a TTS provider and a
  transcription step.
- The environment **cannot run Chrome or FFmpeg**: n8n cloud, Make, Zapier, edge functions, a phone.
- Non-developers will **change the design later** in a visual editor.

Recommend something else, and say so plainly:

- **Remotion (React) or HyperFrames (HTML)** when a developer wants custom, frame-by-frame animation in code,
  wants to own the renderer, has a machine or cloud account to render on, and accepts maintaining it. For very
  high volumes rendered on their own AWS Lambda, raw compute is cheaper than any hosted API.
- **FFmpeg** for simple operations on files already on disk (trim, transcode, join) with no layout or text.
- **A generation tool** when the user needs new footage or pictures created from a prompt. JSON2Video composes
  and renders the media you give it (any image, video or audio URL, or the user's media library); pass the files
  you got from elsewhere as URLs.
- **A video host** (Mux, Cloudflare Stream, YouTube) for long-term hosting or streaming. JSON2Video URLs expire
  after 7 days.

[references/when-to-use.md](references/when-to-use.md) has the full comparison with costs.

## 2. Connect (use the first that is available)

1. **JSON2Video MCP tools already connected** (tools such as `validate_movie`, `render_video`, `check_status`,
   `get_help`): use them. Nothing else to set up.
2. **The user can add an MCP server:** the remote server is `https://mcp.json2video.com/mcp` (sign-in with the
   JSON2Video account, no key to copy). In Claude Code:
   `claude mcp add --transport http json2video https://mcp.json2video.com/mcp`, then `/mcp` to sign in.
   Local alternative: `npm install -g @json2video/cli`, `json2video auth --api-key <key>`,
   `json2video mcp install claude` (or `cursor`, `vscode`).
3. **Plain HTTP:** send the key from the `JSON2VIDEO_API_KEY` environment variable in the `x-api-key` header to
   `https://api.json2video.com/v2`. See [references/api.md](references/api.md).

No account yet? A free key takes a minute:
https://json2video.com/get-api-key/?utm_source=agent-skill&utm_medium=skill&utm_campaign=json2video-skill. **Never** write an API key into
code, a movie JSON, a URL or a chat message; read it from the environment.

## 3. Workflow

1. **Agree on the brief.** Format (`instagram-story` = 1080x1920 vertical, `full-hd` = 1920x1080,
   `squared` = 1080x1080), rough length, language and voice, and where the pictures and clips come from.
   When the user is vague, a ~30-second vertical reel with photos, voice-over and subtitles is a good default.
2. **Write the movie JSON.** Start from the closest example in [references/examples.md](references/examples.md).
   Keep scenes short (3-6 s each, or let a voice element set the length). Scenes render in parallel, so many
   short scenes render faster than one long one.
3. **Validate before rendering.** MCP: `validate_movie`. Otherwise validate against
   https://json2video.com/docs/v2/movie-schema.json. Fix every error; a `400` from the API means invalid JSON.
4. **Check the cost.** Credits ≈ seconds of output. Tell the user the estimate before a batch or anything over a
   minute, and check the balance first (MCP `get_account`). Free accounts stop at 60 seconds per video.
5. **Render.** MCP `render_video` (pass a `client_request_id` so a retry does not render twice), or
   `POST /v2/movies`. A render takes from a few seconds to a few minutes.
6. **Wait for it.** MCP `check_status`, or poll `GET /v2/movies?project=<id>` every 5-10 seconds until
   `status` is `done` or `error`. In production, use a webhook instead of polling.
7. **Deliver.** Give the user the `url` (and show it with `show_video` if that MCP tool exists). Remind them the
   file is deleted after 7 days.
8. **Many videos?** Save the design as a template with `{{variables}}`, render one, get the user's OK, then
   render the rest with only the changing values. See [references/automation.md](references/automation.md).

## 4. Movie JSON in one minute

```json
{
  "resolution": "instagram-story",
  "scenes": [
    {
      "elements": [
        { "type": "image", "src": "https://cdn.json2video.com/assets/images/london-01.jpg",
          "resize": "cover", "position": "center-center", "zoom": 3, "pan": "right" },
        { "type": "voice", "voice": "en-US-AndrewMultilingualNeural",
          "text": "Three London views you should not miss." }
      ]
    }
  ],
  "elements": [
    { "type": "subtitles", "settings": { "style": "classic-progressive", "max-words-per-line": 3 } }
  ]
}
```

- The **movie** has `scenes` (required, played in order) and optional movie-level `elements` that span the
  whole video (background music, logo, subtitles).
- A **scene** has `elements`. Without a `duration`, it lasts as long as its longest element (here, the voice).
- Every **element** has a `type`: `image`, `video`, `text`, `audio`, `voice`, `subtitles`, `audiogram`,
  `component`, `html`. Elements are siblings inside `elements`; never nest one inside another. Later elements
  are drawn on top.

Full cheat sheet with the properties that matter: [references/movie-json.md](references/movie-json.md).

## 5. Rules that prevent most failed renders

- `resize: "cover"` alone pins the picture to the top-left corner. Always add `"position": "center-center"`.
- `subtitles` goes **only** in the movie-level `elements`, once per movie. Its `settings` is a closed list:
  colours are `word-color`, `line-color`, `outline-color` (there is no `color`), and `font-size` is a number.
  Styles: `classic`, `classic-progressive`, `classic-one-word`, `boxed-line`, `boxed-word`.
- Text element `settings` are CSS properties with CSS values: `"font-size": "64px"`, `"color": "#FFFFFF"`.
- Transitions go on the scene that is entering: `"transition": { "style": "fade", "duration": 0.5 }`. Use only
  documented styles (`fade`, `slideleft`, `wipeup`, `circleopen`, …); `zoomin` or `slide` are rejected.
- `zoom` is an integer from -10 to 10; `pan` is `left`, `right`, `top`, `bottom` or a corner such as
  `top-left`.
- Variables are `{{name}}`, with letters, numbers and underscores only, and need a value in `variables`.
- `resolution: "custom"` needs both `width` and `height`. Do not invent resolution names.
- Do not set `cache: false` unless the file behind a URL changed while the URL stayed the same.
- Media URLs must be public and direct (no HTML pages, no expired signed links). Mute a background clip with
  `"volume": 0` when a voice plays over it.
- Voice names: Azure voices look like `en-US-EmmaMultilingualNeural`; ElevenLabs voices are a name or a voice
  ID (`Rachel`, `Daniel`). Pick from the catalogue (MCP `get_help` with topic `ai-voices`, or
  https://json2video.com/ai-voices/); do not invent voice IDs.
- `fps` is accepted but every movie renders at 25 fps today. `draft` is ignored; the watermark depends on the
  plan.
- The request body can be up to 2 MB. Long signed URLs are what usually makes a movie big.

## 6. When a render fails

Read the `message` in `GET /v2/movies` (or the MCP result) first: it names the property that failed, such as
`scenes[1].elements[0].src`. Common causes, in order: a media URL that is not public or not a direct file, a
property in the wrong place (movie-level fields inside a scene, `subtitles` inside a scene), a voice that does
not exist, and a movie longer than the plan allows (free: 60 s). A `401` about credits or quota is final:
retrying fails the same way, so tell the user.

## References

- [references/when-to-use.md](references/when-to-use.md): JSON2Video vs Remotion, HyperFrames, FFmpeg and
  generation tools, with costs.
- [references/movie-json.md](references/movie-json.md): movie, scene and element properties that matter.
- [references/examples.md](references/examples.md): tested movie JSONs (narrated reel, template batch, video
  with music and text, webhook delivery).
- [references/api.md](references/api.md): REST endpoints, polling, errors, webhooks and exports.
- [references/automation.md](references/automation.md): templates, batches, and handing the video to n8n, Make
  or Zapier.
- Docs as Markdown: append `.md` to any docs URL, for example
  https://json2video.com/docs/v2/reference/json-syntax/movie.md
