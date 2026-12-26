# AI video studio: project instructions

This repo is a collection of 38 skills that plan and render short films with open-weights models in ComfyUI. Here, Claude Code on the web plans, checks and edits; **Google Colab is the only GPU backend**, and a person starts it.

## Hard rules

Ask first, in chat, and wait for a clear yes before anything below. An approval covers only the action it names.

1. **No paid operation without approval.** That includes Colab compute units, plans or credits, Comfy Cloud, and any ElevenLabs or other connector generation. Never buy credits or open an upgrade link.
2. **No GPU work, media generation or large model download without approval.** Model weights are never downloaded into this container, only onto Colab.
3. **The four gates (`bible`, `plan`, `spend`, `final`) belong to the user.** Run `direct.py approve` only after they approved that gate in this conversation. Keep `gates.spend` at `human`.
4. **Credentials never enter chat, files, manifests, notebooks or commits.** The Hugging Face token lives only in Colab secrets as `HF_TOKEN`. If one is pasted, do not repeat it; ask the user to revoke it.
5. **Licences are checked per model, not per project.** Run `direct.py licenses <manifest>` before planning a render, and report anything blocked or capped.
6. **No deepfakes** (Colab bans them on all plans) and no cloned voice or real person's likeness without that person's permission.
7. Do not commit weights, renders or generated bundles. The one exception is `colab/*.ipynb`.

## How a production runs

1. Copy the closest manifest in `skills/video-director/references/examples/` to `productions/<id>/manifest.json`.
2. Fill in `brief.territory`, `brief.annual_revenue_usd` and `brief.commercial_use`. Empty values mean licence limits are only noted, not enforced. Ask the user; do not guess.
3. Validate, check licences, dry-run and estimate (commands below). Show the user the shot list and the cost, then stop at the gates.
4. Package a Colab notebook. The user opens it, ticks `CONFIRM_SPEND` and runs it.
5. The user brings back `<id>-google-colab-outputs.zip`. Ingest it, run `shot-qc` and look at the frames.
6. Show the user the takes. For each accepted one, set `status: "done"` and `approved: "<file>"` on the shot's `still` and `video`, `status: "done"` on the shot, and `done` on stages `preflight` to `video`. **Skip this and `direct.py run` renders those shots again.**
7. Assemble, caption and export here with ffmpeg (CPU only). Dry-run first and check that no step says `video` or `still`.

```bash
D=skills/video-director/scripts/direct.py; C=skills/google-colab-runner/scripts/colab.py; M=productions/<id>/manifest.json
python3 $D validate $M
python3 $D licenses $M
python3 $D run $M --dry-run
python3 $C package $M --out dist --max-session-minutes 60   # writes the notebook; starts nothing
python3 $C ingest $M <outputs.zip>
```

Take download size and compute units from the estimate table inside the packaged notebook. `colab.py estimate` also counts every fallback route, so it reads much too high (108 GB against 21.5 GB for the smoke test). Rates and timings are unverified placeholders, except the T4 smoke test measured in `docs/SETUP_REPORT.md`: a 3 s `camera.fun` clip took about 10 minutes.

## Colab rules

- **Use package mode.** It has no tunnel and no remote control, and works from Claude Code on the web.
- **Do not use orchestrate mode** unless the user asks for it knowing the risk: Google's FAQ disallows "connecting to remote proxies" on every managed runtime, free runtimes also ban web-UI-first use, the tunnel has no login, and this container cannot reach `*.trycloudflare.com` by default.
- Billing runs while the runtime is connected, even when idle. Always remind the user to tick `TEARDOWN` in cell 11, or use Runtime > Disconnect and delete runtime.
- Do not share or resell Colab access to clients. Deliver files.

## Default models

| Need | Default | Watch out for |
|---|---|---|
| Still | FLUX.2 Klein 4B (`still.flux2_4b`) for safe commercial use; FLUX 3 Klein (`still.klein`) for quality | FLUX 3: under $5M revenue, gated. FLUX.2 **9B** is non-commercial |
| Video | LTX-2.5 (`video.i2v`); Wan 2.1 Fun Camera 1.3B (`camera.fun`) for cheap tests | LTX: under $10M revenue, gated, about 43 GB, not for a T4 |
| Voice | Chatterbox Multilingual (`audio.voice`), MIT. The pinned node pack leaves the audio watermark out, so label AI voices yourself | 23 languages including Hindi and English, **not Kannada** |
| Music | ACE-Step 1.5; ACE Music V1 Flash | Flash: under $500k revenue |
| Lip-sync | LTX-2.3 (`video.lipsync`) | under $10M revenue |
| Editing | ffmpeg through `film-assembly`, `subtitles-captions`, `shot-qc` | runs here, free |

MiniMax H3 and H3-Image are not licensed in the US, EU, UK or South Korea, and their outputs may not be used there. Full table: `docs/SETUP_REPORT.md`. Machine-readable limits: `skills/video-director/references/model-licenses.json`.

## Working on this repo

- `.claude/skills/<name>` are symlinks to `skills/<name>`. Edit files under `skills/`. Keep all 38 links: `direct.py` finds sibling skills through them. After adding a skill, add its link.
- Quote a SKILL.md `description` that contains `: `, or its YAML does not parse.
- Scripts use the Python standard library only. `comfy_client.py` and `preflight.py` are copied into many skills and must stay identical.
- The bundled test suites synthesise short clips with ffmpeg. Say so before running them.
- Work on a branch. Open a pull request only when asked.

```bash
python3 skills/video-director/scripts/direct.py routes
for f in skills/video-director/references/examples/*.json productions/*/manifest.json; do python3 skills/video-director/scripts/direct.py validate "$f"; done
```
