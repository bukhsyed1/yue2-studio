---
name: yue2-studio
license: MIT
description: "Generate songs with YuE2 Studio — the local, open-weight lyrics-to-song app (M-A-P YuE2-3B) on Syed's RTX 4090 machine. Use for the YuE2 formula (style + lyrics → editable ABC score → 48 kHz audio), access over Tailscale/MCP, model sets, token/duration math, the ending fix, LoRAs and sliders, the built-in LoRA trainer, and the worked recipes for Talia Ash, deep house, afro house, and Viking wordless chant. Not for Suno generation (see suno-songwriter) and not for the ComfyUI YuE2 workflow — the Studio is a separate app with its own engine, models, and settings."
---

# YuE2 Studio

Local lyrics-to-song generation with the open-weight M-A-P YuE2-3B model, run in the
YuE2 Studio app on Syed's Windows machine (RTX 4090, 24 GB VRAM). Free and unlimited
— no credits, no cloud — but the model has its own habits: it writes an editable
score first, it pads intros, it paraphrases lyrics, and it stops mid-song if the
token budget runs out. This skill is the formula, the access route, and the
fixes that are proven in-house.

## Status of this skill — read first

- **Installed version verified in-house: 3.8.3** (read-only MCP sweep, Nov 20, 2026).
  The settings research was written against the upstream repo at 4.1.0 (latest
  2026-11-16); the deep-house research (Nov 22) cites 4.1.1 on the project page
  and 3.8.5 as the long-song seam fix. Version-dependent details in this skill
  (trainer presets, LoRA weights −10…+10, Keep-models-loaded, KV cache) are
  marked where they depend on the version — **verify live on first connect**
  before trusting them against 3.8.3.
- **Machine name is unsettled in the notes:** Nov 19–20 reports call it LPVR;
  the settings reference says Syed corrected the name to LPPC. The stable
  identifier is the Tailscale IP **100.65.148.74**. Use the IP, not the name.
- **Most in-house YuE2 takes were made in ComfyUI, not in the Studio.**
  The sample takes (takes 1–3) and the Talia "I Never Backed Down" takes 2–3
  ran through ComfyUI's native YuE2 nodes. What the Studio itself has provably
  generated in-house: afro house "Golden Hour" (122 BPM) and "Fire on the
  Frozen Shore" (Viking wordless chant). The Studio recipes in §8 are adapted
  from ComfyUI-proven settings — the Studio equivalents have not all been run
  yet. The Nov 20 Studio sweep was read-only: no generation, no training, no
  installs.
- **Install steps are NOT YET VERIFIED** — see §3. No in-house install
  walkthrough exists. Do not present an install procedure as tested.

## 1. Which "YuE2 Studio" is installed — identify first

There are **three different projects** called YuE2 Studio. Confirm by what is
actually on the machine before doing anything else.

| # | Project | What it is | Port | How to tell |
|---|---|---|---|---|
| **1 — the installed one** | **timoncool/YuE2-Studio** (upstream; SkySlider/YuE2-Studio is a fork of it) | Native Windows app: Tauri window + Rust/Axum service, built on yue2.cpp (native C++/CUDA port). No Python in the runtime path. 162 MCP tools — an agent drives the whole studio. | **8791** (MCP at `http://127.0.0.1:8791/mcp`) | `YuE2-Studio.exe` in `%LOCALAPPDATA%\YuE2 Studio\`, or a portable folder. First screen offers model-set download. |
| 2 | vrgamegirl19/Yue2_Studio | Python web studio (HTML/CSS/JS + Python engines). This is the one that literally *is* a web app. | **7862** (`http://127.0.0.1:7862`) | `Start Yue2 Studio.bat` / `launch_studio.py` in the install folder. |
| 3 | OpenSuno-YuE2 (victorcampeanu) | Python web studio, similar to #2. | **7862** | `Launch Studio.command` / `.ps1` scripts; opensuno.org. |

Verified on Syed's machine: **#1, version 3.8.3**, portable install, data dir
`Z:\SongsProject\YuE2 Studio Nvidia\data` (Nov 20 sweep). Engine yue2-cpp,
ready, engine catalog version `ec43393 (2026-10-26)`.

If the machine instead shows `Start Yue2 Studio.bat`, it is #2 — stop, the
settings in this skill do not apply. Differences for #2 are in §10.

## 2. What YuE2 is, and how a song is made (the formula)

YuE2 is an open-weight 3B lyrics-to-song model from M-A-P (m-a-p/YuE2-3B,
Sep 2026). It turns a style prompt + section-tagged lyrics into a complete
song with vocals, 48 kHz stereo. Code Apache-2.0; weights CC BY-NC 4.0
(see §11 for the licence question).

**The two stages — this is the whole formula:**

1. **Score stage (AR/planner):** the model writes an ABC-notation score —
   melody + chords — from the style + lyrics. You can read it, edit it (MIDI
   editor / piano roll), and re-render from it without recomposing.
2. **Sound stage (NAR/flow-matching):** the score is performed into 48 kHz
   stereo audio (32-bit float internally, encoded to 24-bit FLAC by default).

Every track keeps its request **and** its audio codes, so it can be re-rendered
bit-for-bit, or with a new sound seed / more steps / another format, without
composing again.

**Speed on the RTX 4090** (author's numbers, Q8_0 set): 1-min song in 20 s,
4-min in 54 s, 10-min in ~3 min; the card holds 5–8 GB while working. A
20-track album with 4–8 takes per track is a few hours of unattended
rendering, not days.

**YuE2 Studio vs ComfyUI YuE2 — same base model, different everything else:**

| | ComfyUI (used Nov 19–20) | YuE2 Studio (#1) |
|---|---|---|
| Engine | PyTorch safetensors (`yue2_3b_int8_convrot` / `yue2_3b_bf16`) via native ComfyUI nodes | **yue2.cpp** — native C++/CUDA, GGUF quants, `yue-server.exe` on `127.0.0.1:18087` under the Studio service |
| Model files | `G:\ComfyUI Models\models\checkpoints\` | Its **own** folder: `<studio folder>\data\models\yue2-cpp\` (or `%LOCALAPPDATA%\YuE2 Studio\models\yue2-cpp\`). ComfyUI's safetensors are NOT reused for generation. |
| Duration control | `max_duration` seconds (node default 360, max 900) | **Maximum tokens** for the audio codes. No seconds field. See §5. |
| Max song | 900 s cap in the node | **10 minutes** (600 s) |
| Extras | none | Editable score/sheet music, covers (SheetSage2), stems (HT-Demucs), MIDI, karaoke timing, video clips, audio processing (noise reduction, Spectral Lifter, vocal naturaliser, VST3, mastering to a reference), export at loudness targets (−14 LUFS streaming), LoRA training, 162-tool MCP server |

**No voice cloning anywhere in YuE2.** There is no reference-voice or
singer-ID input. The voice comes from the style sentence, the lyrics, and (at
most) a LoRA trained on songs. See §7.

## 3. Access — how to reach the Studio, and how to install it

### 3.1 Launch (on Syed's machine, Windows)

```powershell
# Normal (window visible):
"%LOCALAPPDATA%\YuE2 Studio\YuE2-Studio.exe"

# Headless (tray icon only, no window) — the way to run it for remote/agent work:
Start-Process "$env:LOCALAPPDATA\YuE2 Studio\YuE2-Studio.exe" -ArgumentList '--headless' -WindowStyle Hidden
```

- MCP is live as soon as the window (or headless process) is up:
  `http://127.0.0.1:8791/mcp` (Streamable HTTP). First call is always
  `studio_status`; the skill it serves is at resource `studio://skill`
  (same text as `docs/mcp-skill.md` in the repo).
- **Idle shutdown:** a headless studio stops itself after **10 idle minutes**
  with no agent calls and nothing at work. For a remote session set
  `YUE_STUDIO_IDLE_SHUTDOWN_S` (e.g. `86400`) in the environment before
  launching. `--stop` ends it (not while the window is open or work is running).
- First start offers the model-set download; it fetches only what is missing
  and resumes if interrupted. All data (models, songs, settings, logs) lives
  beside `YuE2-Studio.exe` (portable) or `%LOCALAPPDATA%\YuE2 Studio\`.

### 3.2 Remote access — the built-in way (v3.1.0+)

Settings → Appearance → **"Access from the network"** (OFF by default).
When ON, the service listens on the network and serves the studio itself in a
browser; **the access key is shown in the settings and asked once**.
A tunnel or proxy on the same computer needs the key too. It can also be
turned on from a browser on the studio's own computer, or by hand in
`studio-settings.json` (a key is generated at startup if none is set).
MCP tools: `network_access_get`, `network_access_set`.

So the remote path is: **Syed turns network access ON → copies the key →
Roman connects from this VM to `http://100.65.148.74:8791/mcp` (or the
studio in a browser at `http://100.65.148.74:8791`) with the key.**
No port forwarding, no router changes — Tailscale already connects the two
machines. Verified Nov 20: network access was ON in practice — the read-only
sweep connected remotely with the access key (note: `network_access_get`
itself errors over MCP due to an axum ConnectInfo quirk, so the state was
not read from that tool).

### 3.3 Fallback: Tailscale Serve (if network access is off, or for Studio #2)

On Syed's machine (PowerShell/CMD, Tailscale client already installed):

```powershell
tailscale serve --bg --https=443 http://127.0.0.1:8791   # Studio #1 (MCP/UI)
# or: tailscale serve --bg --https=443 http://127.0.0.1:7862   # Studio #2 (web UI)
tailscale serve status    # shows the URL
```

- Reachable tailnet-only at `https://<machine>.<tailnet>.ts.net`
  (auto HTTPS cert, no public exposure). **Do NOT use `tailscale funnel`** —
  that is public internet.
- Requires MagicDNS + HTTPS certificates enabled for the tailnet (Tailscale
  admin console → DNS). Stop with `tailscale serve --https off`.
- **Note:** for Studio #1, Serve does NOT bypass the studio's own key —
  "a tunnel or proxy on the same computer needs the key too" — so network
  access must still be ON and the key supplied. For Studio #2 (loopback-only,
  no built-in network mode), Serve is the way in.

### 3.4 Antigravity in this picture

Antigravity (on Syed's machine) can start the Studio headless and act as the
MCP agent (the Studio's MCP skill lists Antigravity among supported CLI
agents, and the Studio can use a connected agent as its writing assistant:
Settings → Models → Agent (MCP)). Either Syed runs Antigravity as the local
agent, or Roman connects remotely over the Tailscale IP + key — both go
through the same `127.0.0.1:8791/mcp` endpoint.

### 3.5 Install / setup — NOT YET VERIFIED

No in-house install walkthrough exists for this Studio. What the sources do
establish:

- Source: https://github.com/timoncool/YuE2-Studio (README, releases,
  `docs/mcp-skill.md`). The installer is the Windows app; the window runs on
  Edge WebView2 (the installer fetches it).
- **WebView2:** if the installer fails with error **0x80040902**, install the
  WebView2 Evergreen Standalone x64 from Microsoft first, then re-run the
  installer.
- **First engine start needs internet:** on NVIDIA it downloads
  `cublas64_13.dll` + `cublasLt64_13.dll` (391 MB zip from NVIDIA) once.
  Behind a proxy, drop the two DLLs from the archive's `bin\` folder next to
  `yue-server.exe`. (Everything else — ggml DLLs, VC++ runtime — ships
  inside the app; nothing is installed into Windows.)
- **CUDA 13 needs driver 580+** (Turing and newer — the 4090 qualifies);
  the CUDA 12 build is picked for drivers 525–579. If the Studio ever
  starts the wrong build, check the driver version first. (Syed's machine:
  CUDA 13, driver 621, per the Nov 20 sweep.)
- First start offers the model-set download (§4); it fetches only what is
  missing and resumes if interrupted.
- **Not yet verified:** the exact installer download page and file name, the
  step-by-step first-run screens, and whether the portable or the
  `%LOCALAPPDATA%` install is the one to choose on a fresh machine. Confirm
  from the repo README/releases at install time — do not guess.

## 4. Model sets

The Studio downloads **model sets** (backbone + VAE + SheetSage2 transcriber +
decoder companion). It detects the card and preselects a set; the download is
always the user's decision; files are SHA-256-checked against pinned
Hugging Face revisions.

| Set | Backbone | Total download | Needs | On the RTX 4090 |
|---|---|---|---|---|
| **Full native — BF16** (recommended) | `YuE2-3B-BF16.gguf` 6.67 GB, original weights | **9.9 GB** | 12 GB VRAM+ | Best quality; fits easily (card holds 5–8 GB while working) |
| Quality — Q8_0 | `YuE2-3B-Q8_0.gguf` 3.55 GB, near-lossless | 5.1 GB | 8 GB+ | Author's benchmark set (3:38 song in ~46 s) |
| Balanced — Q6_K | 2.74 GB | 4.3 GB | 7 GB+ | — |
| Light — Q5_K_M | 2.44 GB | 4.0 GB | 5.5 GB+ | — |

- VAE is `YuE2-Vae-F32.gguf` (506 MB) in every set; SheetSage2 + MERT-v2
  (transcriber, for covers) is included; decoder companion
  `nar_lora_joint_v9.safetensors` (134 MB) ships in every set.
- **Recommendation: Full native BF16.** The 4090 has 24 GB; there is no
  reason to quantise. If it is not downloaded yet, Q8_0 is a fine stopgap
  (near-lossless, and the set the author's 4090 timings were measured on).
- Verified installed (Nov 20 sweep, active profile `native`): BF16 backbone
  (`YuE2-3B-BF16.gguf`, 7.17 GB on disk) active; Q8 backbone also installed
  (3.8 GB); VAE F32, SheetSage2 F32, MERT F32, companion `nar_lora_joint_v9`
  all installed.
- **Do not confuse the files:** the ComfyUI full model
  (`yue2_3b_bf16.safetensors`, 7.8 GB) is a **different file** from the
  Studio's BF16 GGUF set — the Studio downloads its own 9.9 GB set. The two
  do not share weights. (Exception: the **trainer** reuses
  `yue2_3b_int8_convrot.safetensors` — the file already on disk for ComfyUI.)
- Community models (same menu): **Ruach Studio presets** — `models_preset
  ruach` installs their fine-tune + YuE2-VAE-RS x3 decoder in one step; plus
  six IRA/IRAE merges (Q8_0 3.8 GB / Q6_K 2.9 GB), incl. IRAE (adds
  monsterovich's Epic Trailer) and IRAE-IR (Industrial Rock). A YuE2-3B
  fine-tune in GGUF can also be dropped into `models\yue2-cpp\own\` and used
  as the backbone.

## 5. Duration — the token math (there is no seconds field)

**There is no seconds/duration field in Studio.** Length is capped by
**maximum tokens for the audio (semantic) codes**: the model emits codec
tokens at a fixed **25 tokens per second of audio**. So:

| Wanted ceiling | Audio max tokens |
|---|---|
| 240 s (4:00) | 6,000 |
| 300 s (5:00) | 7,500 |
| 360 s (6:00) | 9,000 (= released-config default) |
| 600 s (10:00) | 15,000 (= Studio maximum) |

The ABC planner has its own max tokens (default 4,096) — leave it alone.
In Studio #1 these live in Advanced / engine options (`engine_options_get` /
`engine_options_set`, `song_defaults` via MCP). In Studio #2 the fields are
named `max_tokens` under "Audio token sampling" (default 9,000) and "Symbolic
planner" (default 4,096).

### Syed's BPM formula — and why it underestimates

Beat = 60 / BPM; bar (4/4) = 4 × beat; one sung line ≈ 2 bars. For
"I Never Backed Down" at 130 BPM: beat 0.462 s, bar 1.85 s, one line ≈ 3.69 s;
36 lines ≈ 133 s of vocal + 40–70 s planner padding (intro, interludes,
outro tail) + 30 s breathing room ≈ 205–235 s by the formula → cap 240 s
(6,000 tokens).

**The formula underestimates — trust the observed numbers, not the formula.**
The Nov 20 ComfyUI run of this exact 36-line sheet hit a 300 s cap exactly
(5:00, cut off mid-chorus). The planner paces lines slower than the BPM math
assumes (6–9 s sung lines, ~20 s intros, repeated choruses, long
instrumental gaps). For this sheet use **9,000 tokens (360 s)** as the working
setting — 7,500 is exactly what the planner wants and risks truncation. If a
take still lands exactly on the cap, go to 12,000–15,000 tokens or trim the
sheet (drop Verse 3 or one chorus repeat). The cap is a ceiling, not a
target: a good take ends on its own well under it.

**Diagnostic: if the file's duration equals the cap to within a few ms, it
was truncated.**

## 6. Settings reference

### 6.1 Create-form fields (what you type per song)

| Field | What it does | Rules / limits |
|---|---|---|
| **Title** | Track name in the library. | Short, no quotes. |
| **Style** | The *only* sound control: language, genre/era, vocal, instruments, mood, production, BPM — in that order, one English sentence. | Up to ~2,000 chars (guide value). **Keep it SHORT** — style + lyrics + score share the model's context, and a long style eats the token budget that should go to the music. No artist name, no song title, no key, no time signature. No negative prompt exists (the CFG negative branch is fixed: same prompt with style/lyrics removed). |
| **Lyrics** | The words, in tagged sections. | Tags (only these — an unknown tag gets **sung**): `[Intro] [Verse] / [Verse N] [Pre-Chorus] [Chorus] [Post-Chorus] [Bridge] [Interlude] [Instrumental Break] [Outro]`. One tag per line, blank line between sections. 2–3 sung words/sec; lines 6–12 syllables. **Repeat the chorus text in full every time** (never "x2"). Always end with an explicit `[Outro]`. A tag with no lines under it is an instrumental section. Tags can carry directions: `[Chorus – fierce belting with growls]`, `[Outro: strings]`. Up to ~5,000 chars (guide value). |
| **Mode (`cot`)** | How much score planning happens. | `full` = melody + chords (default, best structure). `melody` = melody only, looser harmony, good for vocal-led songs. `off` = no score, straight to audio, fastest — lyrics still required. Cover/hum jobs fix the mode themselves. |
| **Voice field** | Vocal register/gender selector in the form (added 3.4.0 — version-dependent, verify on 3.8.3). | Sets the vocal the model aims for; the style sentence still carries the delivery detail. |
| **Tempo field** | BPM selector in the form (added 3.4.0 — version-dependent). | The style sentence's `N BPM` is what lands in the score's `Q:` field in `full` mode; the field and the sentence should agree. |
| **Instrumental** | Song with no vocals. | A fully instrumental song is tags with no lines; name what plays in the tag suffix (`[Intro: Piano]`). |
| **Transpose** | Shifts the generation by −24 to +24 semitones. | Per-song; useful if a take sits in the wrong register. |
| **LoRA slots** | One or more adapters, each with its own strength for Composition and for Sound. | See §7. Trigger word goes into the style automatically when a LoRA is picked in the form. |
| **Count / batch** | How many takes of the same request. | Songs land one by one; a stopped request keeps the songs it finished. |
| **Cover prompt** | Cover art prompt for the track. | Only draws a cover if an image model is set up (OpenRouter key); otherwise the prompt is kept and no cover appears. |

### 6.2 The seven sampling knobs — per stage (score AND audio codes)

The Studio exposes all seven knobs **separately for the score stage and the
audio-code stage**. Defaults below are the ComfyUI-verified values cross-checked
against the GRVL LoRA card and the M-A-P guide. **Live values differ in
places** — the Nov 20 sweep read the actual `song_defaults` on 3.8.3 (noted
below); read them live on first connect (`song_defaults`,
`engine_options_get`) and correct this table if they differ again.

| Knob | What it does | Default | When to change it |
|---|---|---|---|
| **Temperature** | Randomness of sampling. Higher = more surprising; lower = safer, can get repetitive. | Score (ABC) **0.7**; audio codes **1.0** | Score temp up (0.8–0.9) if every take plans the same melody; down (0.5–0.6) if the score wanders. Audio temp is the main "different take" lever alongside seed — leave at 1.0 unless takes are mushy (down) or samey (up). |
| **Top-p** | Nucleus sampling: only tokens totalling this probability mass are considered. | **0.95** both stages (live on 3.8.3: ABC top_p **0.9**, semantic 0.95) | Down to 0.9 if the vocal mumbles/garbles words; up to 0.98 if the delivery feels stiff. Small moves only. |
| **Top-k** | Only the k most likely tokens are considered. | **100** both stages (live on 3.8.3: ABC top_k **30**, semantic 100) | Rarely touched. Lower (40–50) to tighten a wandering vocal; leave at 100 otherwise. |
| **Repetition penalty** | Penalises tokens already generated — stops the model looping a phrase/progression. | **1.2** both stages (live on 3.8.3: ABC rep penalty **1.005**, semantic 1.2) | Up (1.25) if a take loops one chord progression or repeats a lyric line unprompted. Down toward 1.1 if the song feels choppy or drops words. |
| **Rep-penalty window** | How many recent tokens the penalty applies to. | Live on 3.8.3: ABC window 100, semantic window 50 | Leave at default unless a take loops late in the song (widen) or stutters early (narrow). |
| **Min tokens** | Minimum audio-code tokens before the song is allowed to end. | **Empty (= model ends the song itself)**. Live on 3.8.3: ABC min 32, semantic min 200 | **Leave empty / do not raise it.** A min at ≥90% of the max is flagged in 4.0.0+: the model finishes the lyrics, then fills the rest with near-silence and gets cut at the limit. That is the opposite of a clean ending. |
| **Max tokens (audio)** | **The duration cap.** 25 tokens = 1 s. | 9,000 (= 360 s) in the released config; Studio maximum 15,000 (= 600 s). Live on 3.8.3: semantic max 9,000, ABC max 4,096 | **This is the ending fix.** Set it as headroom above what the planner wants, never as a target. See §5. |

### 6.3 Guidance, flow steps, seeds

| Setting | What it does | Default | When to change it |
|---|---|---|---|
| **CFG / guidance scale (`cfg_scale`)** | How hard the model must follow the style + lyrics. | **1.0** (live on 3.8.3: `cfg_scale: -1` = auto) | 1.5–3 for stronger adherence to tags/lyrics (costs ~2× semantic time). **Above 5 degrades.** Range 0–20. If words are dropped or the chorus comes out wrong, try 1.5 before anything else. |
| **Flow-matching steps** | Solver steps that render the sound from the score. More = finer sound, slower. | **32** (midpoint solver default) | GRVL card uses 32. Raise to 64 for a final re-render of a keeper take (the Studio supports re-rendering a track with more steps without recomposing). The AB2 solver does ~1 step per network evaluation instead of 2 — about twice as fast at the same steps; midpoint stays the default. |
| **Score seed + sound seed** | The two seeds: one for the composition, one for the performance. | Random per take (live on 3.8.3: seeds −1 = random) | **New seed per take, always.** Same seed on a different KV-cache type gives a different song, so seeds are not a replay guarantee across settings — but a track's saved request + audio codes *are* an exact replay (re-render bit-for-bit). |
| **Peak normalisation** | Normalises the rendered audio's peak. | On (default per README) | Leave on; loudness for release is set at export (§6.5), never in generation. |

### 6.4 Score controls (after the model writes the score)

| Control | What it does | When to use it |
|---|---|---|
| **Compose score first** (`score_compose`) | Writes only the score from style + lyrics, no singing yet. Read it, fix it, then create. | When a take's melody is wrong but the lyrics are right — fix the notes instead of re-rolling. |
| **Harmony** | `strength` ~6–10 breaks a looped chord progression; `follow_lyrics: true` holds the score to the lyric sections in order; `section_strength` gives each section its own opening; `outside_bonus` brings in chords outside the key. Ignored if you supply your own `abc`. | First fix for "every take sounds the same harmonically" — before touching temperature. |
| **Chord bed** (`score_chord_bed`) | A score of chords over rests, written at once in your tempo/key/meter, one section per lyric tag. With words, the model writes the melody over those chords; without words it plays the bed as it stands. | Locking a song to a specific chord progression / key. |
| **Continue from opening** (`abc_continue`) | The abc is only an opening (a hum, a MIDI melody) and the model writes the rest of the song on from it. | Seeding a song from a hummed/played hook. |
| **Edit score (MIDI editor)** | Piano roll: notes, chords, sections, tempo/key/meter; MIDI grid + octave controls; transpose −24…+24 semitones; move the voice an octave up/down; hand the voice's notes to an instrument (`score_instrumental`). | Fixing a wrong note, moving the vocal into Talia's register, making an instrumental version. |
| **Batch score-plan selection / chord mirroring** | Pick one score plan for several takes; mirror chords across repeated sections. | Keeping repeated choruses harmonically identical. |
| **Extend / Re-render** | Composes on from the track's last frame by 15 s–2 min; with a score, each section's words wait until the score reaches it. | **The Studio-native rescue for a truncated take** — extend instead of re-rolling from scratch. |
| **Keep / Words lyric preservation; exact checkpoint tokens** | Locks the lyrics as written and replays the exact tokens of a checkpoint. | Fighting lyric drift (see §9). |

### 6.5 Output, stems, export

| Setting | What it does | Default / recommendation |
|---|---|---|
| **Render format** | Engine renders 32-bit float; the Studio encodes it once, changing nothing. | **24-bit FLAC (libFLAC) by default.** MP3 via LAME when chosen. (Live on 3.8.3: output default mp3 128 kbps — change to FLAC for keepers.) |
| **Export for release** (song menu → Export; MCP `song_export`) | Writes a *new* file — WAV 16/24/32-bit float, FLAC 16/24, MP3 128–320 kbps, at its own rate or 44.1/48/88.2/96 kHz — brought to a loudness target: **−14 LUFS streaming, −16 Apple Music/podcasts, −23 broadcast**, under a true-peak ceiling. No limiter; a report shows loudness/peak before and after. The library song is untouched. Same window gives the song's MIDI (whole score, or lead/voice/chords alone) and an Ableton Live 12 project (song + stems + MIDI on tracks, zipped). | Export at **−14 LUFS** for streaming/YouTube. |
| **Stems** | HT-Demucs, 6 stems on the GPU: drums, bass, other, vocals, guitar, piano. Mel-Band RoFormer also available. Stem mixer: mute/solo/volume/pan/loop per stem. | Split the keeper take for DAW work / vocal-only checks. |
| **Vocals-only render** | Native HT-Demucs vocals-only as MP3 or 32-bit WAV. | Use to check lyric completeness without the band masking words. |
| **Karaoke** | Word-level LRC, aligned by Parakeet (Ultra) or Whisper — now CrisperWhisper 2.0 turbo. Your lyrics are kept; only the timing is borrowed. | Generate karaoke on the keeper to verify what was actually sung, and when. |
| **Covers** | SheetSage2 transcribes a recording into a score; YuE2 sings that melody in your style. | Copies the **melody**, not the voice. Useful for "sing this Talia melody as a new track", not for cloning her voice. |
| **Audio processing** | Noise reduction, Spectral Lifter, vocal naturaliser, your own VST3 chain, mastering to a reference track. | Cheapest grit: saturation/EQ VST on a finished take before retraining anything. |

### 6.6 Engine / model settings (Settings → Models, Settings → Local engine)

| Setting | What it does | Recommendation for the 4090 (24 GB) |
|---|---|---|
| **Model set** | Backbone + VAE + SheetSage2 + decoder companion. Full native BF16 = 9.9 GB; Quality Q8_0 = 5.1 GB; Balanced Q6_K = 4.3 GB; Light Q5_K_M = 4.0 GB. The Studio detects the card and preselects a set; download is always your decision; files SHA-256-checked against pinned HF revisions. | **Full native BF16.** No reason to quantise on 24 GB. Q8_0 is a fine stopgap if BF16 is not downloaded yet. |
| **Your own / community model** | A YuE2-3B fine-tune in GGUF dropped in `models\yue2-cpp\own\` sings in place of the set's backbone (with the set's VAE). Community list includes Ruach Studio's merges (Q8_0 3.8 GB / Q6_K 2.9 GB). | See §7.4 — the Ruach preset and IRAE-IR (Industrial Rock) are the off-the-shelf "heavier" options. |
| **Ruach Studio preset** (`models_preset ruach`) | One step installs Ruach's RS-TW 2.0 fine-tune (both halves re-taught on ~109k tracks) + their YuE2-VAE-RS x3 decoder. Keeps the 10–16 kHz band at source level (the stock VAE loses 1.6–1.9 dB there), adds nothing above 20 kHz; about half the stray tones of stock in their measurements. **Catches:** a LoRA trained on stock does **not** carry over to the fine-tune; slightly more misheard words (23.0% vs 20.0%); decoder takes 4 GB VRAM while decoding (vs 2.5 GB). | Try *after* the stock-BF16 baseline, not before. Do not combine with the Talia LoRA. |
| **Decoder companion** (`nar_lora_joint_v9`, 134 MB, in every set) | Mothersuperior's decoder adapter. Merged on **Auto** only under a LoRA trained in the Studio; otherwise the song is decoded by the checkpoint alone. On/Off force it either way. | Auto (default). |
| **Keep models loaded** (4.0.0 — version-dependent, verify on 3.8.3) | Auto / Yes / No. Auto keeps both halves + VAE on the card when a full-context cache per track + 2.5 GB reserve fit — on a 24 GB card it keeps either set, so the next song starts fast. Models unload before stems/MIDI/karaoke/assistant work and after 10 min without a song. | Auto. (Live on 3.8.3: `keep_loaded: false` — model unloads between jobs; first generation after idle will reload.) |
| **KV cache** (4.0.0 — version-dependent) | Auto / F16 / Q8. Auto takes Q8 when F16 + full context does not fit. Q8 halves cache memory (a 600 s BF16 song peaked 1.3 GB lower, ~same time). **Same seed on another cache type gives another song** — the song's parameters record which cache was used. | Auto. If words turn to meaningless syllables in the second half of a song, try flash attention Off first (see below), then check the cache. |
| **Flash attention** (4.0.0 — version-dependent) | Auto / On / Off. Auto is On again on RTX 50; on the 4090 it is on by default. | Auto. **If words dissolve into syllables in the second half, choose Off** (author's own advice). Live on 3.8.3: flash attention on. |
| **Chunk overlap** (4.0.0 — version-dependent) | 0–45 s of re-heard audio at the seam when a long song is rendered in chunks. | Leave default; only touch if a long song has a level dip after a seam. (3.8.5 fixed an audible seam where long songs' chunks meet — worth updating past 3.8.5 before an album run.) |
| **Engine port** | The engine (`yue-server.exe`) listens on 127.0.0.1:18087; if the port is taken (Hyper-V/WSL/Docker) the Studio picks a free one and logs it. | Nothing to do unless songs fail with a bind error. |
| **GPU choice** | Settings → Engine picks the card when there are two or more NVIDIA cards. | One card — nothing to set. |

## 7. Voice / style control — LoRAs, sliders, and the trainer

### 7.1 What a YuE2 LoRA is

YuE2 has two halves, and a LoRA can patch either or both:

| Half | Nicknames in the ecosystem | What it changes |
|---|---|---|
| **AR — autoregressive planner** | "Composition", "Writes", `strength_clip` (ComfyUI), the score-writing half | How the song is **written**: melody, chords, structure, vocal lines. |
| **NAR — flow-matching decoder** | "Sound", "Renders", `strength_model` (ComfyUI), the sound half | How the song **sounds**: timbre, production, vocal texture. |

A LoRA file usually patches **both halves** (e.g. GRVL: "each file patches
both halves"), but the Studio lets you set the two strengths separately — so
you can keep the writing at half strength while the sound runs full, or vice
versa. A **LoKr** is the same idea with a Kronecker-factored adapter (the
Studio's trainer produces LoKr). The Studio refuses DoRA and LoHa files by
name instead of playing them wrong.

Two file layouts exist for the same weights: **ComfyUI fused**
(`qkv_proj`/`gate_up_proj` + `.alpha`) and **engine-unfused**
(`{q,k,v,o}_proj`, `{gate,up,down}_proj` `lora_A`/`lora_B`). The Studio takes
the engine layout; `lora_export_comfyui` converts a Studio-trained LoRA into
one ComfyUI file (both halves in one).

### 7.2 What is installed on Syed's machine (verified Nov 20, 2026)

**33 adapters total: 1 trained (Talia), 14 style LoRAs, 1 composition, 1
artist, 16 sliders. All catalog entries installed; nothing pending.**

| id | kind | trigger | slots | stored scale |
|---|---|---|---|---|
| talia-ash-01a19df1 | trained | talia_ash | ar + nar | — (none stored) |
| yue2-bulgarian-voices | style | blgr | ar + nar | 1.0 / 1.0 |
| yue2-canzone-italiana | style | cnzn | ar + nar | 1.0 / 1.0 |
| yue2-chanson-francaise | style | chnsn | ar + nar | 1.0 / 1.0 |
| yue2-dark-sufi | style | drksf | ar + nar | 1.0 / 1.0 |
| yue2-dreampop | style | sv_dreampop | ar + nar | 1.0 / 1.0 |
| yue2-epic-trailer | style | — | ar + nar | 0.5 / 0.375 |
| yue2-folk-troubadour | style | trbdr | ar + nar | 1.0 / 1.0 |
| yue2-industrial-rock | style | — | ar + nar | 1.0 / 0.5 |
| yue2-instrumental | composition | — | ar only | 1.0 |
| yue2-melodic-death-metal | style | deathmetal | ar only | 1.0 |
| yue2-militant-reggae | style | mltnt | ar + nar | 1.0 / 1.0 |
| yue2-oldschool-hiphop | style | sv_oldschoolhiphop | ar + nar | 1.0 / 1.0 |
| yue2-qawwali | style | qwwl | ar + nar | 1.0 / 1.0 |
| yue2-quiet-storm | style | qtstrm | ar + nar | 1.0 / 1.0 |
| yue2-raspy-rock-soul (GRVL) | style | grvl | ar + nar | 1.0 / 1.0 |
| yue2-sv-billie | artist | sv_billie | ar + nar | 1.0 / 1.0 |

The 16 sliders (all ar-only, range 0–1, no trigger word): acoustic-folk,
afrobeats, country, disco-funk, female, hiphop, house, indie-rock, kpop,
lofi, male, metal, pop, pop-punk, reggaeton, rnb.

- **Afrobeats slider** (`yue2-slider-afrobeats`): "Interlocking percussion,
  melodic bass and buoyant guitar". Composition-only — steers the writing,
  not the render. Strength 0.0–1.0, 1.0 = fully on.
- **House slider** (`yue2-slider-house`): "Steady club kick, offbeat hats
  and a rolling bass line". Same ar-only, 0–1.
- **No afro house / amapiano LoRA exists** in the installed set or the Studio
  catalog. Closest full LoRA rhythmically is Militant Reggae (`mltnt`) —
  not a substitute, just the nearest groove neighbor.

### 7.3 How to load / select a LoRA in the Studio

- **In the window:** LoRA page → installed files. In the Create form, each
  LoRA gets **its own strength for Composition and for Sound**, and **its
  trigger word goes into the style for you**. Individual LoRA switches with
  weights **−10 to +10** (3.4.0+ — version-dependent, verify on 3.8.3). A
  LoRA whose strength is stored in its file's metadata is read at that
  strength (4.0.0).
- **Over MCP:** `lora_list` (one line per LoRA), `lora_install_catalog`,
  `lora_search_hf`, `lora_hf_files`, `lora_install_hf`, `lora_import_folder`
  (every LoRA in a folder, linked without a copy), `lora_import_files`,
  `lora_delete`, `lora_export_comfyui`. In `song_create`, pass the LoRA in
  `adapters` with per-half strengths, and put its trigger word first in the
  style.
- **Strength guidance (from the model cards):** start at the card's
  recommended strength. If the high end sounds thin, lower **Sound** to
  ~0.8. If the LoRA is swamping the song structure, lower **Composition**
  to ~0.5 — half-strength writing keeps the voice while the base model keeps
  the structure (the MLTNT Soundclash / CNZN Notte / Coro cards specify
  exactly this: 50% writing / 100% sound). Some cards push Sound to 150%
  (MLTNT Fusion, BLGR Steppe/Kargyraa). **In the Studio UI the weights run
  −10…+10** — the card's 1.0 ≈ the UI's full strength; confirm the mapping
  live if it is not obvious.
- **Retrying with a LoRA:** if a score cannot be sung with a LoRA, the
  Studio writes it again up to **5 times** before failing (4.1.0; was 2).
  `song_job_score_again` re-makes a failed song with its LoRA at 1.0 on
  Composition.
- **Stacking:** a Writes LoRA and a Renders LoRA stack (e.g. GRVL for the
  voice + Real-audio decoder v9 for the sound). Two Writes LoRAs at once is
  not a supported pattern — pick one voice.

### 7.4 The pick for Talia Ash: GRVL (raspy rock-soul)

**`becausereasons/yue2-grvl-raspy-rock-soul`** — the closest off-the-shelf
match for Talia's voice in the entire catalogue. It pushes YuE2 toward "a
raspy, gravelly, powerhouse female voice: cool half-spoken verses that climb
into belted, growling choruses and screamed high notes", across 1960s raw
R&B, 1980s arena pop-rock and soul-rock, and 1990s cinematic soul with
strings and brass. English lyrics, female lead. **Trigger word: `grvl`**
(first in the style).

| File | Generation / step | Character |
|---|---|---|
| GRVL Ember | v1, step 400 | Lightest touch; most base-model musicality |
| GRVL Smoulder | v1, step 500 | Mild; good for cool mid-tempo songs |
| GRVL Cinder | v1, step 600 | Stronger rasp; handles the husky synth-pop voice |
| GRVL Wildfire | v1, step 800 | Strongest v1 character; big belted choruses |
| **GRVL Thunder** | v2, step 800 | **Start here — most consistent voice** (more focused dataset) |
| GRVL Tempest | v2, step 950 | v2 at full strength; the most voice character |

**Card's recommended settings:** clip (Composition) 1.0 / model (Sound) 1.0,
`score_mode` full, 32 steps `dpm_2` / `sgm_uniform`, cfg 1.0, score temp 0.7,
music temp 1.0, rep penalty 1.2, cap 260–330 s. ~200–290 words plans a 4–5
min song. **If the high end thins, lower Sound to ~0.8.** Seeds decide the
form as much as the lyrics — try a few.
**Voice vocabulary (use these exact phrases — they are the words the training
captions used):** v2 files: `raspy gravelly alto female vocal`, then the
delivery per section — `cool restrained half-spoken delivery`, `smoky sultry
low-register singing`, `tender soft-sung delivery`, `gritty mid-range soul
singing`, `fierce powerful belting with growls`, `soaring sustained high
notes`, `raw shouting with screams`. Pattern: `raspy gravelly alto female
vocal, smoky sultry low-register singing in the verses, fierce powerful
belting with growls in the choruses`. v1 files: `raspy gravelly alto female
vocal, fierce and soulful, powerful belting delivery with growled accents`
(most reliable v1 voice); also `husky raspy mezzo…`, `gritty powerful
mezzo…`, `low husky gravelly alto…`.
**Known limits (card):** English, female lead only. A score can run past the
length cap and end abruptly — raise the cap or shorten the lyric. Later
checkpoints thin the high end (why v2 stops at step 950). 1960s prompts
bring vintage recording character by design.
**Licence:** CC BY-NC 4.0, attribute "GRVL LoRAs by becausereasons".

**Other installed LoRAs worth auditioning for Talia (in order):**
1. **GRVL Thunder** — the voice. Start here.
2. **Ruach contralto voice adapter** (from `goldhub/Ruach_Studio_LoRAs`) — a
   voice-*kind* LoRA for contralto register; try it if GRVL's rasp is right
   but the register sits too high. **Not yet verified:** whether this adapter
   is in the Studio's catalogue / installed — check `lora_list`.
3. **Melodic death metal / Industrial Rock / Death Metal v1** — for the
   *arrangement* weight if the band is too soft, but only as a second LoRA if
   the voice is already right; they are genre LoRAs, not voice LoRAs, and
   will pull the song toward metal.
4. **Real-audio decoder v9** — as the Renders LoRA under GRVL for a fuller sound.
5. **QTSTRM Afterhours** — "strongest voice character; can grit on long high
   notes", with a steerable voice vocabulary (low smoky contralto, deep husky
   contralto) — a fallback if GRVL is too rock and the track wants the smoky
   club side. Note QTSTRM is quiet-storm R&B, not hard rock.

**How to pick among the installed ones (the actual procedure):** `lora_list`
→ for each candidate read its name, author, trigger, type (Composition /
Sound / both) and any stored strength → run the **same** style + lyrics +
seed with each candidate LoRA at its card strength, one take each → compare
by ear on the same 30 seconds (first chorus) → keep the winner, then vary
only the strength. Never change LoRA and style words in the same take — you
will not know which one did it.

### 7.5 The trained Talia LoRA — what exists

A trained Talia LoRA **is already installed**: `talia-ash-01a19df1`,
trigger `talia_ash`, ar + nar, no stored scale (Nov 20 sweep). **Not yet
verified:** which tracks it was trained on, which preset/steps, or how it
sounds against GRVL Thunder — audition it the same way as §7.4 (same style
+ lyrics + seed, one take each, compare the first chorus by ear).

### 7.6 Generic raspy-female-rock LoRA vs a dedicated Talia LoRA — the honest answer

**A generic LoRA (GRVL) is enough for the rasp, the belt, and the rock-soul
delivery. It is not Talia's voice.** It was trained on several raspy
powerhouse female voices from the 1960s–1990s; it gives you *a* raspy
gravelly alto, not *her* raspy contralto. For a lead single that has to
sound like Talia Ash, that is a real gap — and it is the gap the dedicated
LoRA exists to close.

**What a dedicated Talia LoRA would and would not do:**
- It **would** steer both halves (composition + sound) toward the 20 Dancing
  in the Ruins tracks: her phrasing, her register, her rasp, the band sound
  around her.
- It **would not** clone her voice. YuE2 has no voice-cloning input, and no
  LoRA trainer for it guarantees voice identity. The ComfyUI-YuE2-Trainer
  README says it plainly: "Artist resemblance and perceptual benefit remain
  unverified; … this is a style/timbre LoRA, not a full voice clone." The
  Studio's HOT-Step trainer trains both halves (unlike the ComfyUI trainer's
  NAR-only path), which is the best available shot — but the docs still do
  not promise identity. Judge by ear with A/B pairs against the base model;
  expect "clearly Talia-flavoured", not "indistinguishable from Talia".
- **Verdict: start with GRVL now (it is installed, it is one click, and it
  may already be close enough for a Short or a demo), and train the Talia
  LoRA in parallel as the real answer for the album.** The two are not
  mutually exclusive — and the trained Talia LoRA can also be exported to
  ComfyUI (`lora_export_comfyui`) for the existing workflow.

### 7.7 Training your own LoRA in the Studio (built-in trainer)

**Yes, Studio #1 has a built-in trainer.** "Train your own LoRA — an
optional tab on the LoRA page: songs of one artist or style become a LoRA on
your own card with HOT-Step's trainer and its tuned recipe (LoKr, Prodigy,
lyric timing from a forced aligner)."

- **What it needs:** a folder of songs of one artist/style (three-step
  wizard: drop folder → check → train). Lyrics come from LRCLIB/QQ Music/
  Kugou — which will **not** know Talia — so for her the lyrics come from
  Whisper recognition (CrisperWhisper) **or are written by hand**. We have
  all Talia lyrics on file, so hand-supplied lyrics are the clean path.
  Styles are written by MOSS-Music "by ear" (tempo measured by Beat This!)
  or by hand. Albums with a cue sheet are cut into songs; titles/artists
  from tags, filenames and folders. A trigger word is auto-made from the
  dataset name (changeable).
- **Recipe (MCP):** `training_status` → `training_pack_install` (+
  `training_listen_pack_install` for by-ear styles) → `dataset_create`
  (artist name) → `dataset_add_folder` → `dataset_prepare` (lyrics:
  missing, style: missing, writer: agent) → `dataset_get` → fix each
  song's lyrics/style, `dataset_song_update` → `training_start` with
  `recipe_defaults`: preset **`balanced` (100 steps of 4 songs)**,
  `fast` (smaller), `thorough` (larger), or `tuned` (stop `kl` at 1.4 or
  stop `epochs`) → `studio_wait until: training` → `training_checkpoint_install`
  → `song_create` with the LoRA in `adapters` and its trigger word in the style.
  **Version warning:** the MCP skill and the earlier report say Fast 50×4 /
  Balanced 100×4 / Thorough 200×8; the **3.4.0 changelog** says Fast 100×4 /
  **Balanced 200×4** / Thorough 300×8, LoKr 128/4/256, decoder on 60-second
  pieces. Whichever the installed version reports via `recipe_defaults` is
  the truth — verify live.
- **Checkpoints every 50 steps;** "Train further" continues from the latest
  checkpoint (set a higher step count). Stop by drift (KL) or by epochs.
- **Hardware:** training needs an NVIDIA **RTX 30-series or newer with
  11 GB VRAM** — the 4090 (24 GB) qualifies. Trainer + weights ≈ 8 GB disk
  (downloaded only when training is opened); describing songs by ear needs
  ~12 GB VRAM + ~10 GB disk for MOSS-Music. The trainer model is
  `yue2_3b_int8_convrot.safetensors` (3.69 GB) — **the same file already on
  disk for ComfyUI**.
- **Dataset for Talia:** we already own it — 45 finished Talia tracks
  (Blue Hour After Midnight 25 + Dancing in the Ruins 20, all WAVs in the
  workspace, all lyrics on file). Use the 20 loud-pole "Dancing in the
  Ruins" tracks for the defiant/gritty sound, or all 45. Minimum is a
  folder of songs (Studio #2's Artist Trainer needs at least 2 complete
  30–360 s recordings; #1 does not state a minimum — a dozen+ is the sane
  floor for a style LoRA).
- **One heavy job at a time:** while a LoRA trains, no song is made — start
  training last. Also don't run ComfyUI renders on the same GPU at the same time.
- **Export:** `lora_export_comfyui` turns a trained LoRA into one file for
  ComfyUI's native YuE2 — so a Talia LoRA trained in Studio also works in
  the ComfyUI workflow.
- **Honest limits:** a LoRA steers style/timbre toward the dataset; the
  docs say explicitly it does **not guarantee voice identity / voice
  cloning**. Audition checkpoints (every 50 steps) with A/B pairs against
  the base model; longer training can overfit. Judge by ear, not by loss.

## 8. Worked recipes (proven or in-house, labelled)

### 8.1 Recipe A — Talia Ash, "I Never Backed Down", hard rock (the live job)

**Source lyrics:** `workspace/suno-songs/talia-defiance-dark-blue-jazz-album.md`,
track 1 — the **aggression-pass version** (current album text: "the piano
growls", "my voice turns to fire", "I never backed down — and I never will").
The original pre-aggression lyrics live in
`workspace/suno-songs/talia-defiance-track-01-i-never-backed-down.md` — do not
mix the two. Track: 36 lines, 10 sections, ~314 words, ~5 min expected.

**Style sentence (YuE2 order: language, genre/era, vocal, instruments, mood,
production, BPM last):**

> `grvl, English hard rock, raspy gravelly alto female vocal, fierce powerful belting with growls in the choruses, smoky sultry low-register singing in the verses, distorted electric guitars, driving punchy drums, deep bass, alto sax and brass stabs, muted Rhodes underneath, defiant and unstoppable, late-night blue club on fire, 130 BPM`

Notes: the trigger `grvl` goes first (GRVL card rule). The vocal phrases are
GRVL's own caption vocabulary, so the LoRA hears the words it was trained on.
The Suno FULL STYLE block is **not** pasted here — it is three sentences and
far too long; YuE2 wants one sentence, most important first. If the take
comes out jazz-blues instead of hard rock, strengthen the guitar/drum words
and drop the sax/Rhodes words before touching anything else.

**Without the LoRA (baseline take, for comparison):** drop `grvl, ` from the
front and keep the rest — same sentence, same seed, so the only difference is
the adapter.

**Lyrics — chorus first (vocal at 0:00).** YuE2 plans the score from the
section order, so the order you paste is the order it sings. **Do not paste
an `[Intro]` tag** (an empty `[Intro]` is an instrumental intro; a filled one
is sung intro). The album's own Suno rule is chorus-first in the lyrics box,
and it is the strongest lever we have for the vocal-at-0:00 requirement —
**untested in YuE2 so far**: ComfyUI takes 1–3 all opened with ~20–33 s of
instrumental *despite* "no intro / vocal at 0:00" in the style. If
chorus-first still opens with an intro, the next levers are: (a) a `[Chorus]`
tag with a direction (`[Chorus – vocal enters alone on the hook, no intro]`),
(b) score-first (`score_compose`) and delete the intro bars by hand, (c) cut
the Short from the chorus afterwards (the Shorts rule never required the full
song to open on the vocal).

Full 36-line lyric sheet (aggression-pass version) is in the album file named
above — paste it in album order, chorus first, chorus repeated in full every
time, blank line between sections, ending with an explicit `[Outro]` whose
last line resolves ("I never backed down — and I never will").

**Settings table:**

| Setting | Value |
|---|---|
| Model set | Full native BF16 (fallback Q8_0) |
| Mode (`cot`) | `full` |
| LoRA | **GRVL Thunder** (`grvl_thunder.safetensors`), Composition 1.0 / Sound 1.0 (card strength). Baseline take first with no LoRA, same seed, for the A/B. |
| Audio max tokens | **9,000** (≈360 s headroom; §5 — do not use 7,500 for this sheet, it is exactly what the planner wants and risks truncation) |
| ABC max tokens | 4,096 (default) |
| Temp / top-p / top-k / rep penalty | 1.0 / 0.95 / 100 / 1.2 (audio); score temp 0.7 |
| CFG | 1.0 (try 1.5 if words are dropped or the chorus is wrong) |
| Flow steps | 32 (midpoint) |
| Min tokens | Empty |
| Seeds | New per take |
| Output | FLAC 24-bit (default); export −14 LUFS for release |

**Verify each take (same checks as ComfyUI):**
1. **Duration clearly under the cap** (360 s). Exactly 360.00 s = truncated.
2. **Tail decays** — last 0.5 s below −50 dB; last sung words are the outro's
   "I never backed down — and I never will", nothing cut mid-line.
3. **Vocal start time** — first sung word timestamp; the target is ≤3 s.
4. **Lyric completeness** — transcribe (karaoke/Whisper) and check every
   section in order, especially the four lines the model has paraphrased
   before ("the piano growls" not "hums"; "Take your best shot" is track 2's
   hook, not this track's; "my voice turns to fire" not "to smoke"; outro
   "and I never will" not "now the whole room knows").
5. **Hard rock vs jazz-blues** — Syed's ear is the judge; the numbers (tempo
   ~130 BPM, RMS, spectral centroid) are only a cross-check.

**In-house evidence for this recipe (ComfyUI, not Studio):** take 2 —
301.04 s, lyrics complete, clean ending, but ~33 s instrumental intro despite
"no intro" in the style. Take 3 — 287.00 s (4:47), clean fade, lyrics
complete, hard-rock style (louder, darker: RMS −15.6 dB vs take 2's −16.8 dB,
spectral centroid 2701 Hz vs 3718 Hz), but vocal still ~30 s in. GRVL takes
also exist in the take folder (baseline-42/43, grvl-42/44/77, full and melody
modes). The Studio run of this recipe has not happened yet.

### 8.2 Recipe B — the grit ladder for Talia's raspy edge

Cheapest first; stop at the rung that sounds right. Change **one** thing per take.

| Rung | What | Cost | When it is enough |
|---|---|---|---|
| 1. Style words | Raspy/gravelly/smoky/growling vocabulary in the one-sentence style (§8.1); drop the sax/Rhodes if the take reads as jazz. | Free, one take | The rasp and the rock arrangement are both there. |
| 2. GRVL Thunder | Trigger `grvl` + the LoRA at 1.0/1.0 (§7.4). | One click (installed) | The voice has the gravel and belt; the band is heavy enough. |
| 3. GRVL Tempest / Wildfire | More voice character (Tempest, v2 step 950) or the biggest v1 sound (Wildfire, step 800). | One take each | Thunder is close but too polite. |
| 4. Ruach contralto voice adapter | Voice-kind LoRA for the contralto register (§7.4). | Check `lora_list` first | The rasp is right but the register sits too high. |
| 5. Ruach RS-TW preset | Whole-model fine-tune + RS x3 decoder (§6.6). | One click; **do not combine with the Talia LoRA** | The stock base itself is too clean/polite across every take. |
| 6. Talia LoRA (trained) | 20 Dancing in the Ruins tracks, HOT-Step trainer (§7.7). Already installed as `talia-ash-01a19df1` — audition it before training a new one. | Hours (prep + training); the real answer | The album needs to sound like *Talia*, not *a* raspy alto. |
| 7. Post-processing | Saturation/EQ VST, Spectral Lifter, mastering to a reference (§6.5). | Minutes on a finished take | The take is 90% there and only needs edge. |

### 8.3 Recipe C — deep house (120 BPM, vocal)

**Status: viable as a supplement, not a like-for-like Suno replacement for a
20-track commercial vocal album** (deep-house research, Nov 22). Deep house
is explicitly called a "forgiving" genre for YuE2, and real YuE2-made
bass-house tracks with sub-bass-focused prompts exist — but there is **no
official deep-house/Brazilian-bass/slap-house support, demo, or tag list**,
and YuE2's known weak spots (dance bass, big builds/drops, lyric fidelity
varying wildly by seed, long intros) hit exactly the features a deep-house
album wants.

**Style (single BPM number, official order):**

> "English, deep house, 120 BPM, warm rolling sub bass, four-on-the-floor kick, crisp shuffled hi-hats, jazzy Rhodes ninth chords, soft airy pads, breathy female vocal, chopped vocal hook, riser build into a deep drop, late-night warehouse groove, polished club mix, 4/4, 120 BPM"

**Working prompt shapes (sourced, not invented):**
- Bass-house prompt adapted to 120 BPM (Sonic Forage, verbatim core): "Deep
  emotional afterhours deep house, cathedrals of reverb, soulful pitched
  vocal pads, warm rolling sub bass, sunrise-and-sweat atmosphere, gentle
  but huge, 120 BPM, a glowing comedown that still bumps." Lyrics: `[Chorus]`
  + a 2-line hook, with `[Instrumental]` sections between repeats.
- Afro-house prompt (closest published working house prompt with female
  vocals, 126 BPM): "English, 126 BPM, funky Ibiza Afro house, warm groovy
  bassline, crisp four-on-the-floor, organic African percussion,
  crystal-clear clean guitar riff from the very start, warm piano chords,
  light melodic synths, solo hazy female vocals, airy breathy smoky tone,
  intimate effortless delivery, subtle natural reverb, uplifting, joyful,
  breezy, sophisticated Ibiza sunset energy".
- **Brazilian bass / slap house: no published YuE2 prompt was found.** The
  analogous construction ("Brazilian bass, bouncy slapping bassline, punchy
  four-on-the-floor kick, bright plucks, catchy female vocal hook, 122 BPM")
  is **untested — label it an experiment, not a known-working prompt.**

**Lyrics:** `[Chorus]` hook first (no `[Intro]` tag), 2–4 short lines,
repeated verbatim; `[Verse]`, `[Chorus]`, `[Bridge]` (vocal-chop section),
`[Chorus]`, `[Outro]`. Keep lines short and similar in syllable count; aim
for roughly 1.0–1.3 notes per syllable so the vocal doesn't fill gaps with
"oh oh oh" (Terapep).

**Engine:** cot=full (default), temperature 1.0 (up to ~1.15 for variety;
above ~1.2 risks garbled vocals), 32 flow steps, seed fixed per comparison.
Sliders: House 1.0. Deep house is "forgiving", so q8_0 is fine, bf16 for
final quality-first renders. Generate 4–8 takes per track, keep the best
(lyric fidelity in testing ranged 0–70% by seed). Check the ABC score's
tempo (expect ~120–124) and first vocal-note position; re-render or trim
the intro in post if the vocal is late. Use the Studio's 6-stem split to
check/fix the bass-vocal balance. If a track needs a huge drop or the vocal
keeps failing, route that track to Suno.

**Tempo control:** follows a single BPM number well, ±~3.5 BPM (28 runs,
requested 112–144 BPM → mean absolute error 3.5 BPM). A range in the prompt
("128–145") broke it (score marked 177 BPM) — always one number.

### 8.4 Recipe D — afro house, "Golden Hour" (generated in-house, Studio 3.8.3)

First track of the 30-day afro house / amapiano test for Onyx Break (Syed's
call, Nov 21, 2026). Reference sound: "Jerusalema" — Master KG (log drum,
shakers). Lyrics are ORIGINAL, not a copy.

**Style (YuE2 order, one sentence):**

> "English afro house, warm soulful female vocal, deep log drum bass, shakers and interlocking percussion, hypnotic rolling groove, airy pads and soft piano, sunlit and euphoric, polished club production, 122 BPM"

**Setup:** baseline (no LoRA) + **Afrobeats slider at 1.0** + **House slider
at 1.0**. Lyrics chorus-first (vocal at 0:00). **Result: clean at 122 BPM,
but the vocal started ~15 s in** — normal YuE2 behaviour, not a settings
error (see §9). Files: `workspace/your_files/yue2-afro-house/` (golden-hour
FLAC/MP3/WAV + track notes + studio-settings file).

### 8.5 Recipe E — Viking wordless chant, "Fire on the Frozen Shore" (generated in-house, Studio 3.8.3)

New song in the style of "Echo of Valhalla" (dark Viking folk metal, 136 BPM,
C minor, female lead). Target ~2:30–3:00, hook-first, views-first.

**Style (YuE2 — most important first, ONE sentence, paste exactly):**

> "wordless vocals, dark viking folk metal, ritual chant, expressive female voice, repetitive staccato na-na vocal hook, 136 BPM, C minor, frame drums, tagelharpa, distorted guitars, dark, primal, driving"

**Rules applied (deep research, Nov 21):**
- NO language named ("English" may pull real words into the chant).
- NO LoRA — baseline, no adapters. Talia LoRA banned (standing rule); GRVL
  is raspy male-leaning rock, wrong for an ethereal female chant.
- Accurate term is non-lexical vocables / wordless chant. "Vocal percussion /
  mouth drumming / beatboxing" is wrong (drum imitation); "scatting" pulls
  jazz; "vocal chops" is a production technique, not a performance. Closest
  tradition: Sami joik-like circular vocables; galdr is the atmosphere word.
- Lyrics: hook written literally, 8 "na" per line, identical every return,
  in an `[Intro: solo female rhythmic chant, wordless na-na vocables, no
  instruments]` section, then verses/chorus with the "na na" line returning.

Files: `workspace/your_files/yue2-echo-valhalla-style/` (FLAC/MP3/WAV +
transcripts + track notes).

## 9. The ending problem — what produces a clean ending

Same root cause in Studio and ComfyUI (proven Nov 19–20): the song ends when
the model writes its end token; if the token budget runs out first, the audio
stops mid-song. **Diagnostic: if the file's duration equals the cap to within
a few ms, it was truncated.**

Settings/procedure that produce a clean ending in Studio:

1. **Headroom on audio max tokens** (§5) — the primary fix. Set 9,000
   (360 s) for "I Never Backed Down"; 7,500 if the sheet is shorter.
2. **Explicit `[Outro]` section** with a resolving final line — already in
   the track's lyrics. Never end the sheet on a chorus.
3. **Short style prompt.** Style + lyrics + score share the model's context;
   a long style prompt eats the budget that should go to the music. One
   sentence (§6.1).
4. **Full structure, chorus repeated in full** (no "(repeat chorus)"
   shorthand), blank line between sections — same rules as ComfyUI.
5. **New seed per take.**
6. **If a take still cuts off — Extend, don't re-roll from scratch (Studio
   #1):** Re-render/Extend "composes on from the track's last frame by 15
   seconds to 2 minutes; with a score, each section's words wait until the
   score reaches it." This is the Studio-native equivalent of the ComfyUI
   "Go on..." node.
7. **Verify like before:** duration clearly UNDER the cap, and the tail
   decays (last 0.5 s below −50 dB). Studio #2 flags capped results as
   "Review ending" in the library instead of calling them complete — check
   for that flag.
8. **Last resort:** fade-out in post (DAW/Audacity) or master to a reference
   in the Studio's audio processing. Do not ship a take whose tail is still
   at full volume at the cut.

**Proven in-house (ComfyUI, same model):** Take 1 — 18-line sheet, cap 120 s,
hit exactly 120.000 s, cut mid-chorus, tail still at full volume. Take 2 —
10-line sheet, cap 120 s, hit exactly 120.000 s again: shortening the lyrics
alone is NOT enough; the planner pads intros (~21 s humming), slow lines
(6–9 s each), repeated choruses, long instrumental gaps. Take 3 — same
10-line sheet, seed 777, cap 300 s: **92.88 s, clean natural fade** (tail RMS
−16.0 → −39.7 dB, final 0.5 s −63.7 dB), outro both lines sung. **The ending
fix, proven: cap as headroom (NOT a target) + a fresh seed + short lyric
sheet with an explicit `[Outro]`.**

## 10. Vocal timing — the intro problem, and lyric drift

- **The planner pads intros.** Our takes opened with ~20–33 s of
  instrumental even with "no intro / vocal at 0:00" in the style (sample take
  1: ~20 s; Talia take 2: 32.9 s; Talia take 3: ~30 s; Golden Hour: ~15 s).
  In eight of nine pop songs in one external check, the separated voice began
  after 1–14 s of nothing. Another first-hand account reports a 22 s build
  before the vocal. **This is normal YuE2 behaviour, not a settings error.**
- **Levers, in order:** (a) chorus-first lyrics with no `[Intro]` tag —
  **untested in YuE2 so far**; (b) "a cappella" in the style line (verified
  tip from comfy.icu — no source guarantees a 0:00 vocal from this alone);
  (c) score-first (`score_compose`) and delete the intro bars by hand — the
  certain one, because the score shows exactly where the first vocal notes
  fall; (d) trim the intro in post, or cut the Short from the chorus
  afterwards.
- **No source confirms any prompt phrase reliably forces vocals to start at
  0:00 in YuE2.** Treat instant-vocal as something to test per track, not a
  setting.
- **Lyric drift / variant lyrics.** The model paraphrases lines (Talia takes
  1–3 all drifted on the same four lines). Counter: Keep/Words preservation,
  exact checkpoint tokens, short singable lines, chorus repeated verbatim,
  and a transcription check on every take. Never assume the take sang what
  was pasted. Lyric fidelity varies 0–70% by seed in controlled testing
  (same prompt, 8 seeds) — generate multiple takes and keep the best.
  English lyrics scored worse than Korean in that test (28% vs 74%), driven
  by notes-per-syllable: keep the plan near **1.0–1.3 notes per syllable**;
  at 2.02 the model filled half the notes with "oh oh oh".

## 11. Limits, gotchas, and licence

- **No voice cloning, no reference voice, no singer ID.** The voice is style
  + lyrics + LoRA. Anyone promising a clone is selling something YuE2 does not do.
- **No exact length in seconds.** Length is a token ceiling (§5); the song
  ends when the model writes its end token. The README's "up to ten minutes"
  vs the M-A-P 9,000-token / 6-minute cap is **not yet verified** — likely
  via the 15,000-token Studio maximum and/or Extend; verify the max-tokens
  ceiling live.
- **Intro tendency.** See §10.
- **Lyric drift.** See §10.
- **Long prompts eat the song.** Style + lyrics + score share one context; a
  long style shortens the music budget. One short sentence.
- **Min tokens near max = silence filler + cut.** Leave min empty.
- **Same seed ≠ same song across settings.** A different KV-cache type or
  model set changes the result; the saved request + audio codes are the only
  exact replay.
- **One heavy job at a time.** Training blocks generation; ComfyUI renders
  block Studio generation. Queue, don't overlap.
- **Out of video memory doesn't fail — it crawls.** The driver lends system
  RAM and the song runs tens of times slower; 4.0.0+ warns "Out of video
  memory" on the song card. Lower the request (fewer tracks, shorter cap) if
  you see it.
- **Flash attention Off if the second half dissolves into syllables**
  (author's advice, §6.6).
- **Instrumental requests can fail:** asked for an instrumental, the model
  wrote a vocal melody in 10/10 plans in one study; the Studio's 3.8.x notes
  say "from lyrics of section tags alone the model often writes no Vocal
  notes at all" in Instrumental-only mode — behaviour is inconsistent, verify
  by listening.
- **Weak genres (reported):** dance-pop bass, big dramatic/arena builds and
  theatrical vocals, and lyric-heavy folk (skipped entire lyrics in one
  test). Strong: groove-led/instrumental material, acoustic pop. YuE2 tied
  Suno on acoustic pop but "struggles with dance pop bass" in a head-to-head
  video test; Suno still wins on pure sound quality, but YuE2's unlimited
  free generations make it a serious alternative for background tracks.
- **Structure habits:** YuE2 "tends to write one four-chord loop for a whole
  song"; an independent 100-clip study found a pull toward 2/4 meter and
  insertions of exactly one bar of odd meter, and key adherence was poor
  (asked D minor → got D minor in 3/15, D-sharp minor in 7/15; audio always
  matches its own score, so the score is the place to check/fix key).
- **Anonymous statistics are ON by default** (checkbox at first start;
  Settings → Anonymous statistics; `DO_NOT_TRACK=1` or
  `STUDIO_TELEMETRY=0` disables entirely). What is sent: install id, version,
  OS, GPU bucket, counts of songs made/failed — never lyrics, prompts, audio
  or file paths. Syed's "do NOT send my data to Microsoft" stance is about
  Microsoft, not this — but he may still want it off; his call, one checkbox.
- **Windows Firewall:** enabling "Access from the network" binds the service
  to the LAN/Tailscale interface — allow the firewall prompt on the machine.
- **Licence — unresolved question, do not assume:** the Studio is MIT; the
  YuE2 weights are **CC BY-NC 4.0**. The Studio research reads the licence as
  "individuals/creators may publish, sell and license songs; companies need a
  licence from M-A-P". The deep-house research cites sources saying YuE2
  output is "for non-commercial use only" and a commercial 20-track album
  would need a commercial licence arrangement. **These two readings disagree.
  Check the licence text before any commercial release.** The GRVL and
  becausereasons LoRAs inherit CC BY-NC 4.0 (attribute the author); the
  Eurodisco LoRA is CC0; Ruach merges are CC BY-NC-SA 4.0.

## 12. First-connection checklist (do this in order, on the machine)

1. `studio_status` — is the Studio running, is the window open, what engine started with.
2. Confirm the installed version (Settings → About) and correct §1 if it is not 3.8.3.
3. `models_status` — is the Full native BF16 set downloaded? If not, `models_download` (9.9 GB) or fall back to Q8_0 for the first takes.
4. `song_defaults` + `engine_options_get` — read the shipped defaults and correct §6.2 if they differ from the table (especially rep-penalty window, min/max tokens, flow steps).
5. `lora_list` — list every installed LoRA: names, triggers, types, stored strengths. Confirm GRVL Thunder/Tempest are present; look for the Ruach contralto voice adapter and the Talia LoRA (`talia-ash-01a19df1`, trigger `talia_ash`).
6. `training_status` → `recipe_defaults` — read the actual trainer presets on this version and correct §7.7 (100×4 vs 200×4 for Balanced).
7. `network_access_get` — confirm network access is ON and note the key; confirm the reachable address is `http://100.65.148.74:8791`.
8. Set `YUE_STUDIO_IDLE_SHUTDOWN_S` (e.g. 86400) if the Studio was started headless for remote work.
9. Baseline take: §8.1 with **no LoRA**, new seed, audio max tokens 9,000. Verify per §8.1. Then the GRVL Thunder take with the same seed.
10. Report back: version, model set, LoRA list, baseline + GRVL results (duration, vocal start, ending, lyric check).

## 13. Agent sequence (MCP, Studio #1)

`studio_status` → `models_status` (check BF16 set is installed; if not,
`models_download`) → `engine_options_get` (confirm audio max tokens;
`engine_options_set` to 9,000 for a full-length track) → `song_create`
(title, style, lyrics) → `studio_wait` with the `job_id` → check duration
(must be clearly under the cap) + tail decay → if truncated, Extend
(+15 s–2 min) or re-run at 12,000–15,000 tokens with a new seed.

## 14. Not yet verified — do not guess these

- The exact installer download page/file name and the step-by-step first-run
  screens for a fresh install (§3.5).
- Whether the installed 3.8.3 supports the 4.x features cited in this skill
  (LoRA weights −10…+10, Keep-models-loaded, KV-cache Q8, trainer presets
  100/200/300 vs 50/100/200, retry-up-to-5, "Out of video memory" warning).
  Verify live via `song_defaults`, `engine_options_get`, `training_status`,
  `lora_list`.
- The full list of the Studio's 16 genre/voice sliders beyond the 16 named in
  §7.2 (those 16 are verified installed; whether a "Deep House", "Brazilian
  Bass" or "Slap House" slider exists — no source names one).
- Any published YuE2 prompt, demo, or test for Brazilian bass or slap house
  specifically.
- Any head-to-head YuE2-vs-Suno test on deep house/house (all comparisons
  found are general).
- Whether any prompt phrase reliably forces vocals to start at 0:00.
- YuE2's four-on-the-floor tightness, riser quality, or drop impact as
  separately measured qualities.
- The Ruach contralto voice adapter's presence in the Studio catalogue.
- Which tracks the installed Talia LoRA (`talia-ash-01a19df1`) was trained on,
  and how it sounds against GRVL Thunder.
- The commercial-use reading of the CC BY-NC 4.0 licence (§11).
- The machine name: LPVR vs LPPC — use the Tailscale IP 100.65.148.74.

## Output contract

- Return only what was asked: a song package (title, one-sentence style,
  full lyrics in section order with `[Outro]`, settings table), a settings
  read-out, a take verification, or a LoRA/training plan. A take verification
  does not need a new song package.
- Never claim a take was generated, heard, or verified unless that action
  occurred. Never claim a Studio feature works on the installed version until
  it has been read live (`song_defaults`, `engine_options_get`,
  `training_status`, `lora_list`) or run.
- When a setting is version-dependent or unverified, say so in the answer,
  with the live check that settles it.
- Preserve the user's theme, language, supplied wording they want kept, and
  musical constraints. Ask only when a missing choice changes the work
  substantially.

## Sources

- YuE2 Studio repo (README, CHANGELOG, releases): https://github.com/timoncool/YuE2-Studio
- MCP skill (every tool, writing rules, recipes): https://github.com/timoncool/YuE2-Studio/blob/main/docs/mcp-skill.md
- v3.1.0 release (network access): https://github.com/timoncool/YuE2-Studio/releases/tag/v3.1.0
- v3.4.0 release (trainer recipe, LoRA weights −10…+10): https://github.com/timoncool/YuE2-Studio/releases/tag/v3.4.0
- v3.8.5 release (long-song seam fix): https://github.com/timoncool/YuE2-Studio/releases/tag/v3.8.5
- M-A-P prompting guide (modes, style order, CFG, token cap): https://github.com/ianiv/yue2/blob/HEAD/yue2_studio/assist_prompt.md
- Prompting guide (limits, common mistakes): https://yue2.pro/yue2-prompting-guide
- GRVL LoRA card (trigger, files, settings, voice vocabulary): https://huggingface.co/becausereasons/yue2-grvl-raspy-rock-soul
- QTSTRM LoRA card: https://huggingface.co/becausereasons/yue2-qtstrm-quiet-storm
- ComfyUI-YuE2-Trainer README (NAR-only LoRA, no voice-clone guarantee): https://github.com/saganaki22/comfyui-yue2-trainer/blob/HEAD/README.md
- OpenSuno-YuE2 model/LoRA docs: https://github.com/victorcampeanu/opensuno-yue2/blob/HEAD/docs/MODELS.md
- YuE2 LoRA index: https://github.com/wildminder/awesome-ai-music/blob/HEAD/models/yue2-3b.md
- Ruach Studio models: https://huggingface.co/goldhub/Ruach_Studio_Models_v2
- YuE2 model repo: https://github.com/multimodal-art-projection/YuE
- YuE2 Studio project page: https://timoncool.github.io/YuE2-Studio/
- Tailscale Serve: https://tailscale.com/kb/1242/tailscale-serve
- In-house research: `workspace/research_notes/yue2-studio-2026-11-19/report.md` (Studio identification, remote access, token math, trainer) · `workspace/research_notes/yue2-studio-settings-2026-11-19/reference.md` (per-setting reference, LoRA catalogue, hard-rock recipes; live 3.8.3 defaults from the Nov 20 sweep) · `workspace/research_notes/yue2-ending-fix-2026-11-19/report.md` (ending problem proven in ComfyUI; take 3 clean at 300 s headroom) · `workspace/research_notes/yue2-deep-house-20261122-1945/report.md` (deep house verdict, prompts, limits) · `workspace/research_notes/vocal-chops-mouth-percussion-research-20261121-0149/notes/suno-yue2.md` (style/lyric rules, assist prompt)
- In-house takes: `workspace/comfyui-test/yue2-sample*.flac`, `yue2-talia-i-never-backed-down-take2/3` + lyric checks · `workspace/your_files/yue2-talia-takes/` (baseline + GRVL takes) · `workspace/your_files/yue2-afro-house/` (Golden Hour) · `workspace/your_files/yue2-echo-valhalla-style/` (Fire on the Frozen Shore)
- Genre skills that reference YuE2 (all three currently note YuE2 Studio as "not bundled yet"): `workspace/custom-skills/deep-house/SKILL.md`, `workspace/custom-skills/techno/SKILL.md`, `workspace/custom-skills/brazilian-phonk/SKILL.md`
