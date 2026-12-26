# Setup report: AI video studio on Claude Code web and Google Colab

Date: 2026-12-26. Setup itself bought and rendered nothing. The user then ran the smoke test on Colab; its results are below.

## Verdict

- **Package mode works** with Claude Code on the web and fits Colab's published rules. It is the supported path.
- **Orchestrate mode should stay off.** It needs a public tunnel, which Colab's FAQ appears to disallow and this environment blocks.
- **The first test passed on a real Colab T4.** Its notebook is `colab/draft-smoke-test.ipynb`.

## Tasks

| # | Task | Result |
|---|---|---|
| 1 | Inspect the repo | Done: 38 skills, 85 routes, all SKILL.md files and docs read |
| 2 | Security review | Done: no malware or secrets found; findings below. Three bundled node packs (character-swap, whisper, openframe) were pattern-searched, not read line by line |
| 3 | `.claude/skills/` | Done: 38 links to `skills/`; 5 skills had headers that strict YAML rejects, now fixed |
| 4 | video-director, google-colab-runner | Done: routes, validation, dry-run and packaging pass |
| 5 | Claude Code web | Compatible: planning, checks, packaging and ffmpeg editing run there; no GPU |
| 6 | Models | Done: table below |
| 7 | Licences | Checked at source on Hugging Face and GitHub; exceptions are marked |
| 8 | Draft notebook | Done: 2 jobs, 7 files, 21.5 GB, no Hugging Face token needed |
| 9 | Colab policy | Done: FAQ and terms read; see below |
| 10 | `CLAUDE.md` | Done, plus permission prompts in `.claude/settings.json` |

## What was tested

- The notebook passes format validation and every cell parses.
- The spend and teardown boxes stop the notebook when unticked.
- All 7 model links exist at their pinned versions. ComfyUI's pinned version contains the core nodes the test uses.
- The bundled runner, ingest and resume steps work against a stand-in server that returns placeholder bytes.
- **Not run:** the bundled test suites, because they create short clips with ffmpeg. Every route other than the two in the smoke test is unproven on a GPU.

### First Colab run (T4, 2026-12-26)

| Step | Measured | Estimate |
|---|---|---|
| Install | 59 s | 6 min |
| Download 21.5 GB | about 5 min | 2.6 min |
| Still, FLUX.2 Klein 4B, 1024x576 | 54 s | - |
| Video, Wan Fun Camera 1.3B, 832x480, 49 frames, 20 steps | 581 s | - |
| Both renders | 10.6 min | 8.2 min |

Render times include loading the models. Both jobs finished on the first try. `shot_qc.py` passed the clip with 90/100 and flagged it as soft. The dolly-in is steady and the mug keeps its shape, but it pushes the handle and base out of frame by the end. Compute units used were not recorded.

## Models

"Text" means the licence itself was read. "Card" means only the licence named on the model page was checked. This is not legal advice.

| Use | Model | Licence | Commercial use | Checked |
|---|---|---|---|---|
| Image | FLUX.2 Klein 4B | Apache-2.0 | Yes | Card |
| Image | FLUX 3 Klein | FLUX Kommunity | Under $5M revenue, affiliates included | Card; full text is behind a login |
| Image | FLUX.2 Klein **9B** | FLUX Non-Commercial | **No** | Card |
| Image | Ming-Image Design | MIT | Yes | Card (0.1; repo calls it 0.2) |
| Image | MiniMax H3-Image | MiniMax community | Under **$1M**; not in US, EU, UK, South Korea | Text |
| Image edit | Qwen-Image-Edit 2509, 2511 | Apache-2.0 | Yes | Card |
| Video | LTX-2.5 | LTX-2.x community | Under $10M revenue; you must label AI content where law requires | Text |
| Video | LTX-2.3 | LTX-2 community | Under $10M revenue | Text |
| Video | Wan 2.1 and 2.2, Fun Camera, VACE, S2V | Apache-2.0 | Yes | Card |
| Video | MiniMax H3 | MiniMax community | Under $20M; not in US, EU, UK, South Korea, **including where outputs are used**; name shown in product | Text |
| Voice | Chatterbox Multilingual | MIT | Yes. The model card promises watermarked output, but the pinned node pack does not install the watermarker. Hindi and English, **no Kannada** | Card |
| Voice, not wired in | IndicF5 (MIT), Indic Parler-TTS (Apache-2.0), ZONOS3-Mini (Apache-2.0) | as listed | Yes; all three list Kannada | Card |
| Music | ACE-Step 1.5 | MIT upstream, Apache-2.0 on the repackage | Yes | Card |
| Music | ACE Music V1 Flash | ACE community | Under $500k revenue; no music-generation service | Text |
| Music | MiniMax Music 3 | MiniMax-Music3 community | Under $20M product revenue; name shown in product | Text |
| Sound effects | Stable Audio Open, Stable Audio 3 | Stability community | Under $1M revenue, after registering with Stability AI | Text (Open); card (3) |
| Lip-sync | LTX-2.3 | LTX-2 community | Under $10M revenue | Text |
| Lip-sync | InfiniteTalk on Wan 2.1 | Apache-2.0 | Yes | Card; one model file has no download link |
| Editing | ffmpeg, bundled scripts | tool, not a model | Yes | - |
| Upscale | RelayVSR, SeedVR2 | Apache-2.0 | Yes | Card |
| Background | BiRefNet | MIT (v2 repackage uses the DINOv3 licence) | Yes for v1 | Card |
| Captions | Whisper large-v3 | Apache-2.0 | Yes | Card |

**Corrected in the repo's licence data:** H3-Image was listed with a $20M limit; the licence says $1M. MiniMax Music 3 was unverified, and its repackage is tagged Apache-2.0, but the original is a community licence.

## Colab policy

Read on 2026-12-26: [FAQ](https://research.google.com/colaboratory/faq.html) and [additional terms](https://research.google.com/colaboratory/tos_v5.html).

| Rule | Package mode | Orchestrate mode |
|---|---|---|
| Every runtime: no "connecting to remote proxies", no web services unrelated to interactive compute | Not affected | **At risk.** Google does not name Cloudflare tunnels, so this is a reading, not a ruling |
| Free runtime: no "bypassing the notebook UI to interact primarily via a web UI", no remote control | Not affected; the user runs cells | **Conflicts** |
| Paid, with a positive compute-unit balance | Fine | Lifts the free-runtime rule only |
| Every runtime: no deepfakes | Applies to content | Applies to content |
| No giving third parties access to Colab | Deliver files, not access | Same |

A free GPU is never guaranteed. Current Colab prices could not be read, because that page needs a browser.

Orchestrate mode also fails from this environment: `*.trycloudflare.com` is blocked, the tunnel has no login, and a dropped session loses the link.

## Security

Fixed:

1. The Hugging Face token was sent to every download and followed redirects to other hosts. It now goes only to huggingface.co, only for gated files.
2. A failed install could continue with unpinned code. It now stops.
3. The session cap did not cover installs and downloads. It now starts in cell 1.
4. "Run all" ended the session before the zip finished downloading. Teardown is now a tick box.
5. Drafts preselected a paid L4 GPU. They now preselect a T4.
6. Missing or truncated models did not stop the render. They now do.
7. After ingest, the manifest failed the director's own validation. Fixed.

Open, in order of importance:

1. 24 model entries follow a moving `main` version with no recorded size. The smoke test uses none of them.
2. Custom nodes' own Python requirements are not pinned.
3. `comfy_client.py` trusts file names sent by the server and sends `COMFY_API_KEY` to whatever address it is given. Only connect to servers you control.
4. The tunnel cell downloads the latest `cloudflared` with no checksum.
5. `OUTPUT = drive` gives the notebook access to your whole Google Drive. The draft uses `zip`.
6. 18 of 135 model files have no download link, so some routes need a file placed by hand.

## Next steps on Colab

1. Open the notebook: <https://colab.research.google.com/github/akashkorishetti10-dev/open-higgsfield-skills/blob/claude/funny-newton-wjn9u3/colab/draft-smoke-test.ipynb>
2. Runtime > Change runtime type > **T4 GPU**. If no T4 is offered, stop there: do not buy units for this test without deciding to.
3. In cell 1, leave everything as it is and tick `CONFIRM_SPEND`. That tick is the approval to use GPU time.
4. Runtime > Run all. Keep the tab open. The estimate is 20 minutes and 0.6 compute units on a T4, both unverified. The cap is 60 minutes.
5. The run stops at cell 11 with a reminder; that is expected. Check that `draft-smoke-test-google-colab-outputs.zip` has downloaded.
6. Tick `TEARDOWN` and run cell 11, or use Runtime > Disconnect and delete runtime.
7. Upload the zip to Claude Code. If a cell fails, send its error text, and for render errors `/content/comfyui.log`. Never send your token.

The first run is done (results above). The next test is LTX-2.5 on an L4 or larger. That one needs a paid runtime, accepted licences on Hugging Face and an `HF_TOKEN` Colab secret.
