---
name: blotato-web
description: Drive Blotato's website in Drew's logged-in Chrome with OpenCLI for what the API can't do: pick an exact image or video model, use an uploaded picture as a reference with an Edit model, animate an uploaded photo, or read the in-app prompts. Use when the blotato-image or video skill says "web route", or Drew says "on the website", "with OpenCLI", "Kling", "Veo", "edit model".
---

# blotato-web (OpenCLI route)

Status 2026-09-19 night: **proven on David's Windows machine too.** Two-reference image (30),
Framepack animate (55) and Veo 3.1 Fast baked-voice clip (200) all ran through OpenCLI. The click
paths, the model/price tables and the OpenCLI traps (stale refs, React selects, the native file
input) are in `docs/web-abilities.md`; the driver is `scripts/blotato/web.py`. Per-machine paths
live in `config/machine.json` (Windows: opencli.cmd under ~/.local/share/opencli-tool, portable
Node in ~/tools/node).

**Run it like this** (the binary is not on `PATH`, so `which opencli` finds nothing):
```
export OC=/home/drewp/.local/share/opencli-tool/node_modules/.bin/opencli
$OC profile list        # ets3mbsm - connected v1.0.24
```
`$OC doctor` reports the extension as missing even when it is connected. **Trust `profile list`.**
The session drives the **active tab** and drifted back to `/agent` twice during a check, so re-`open`
the URL before each step, or keep Blotato in its own window.

Verified so far: `my.blotato.com` is logged in, and the video editor's left rail has
**Text / Caption / Image / Shapes / Video / Audio** - the `Image` tool is where the click path starts.
This route owns **image-to-image (I2)**: no API template exposes an Edit model, and Drew confirmed
the website does it.

## How OpenCLI actually attaches (verified from its docs, v1.8.8)
- It does not launch Chrome. It talks to the **Browser Bridge extension** inside the Chrome that's
  already open, through a local daemon on `localhost:19825`.
- So the Chrome profile logged into Blotato (`ets3mbsm`) must have the extension installed, and that
  Chrome must be open. Then:
  ```
  opencli doctor
  opencli profile list            # shows the connected profile(s)
  opencli profile use <name>      # or --profile / OPENCLI_PROFILE
  ```
- Sessions are named. Everything below uses session `blo`:
  ```
  opencli browser blo open https://my.blotato.com/videos
  opencli browser blo state                 # numbered [N] refs for every control
  opencli browser blo click <ref|css>
  opencli browser blo type <ref> "text"     # fill <ref> "text" to replace
  opencli browser blo select <ref> <option>
  opencli browser blo upload <ref> C:\path\file.png
  opencli browser blo wait text "Done" --timeout 600000
  opencli browser blo screenshot runs/web/step.png
  opencli browser blo get url|text|value <ref>
  opencli browser blo close
  ```
  Add `-f json` for machine output; non-interactive; exit 69 = bridge down, 75 = timeout.
- Saved command sets ("adapters") are hand-written JS at `~/.opencli/clis/blotato/<command>.js`,
  scaffolded with `opencli browser init blotato/<command>`, checked with `opencli browser verify`.
  Write one only after the click path below has been done by hand twice and worked both times.

## First thing to check on Drew's computer (free, no credits)
Goal: find where the **Edit** image models live in the app and whether they take an uploaded picture.
1. `open https://my.blotato.com` → `state` → screenshot. Find "Photo / Video" or "AI Images".
2. Open the image maker. `state` again. List every model in the model picker: expect Realistic
   (Recraft), Best for Text (Nano Banana 2), Creative (Flux) and, hopefully, the **Edit** models
   (Nano Banana Edit, Nano Banana 2 Edit, Nano Banana Pro Edit, Seedream 4.5 Edit).
3. If an Edit model exists: pick it and look for an **upload / reference image** control. Screenshot.
4. In the video editor (Videos → New → a template → "Need more customization" → Image Source →
   Upload Image): confirm the upload control and the "Create Animated Image" button and its model
   list (Framepack, Kling 1.5 Pro, Kling 1.6 with end image, Veo…).
5. Write what was found into `docs/generation-types.md` under "Blotato route" for I2 and V2/V3, with
   screenshots in `runs/web/` (not in git) and the click path in this file.

## Spending rule (same as the API)
Before any click that generates: say the model, the cost from the credit table, the run name and the
limit left; get "A" from Drew; only then click. Log it with `scripts/blotato/meter.py` (`record`) so
one ledger covers both routes. Screenshot before and after every generation click.

## Known risks
- Website changes break click paths; keep the API for everything the API can do.
- OpenCLI issue #672: connecting with several Chrome profiles open can fail; close other profiles.

## Verified click path for Edit models (2026-09-21, The Aldus logo session)
- Start OpenCLI: launch Windows Chrome `--profile-directory=Default` (the kidquick360 profile has the extension), then `opencli daemon restart`; `profile list` then shows `ets3mbsm — connected`.
- Make a free scratch project via API: `Image Slideshow with Text Overlays` with your uploaded image as `imageSource`, `render: false`. Open `https://my.blotato.com/video-editor/<id>`.
- Left rail **Image** → **Generate** tab (role=tab; don't click the big Generate button by mistake) → model dropdown lists `nano-banana/edit`, `nano-banana-2/edit` (30 cr), `nano-banana-pro/edit`, `seedream/v4.5/edit` → **Aspect Ratio** (16:9, 1:1, 9:16, 4:5, 5:4) → **Reference Images → Pick images** opens "Select images (0/14)" from scene images or Upload → prompt textarea → Generate.
- Result: ~40–60 s, lands as a new timeline clip; the full-size URL is the `<img>` in the panel preview (x<380, y 200–360). 1024×1024 for 1:1. Measured 30 credits for nano-banana-2/edit. It **keeps the reference shape** (logo held exactly).
- Helper functions: `the aldus/brand/logo-runs/blotato-web-helpers.sh` (`setup`, `gen`, `grab`, `run`).
- ⚠️ Known issue (2026-09-21, 14:10+): after ~14 good runs, every new edit generation was **charged (30 cr) but stuck on "Generating"** with a red **"Disconnected"** badge, even in a fresh project, and never finished after reloads. 180 credits lost. Run ONE test and confirm it returns before queueing more; if "Disconnected" shows, stop.
- ✅ **Root causes found (same day):** (1) the Blotato Chrome window was **minimized**, so `document.visibilityState` was `hidden` and results never landed; restore it without focus (PowerShell `ShowWindow(h,4)`; check `ev "document.visibilityState"` = `visible` before every run). (2) Using a **Blotato-generated image (`videogen2-img-*.jpg`) as the reference** returned empty (0-byte) results. Always re-upload the reference yourself (presigned upload as PNG) and pick that. With both fixed, 5 of 6 runs worked; 1 still came back 0 bytes (check `content-length` and rerun if 0).
