# YuE2 Studio

Version: v1.0.0 — separate skill, own repo (do NOT paste into the genre skills; they link to it where it matters).

Local lyrics-to-song generation with the open-weight M-A-P YuE2-3B model, run in
the YuE2 Studio app (timoncool/YuE2-Studio, v3.8.3 verified on Syed's machine)
on an RTX 4090. Free and unlimited — no credits, no cloud — but the model has
its own habits: it writes an editable score first, it pads intros, it
paraphrases lyrics, and it stops mid-song if the token budget runs out.

## What this skill covers

- The YuE2 formula: style + lyrics → editable ABC score → 48 kHz audio
- How to access YuE2 Studio: launch, headless mode, MCP at port 8791, network access + key, Tailscale remote path (IP 100.65.148.74), Tailscale Serve fallback
- How to install/set it up — with the honest gaps marked "not yet verified" (no in-house install walkthrough exists)
- Model sets (Full native BF16 recommended on the 4090), token/duration math (25 tokens = 1 second; no seconds field), and the full settings reference
- The ending fix, proven in-house: cap as headroom, fresh seed, explicit `[Outro]`
- LoRAs and sliders: GRVL Thunder for Talia's rasp, the 16 sliders, the trained Talia LoRA (`talia_ash`, installed), the Ruach preset, and the built-in LoRA trainer
- Worked recipes: Talia Ash "I Never Backed Down" (hard rock), deep house at 120 BPM, afro house "Golden Hour" (122 BPM), Viking wordless chant "Fire on the Frozen Shore" (136 BPM)

## Files

- `SKILL.md` — the skill
- `README.md` — this file
- `LICENSE` — MIT, Nebula Audio USA

## Install

Clone this repo and point your agent at the skill folder, or copy `SKILL.md` into your agent's skills directory. YuE2 Studio itself runs on Syed's Windows machine — see SKILL.md §3 for access and setup.

## Status

Current as of Nov 30, 2026. Built only from the in-house research notes and
takes listed in SKILL.md §Sources. Installed Studio version verified: 3.8.3
(Nov 20, 2026). Version-dependent details are marked in the skill and must be
checked live on first connect (`song_defaults`, `engine_options_get`,
`training_status`, `lora_list`).

Open questions recorded in the skill (§14): the exact fresh-install steps; 3.8.3
vs 4.x feature support; whether any prompt forces vocals at 0:00; the
commercial-use reading of the CC BY-NC 4.0 licence (sources disagree — check
before any commercial release); which tracks the installed Talia LoRA was
trained on.

## License

MIT — see LICENSE.
