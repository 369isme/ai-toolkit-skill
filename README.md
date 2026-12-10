# AI Toolkit Skill

One universal toolkit skill — 8 sources merged into 1 workflow.

Works in **Muse, Claude, ChatGPT, Gemini, Cursor**, not just Muse.

## What's inside?

| # | Part | Short description |
|---|--------|-----------------|
| 1 | Agent Operations | Keep AI work tidy long-term, check its own results, fix bugs, drop outdated rules |
| 2 | Video Pre-Production | Idea into script, storyboard, visual direction — 6 film-crew roles |
| 3 | Video Prompt | 6-part prompt template for Muse Video, join 10-second clips into 30 seconds+ |
| 4 | Short Animation | 8-step pipeline from idea to MP4, "The Last Lantern" example |
| 5 | FFmpeg Assembly | Join clips, cut, add audio, export MP4 — FFmpeg installed separately |
| 6 | WhisperX Subtitles | Speech into text + word-level timestamps + speaker separation — WhisperX installed separately |
| 7 | AI Team | Turn AI accounts into AI employees: scriptwriter, designer, researcher |
| 8 | Prompt Bank | 204-205 original Muse Video prompts from X, by category, ready to learn from |
| 9 | Auto-Clip (original addition) | Long video into vertical captioned clips, scheduled across many platforms |
| 10 | Miniature Diorama (original addition) | Miniature-diorama style like Pasar Pagi, no watermark, story moves forward |

## Original examples from the user's projects

Not from the source repos — this is what makes this skill different from the originals:
- Leo the Stickman Courier — 5 scenes, green cap + red scarf locked
- Pasar Pagi Miniature Diorama — 3 scenes, story moves forward
- Auto-Clip — long video into short captioned clips

## Workflow

```
Idea
 → Script & Storyboard (2)
 → 6-part Prompt (3 + examples from 8)
 → Generate & Animate (4)
 → FFmpeg Assembly (5)
 → WhisperX Subtitles (6)
 → Frame verification & defect loop (1)
 → Scale with a team (7)
```

## How to use

### In Muse
Paste this repo's link into a Muse chat, or copy the contents of `SKILL.md` into the chat. Follow Stages 1-10 in order. Ask for approval at key points before generating / rendering.

### In other AIs
Copy `SKILL.md` + the templates you need. The 6-part prompt template is the same for every video model — just change the generation model.

## Important to know

- **This is not a copy-paste of the 8 repos.** It is a cleanly written merged version, with the same functions and credits to the original sources in `CREDITS.md`.
- **FFmpeg and WhisperX are not included as code.** Both are tools installed separately on your computer.
- **muse4ai is a third-party application**, not from Meta.
- **No fake status.** Never write "Connected" or quota numbers that have not actually been verified.

## Repo structure

```
ai-toolkit-skill/
├── SKILL.md                  # master skill — read this first
├── README.md                 # this file
├── CREDITS.md                # 8 original sources + licenses
├── LICENSE                   # MIT
├── templates/
│   ├── naskah-storyboard.md
│   ├── video-prompt-6-bagian.md
│   ├── mega-prompt-animasi.md
│   └── checklist-verifikasi.md
├── references/
│   ├── 01-operasi-agen.md
│   ├── 02-pra-produksi-video.md
│   ├── 03-prompt-video.md
│   ├── 04-animasi-pendek.md
│   ├── 05-rakit-ffmpeg.md
│   ├── 06-subtitle-whisperx.md
│   ├── 07-tim-ai.md
│   ├── 08-bank-prompt.md
│   ├── 09-auto-clip-auto-post.md
│   └── 10-diorama-miniatur.md
└── examples/
    ├── contoh-alur-30-detik.md
    ├── contoh-auto-clip.md
    ├── contoh-leo-stickman.md
    └── contoh-pasar-pagi.md
```

## Credits

See `CREDITS.md` for the 8 source repos, their authors, and their licenses.

## License

MIT — see `LICENSE`.
