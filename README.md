# Recap Engine

![Recap Engine production pipeline](workflow-diagram.png)

Turns a movie + subtitle file into a ready YouTube recap video — scripted,
voiced, picture-synced and delivered with an editable project file you can
keep editing in CapCut.

## Download

Go to [Releases](https://github.com/shuvoah4/Recap_Engine/releases) and
download the latest `Recap_Engine_vX.Y.zip`, then unzip it. No Python
installation is needed — everything runs from the included
`recap-engine.exe`. See `HOW_TO_USE.txt` inside the zip for the full
step-by-step guide.

## How it works (high level)

1. **Setup** — the exe checks your PC and installs what it needs itself
2. **Script** — subtitles (yours, or extracted from the movie file itself)
   become a timed recap script with a source timecode on every line
3. **Voice** — narration is generated line by line and timed to the picture
4. **Sample approval** — you watch a 60-second sample and approve it first
5. **Full render** — the complete video is rendered and quality-checked
6. **Editable project** — you receive the clips, mastered voice, captions
   and an editable CapCut project (or an OTIO timeline) to finish yourself

You stay in control at the approval gates; the heavy lifting is automatic.

## Requirements

- Windows PC with internet (needed for the voice-generation step)
- The movie file (.mkv/.mp4/... any container ffmpeg can read) and,
  ideally, its subtitle file (.srt/.vtt)
- Optional: CapCut Desktop, only for the editable-project step

## License

© shuvoah4. All rights reserved. Personal use only — do not redistribute,
resell, or reverse-engineer the executable.
