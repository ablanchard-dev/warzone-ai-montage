<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/warzone-ai-montage-mobile.gif">
  <img src="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/warzone-ai-montage.gif" alt="Warzone AI Montage · Two film reels and a moving audio waveform" width="100%">
</picture>

<sub>[DXT Research](https://github.com/ablanchard-dev) &nbsp; / &nbsp; OpenCV · Whisper · FFmpeg &nbsp; · &nbsp; [3D animation](https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/853e09f7b20396080fbace644822a79ba9302100/assets/motion-hd/warzone-ai-montage.gif) &nbsp; · &nbsp; [Still image](https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/cd426122b922af6f1e0abc06374e0a621677ce43/assets/titanium/warzone-ai-montage.jpg)</sub>

[Installation](#installation) &nbsp; · &nbsp; [Usage](#usage) &nbsp; · &nbsp; [Limitations](#limitations)

**Work in progress.** Turn a folder of Warzone clips into a highlight reel. The default pipeline uses HUD kill banners and Whisper transcripts to locate events and reactions.

![Python](https://img.shields.io/badge/Python-3.11%2B-35353E?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-template%20matching-35353E?logo=opencv&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-render-35353E?logo=ffmpeg&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-35353E)

The target is a 30-second to two-minute edit with clear voices, background music and cuts timed to the beat. See the signal table below for optional features.

<details>
<summary><strong>From footage to a first cut</strong> · Diagram and example</summary>

```mermaid
flowchart TD
A[Gameplay footage] --> B[HUD banners]
A --> C[Whisper transcript]
B --> D[Rank moments]
C --> D
D --> E[FFmpeg edit]
classDef core fill:#191920,stroke:#FF509E,color:#FFF7FB
class E core
```

Mark a few highlights by hand in a clip you own. Run the [default pipeline](#usage) and compare the selected moments with your list. A voice near a kill can be a teammate reacting, especially on a mixed audio track.

**Suggested next check**  
Keep the clip fixed and enable one optional signal at a time. Count missed highlights and unwanted cuts separately. See the [roadmap](#roadmap) for planned features.

</details>

## How it works — fused signals

Out of the box (fresh clone), the pipeline runs **two** signals: red kill-banner
detection and Whisper voice. Two more are **opt-in** and noticeably improve the
selection once enabled.

| Signal | Method | Role | Status |
|---|---|---|---|
| Kill banner | Detects the red "ENEMY DOWN / ELIMINATED" banner flashing on the HUD (`killdetect.py`, no calibration) | Backbone signal: marks each kill, sound-independent | On by default |
| Voice / prox chat | Whisper transcription of the audio track | Boosts when a voice lands right before a kill (last words) or right after (reactions) | On by default |
| HUD template vision | Template matching (OpenCV) of the kill / knock / elimination icon | Extra precision once you generate your own templates | Opt-in (run `calibrate.py`; templates are not shipped) |
| Action density | Audio action-peaks (gunfire/explosions) clustered with kills | Adds multikill / 2v1 / 3v1 / wipe weight | Opt-in (set `audio.use_action_peaks: true`) |

The active signals are scored together, the best moments are kept, with an adaptive
clip length (a short no-scope, a long clutch). Victory detection can close the
montage too — see below.

```
   clips/ (multiple VODs)
        |
        v
 [ vision.py ]   [ audio.py ]   [ killdetect.py ]
  HUD template    peaks + voice   red kill banner
  (opt-in)        (peaks opt-in)  (default)
        \_____________|_______________/
                      v
                [ scoring.py ]   scoring + global selection
                      v
                [ montage.py ]   beat-synced cuts + ffmpeg render
                      v
                 montage.mp4
```

## Stack

- Python — modular pipeline (`wzmontage/`)
- OpenCV — kill detection via HUD template matching
- **RapidOCR — reads the HUD banner text. Strongly recommended, see below.**
- librosa / soundfile — audio action-peak analysis
- faster-whisper (optional) — prox-chat transcription
- pytesseract (optional) — victory-screen OCR
- FFmpeg — cutting, beat-sync and final render

> **Without `rapidocr-onnxruntime` the tool still runs, but blind.** The red HUD banner
> alone cannot tell a kill from a death: `ENNEMI ABATTU` (you downed someone),
> `COÉQUIPIER À TERRE` (a teammate went down) and `VOUS ÊTES À TERRE` (you died) are
> all red. Without OCR every banner counts as a kill, so **the montage can include your
> own deaths**, and knock/confirm cannot be told apart — which is what the "cut on the
> knock" rule needs. The fallback is deliberate (the tool must not crash) and now prints
> a warning at startup. Full dependency list with consequences: `requirements.txt`.

## System requirements

- ffmpeg + ffprobe (required)
- tesseract (optional, victory detection)

```bash
sudo apt install ffmpeg tesseract-ocr        # Linux
brew install ffmpeg tesseract                # macOS
# Windows: winget install Gyan.FFmpeg
```

## Installation

```bash
pip install -r requirements.txt   # includes faster-whisper (voice) and RapidOCR (banner text)
pip install pytesseract           # optional: victory detection
```

First run check without game footage: a clip with no kills stops with an explicit
"no moment detected" message; forcing a segment renders a real montage.

```bash
ffmpeg -f lavfi -i testsrc=size=1280x720:rate=30 -f lavfi -i sine -t 30 -pix_fmt yuv420p clips/test.mp4
python main.py clips --no-voice --add "test@5-15" -f vertical -o montage.mp4
```

## Usage

```bash
# Montage from a folder of clips + music
python main.py ./clips -m music.mp3 -o montage.mp4

# Without vision (if templates not created yet): audio + voice
python main.py ./clips -m music.mp3 --no-vision

# Without voice transcription (faster)
python main.py ./clips -m music.mp3 --no-voice
```

### Directing the edit

The automatic selection is a first cut. You correct it in words, then re-render (analysis is cached):

```bash
# Keep the last 17 s of a clip, drop a dead moment, open on the best fight
python main.py ./clips -m music.mp3 --add "clip3@last:17" --drop "clip1@40-55" --first "clip5@103-120"

# TikTok export: vertical, 45 s max, kill effects, music only
python main.py ./clips -m music.mp3 -f vertical --max-seconds 45 --fx --audio music
```

| Option | Effect |
|---|---|
| `--add` / `--drop` / `--first` | Force, remove or pin a segment (`clip@A-B` or `clip@last:N`), repeatable |
| `-f horizontal,vertical,square` | One render per format in the same run |
| `--max-seconds` | Hard length cap |
| `--speed 1.15` | Speeds up gameplay (the intro stays at 1x); does not shorten the montage |
| `--intro PATH` / `--intro-crop` | Intro clip kept at normal speed, optionally cropped (e.g. caster facecams) |
| `--fx` (= `--zoom` + `--sfx`) | Zoom punch and sound effect on detected kills |
| `--beat-fx` | Soft zoom pulses on the music beat (needs `-m` and `--zoom`) |
| `--layout facecam-top` | Vertical layout with the stream on top, gameplay below |
| `--transitions fade` | Transition between segments (default is a hard cut) |
| `--audio game\|mix\|music\|clean` | Game + prox-chat, game + music, music only, or silent for a TikTok sound |
| `--ending auto\|victory\|none` | How the montage ends |

Vertical TikTok format can also be set in `config.yaml` (`width: 1080 / height: 1920`).
Burned-in prox-chat subtitles: `output.subtitles: true` (Whisper required).

The pipeline runs out of the box with kill-banner detection + voice. HUD template
vision turns on once you create the templates (below) and the audio action-peak
signal turns on via `audio.use_action_peaks: true`; both noticeably improve the
selection.

Victory detection is **optional**: set `vision.detect_victory: true` in
`config.yaml` (needs tesseract) and `editing.ending: victory` to close the montage
on a win.

## Calibrating the kill templates

The kill icon depends on your resolution / HUD, so you capture it from your own clips, once.

```bash
# 1) Frame the area around the icon (check preview.png):
python calibrate.py clip.mp4 -t 73.5 -r 0.42 0.46 0.06 0.06

# 2) Save the template:
python calibrate.py clip.mp4 -t 73.5 -r 0.42 0.46 0.06 0.06 --save-template templates/knock.png
```

Create `templates/knock.png`, `templates/elim.png`, `templates/kill.png`, then set
the search area in `config.yaml > vision.search_region` (and `victory_region` for the #1 banner).

Templates are setup-specific: they are not versioned (`.gitignore`); everyone generates their own.

## Useful settings (`config.yaml`)

| Setting | Effect |
|---|---|
| `vision.threshold` | Lower = detects more kills (and more false positives) |
| `scoring.multikill_multiplier` / `wipe_multiplier` | Weight of big chains |
| `scoring.voice_kill_multiplier` | Importance of "last words" moments |
| `editing.beat_sync` | Aligns cuts to the music tempo |
| `editing.music_volume` / `game_audio_volume` | Music / voice balance |
| `editing.max_total_seconds` | Max montage length |
| `output.subtitles` | Burns in the prox-chat text |

## Architecture (`wzmontage/`)

| Module | Responsibility |
|---|---|
| `vision.py` | Template matching of the kill icon on the HUD |
| `killdetect.py` | Kill detection via the red elimination banner on the HUD (no calibration) |
| `audio.py` | Action peaks + spoken-segment detection |
| `scoring.py` | Moment scoring + global multi-clip selection |
| `montage.py` | Beat-synced cuts + FFmpeg assembly |
| `models.py` / `utils.py` | Shared types + helpers (ffprobe, I/O) |

## Limitations

- Single audio track: voice is detected but enemy / team can't be separated (the transcript helps in part).
- Templates are resolution-dependent: recreate them if you change settings.
- Whisper on game audio can produce imperfect transcriptions.
- This is a solid automatic first pass, to be refined by hand for polished content.
- For other players' clips: mind the rights on the source videos.

## Roadmap

- "Pure" 1vX via reading the HUD squad counter
- YOLOv8 model trained on the kill feed (alternative to templates)
- Speed-ramp / zoom + SFX on the kill frame
- Other games (Apex, Fortnite…) via the same modular pipeline

## License

MIT — see [`LICENSE`](LICENSE).

---

<a href="https://github.com/ablanchard-dev"><img width="100%" src="https://raw.githubusercontent.com/ablanchard-dev/ablanchard-dev/edb1c33353f4785d3991c06272c768fb8bdbb7b2/assets/motion-hd/signature.gif" alt="DXT Research · Alexandre Blanchard"></a>

[Profile](https://github.com/ablanchard-dev) &nbsp; / &nbsp; [DrDXT](https://github.com/ablanchard-dev/drdxt#readme) &nbsp; · &nbsp; [Lumenia](https://github.com/ablanchard-dev/lumenia#readme) &nbsp; / &nbsp; [All repositories](https://github.com/ablanchard-dev?tab=repositories)
