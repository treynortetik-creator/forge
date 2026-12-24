# Generation models — OpenRouter, lists checked 2026-12-24

Key in `.env` as `OPENROUTER_API_KEY`. Never echo it.

---

## 🖼️ Image

Two lists, both readable without a key (15 and 71 models on 2026-12-24):

```bash
curl -sS https://openrouter.ai/api/v1/images/models    # every image model: POST /api/v1/images
curl -sS https://openrouter.ai/api/v1/models \
 | python3 -c "import json,sys;[print(m['id'],'|',m['name']) for m in json.load(sys.stdin)['data'] if 'image' in (m.get('architecture',{}).get('output_modalities') or [])]"
                                                       # the subset that also takes /api/v1/chat/completions
```

`POST /api/v1/images` takes `model` and `prompt` (optional `aspect_ratio`, `resolution`, `n`, `input_references`). Models served only there fail on `/chat/completions`.

| Model ID | Marketing name | $/image-output token | Use it for |
|---|---|---|---|
| `google/gemini-3-pro-image` | **Nano Banana Pro** | 0.00012 | **The quality tier.** Hero images, anything that carries a page |
| `google/gemini-3.1-flash-image` | **Nano Banana 2** | 0.00006 | **The workhorse.** Default choice |
| `google/gemini-3.1-flash-lite-image` | Nano Banana 2 Lite | 0.00003 | Bulk, thumbnails, variations |
| `openai/gpt-5.4-image-2` | **GPT-5.4 Image 2** | 0.00003 | ⭐ **Best at text inside the image** and at following a long compositional prompt. This is what people usually mean by "ChatGPT Image 2" |
| `google/gemini-2.5-flash-image` | Nano Banana (original) | 0.00003 | Superseded; listed to expire 2027-03-15 |

**Newer, listed but not compared here:** `google/gemini-nano-banana-3`, `google/gemini-nano-banana-2.1`, `openai/gpt-image-2.6-sunburst` (detail, text-heavy), `openai/gpt-image-2.6-flare`, `openai/gpt-image-2.5-flare` (the one `game-forge` used). Try one against the table's pick before switching.

**Picking between the two families:** Gemini/Nano Banana is stronger on photographic realism, lighting
and material. GPT-5.4 Image 2 is stronger on **legible text in the image**, diagram-like layouts, and
obeying a precise multi-part instruction. If the image contains words, go OpenAI.

**Cost is negligible** — fractions of a cent. Generate 6 variations and pick, per Anti-Slop Rule 3
(AI for volume, human for judgment). Do not ask permission for image generation.

---

## 🎬 Video — the SEPARATE `/api/v1/videos` async API

🔴 **Video models are NOT in `/api/v1/models`.** That endpoint does not list them. Grepping it
"proves" video does not exist and the proof is worthless. **That mistake is easy to make, and easy to repeat.**

```
GET  /api/v1/videos/models                      ← THE LIST (no key). Check HERE.
POST /api/v1/videos                             ← submit; returns {id, polling_url, status:"pending"}
GET  /api/v1/videos/{jobId}                     ← poll until status == "completed"
GET  /api/v1/videos/{jobId}/content?index=0     ← download the mp4
```
A GET on `/api/v1/videos` returns **404 — it is POST-only.** That 404 is what made it look absent.

**Query the list before naming a model or a version.** It changes fast: 37 entries on 2026-12-24,
including `bytedance/seedance-2.6`, `-2.5`, `-2.0`, `-2.0-fast`, `google/veo-3.1` (`-fast`, `-lite`),
`google/gemini-omni-1.2-flash`, `minimax/hailuo-3`, `-3-max`, `alibaba/wan-3.0`, `heygen/heygen-video-1`,
`black-forest-labs/flux-3-1-video` and `runway/gen-4.5`. Each entry states its own
`supported_durations`, `supported_resolutions` and `supported_frame_images`.

### Working image-to-video request

```json
{ "model": "bytedance/seedance-2.0",
  "prompt": "…describe what should MOVE, not what the image contains…",
  "frame_images": [{ "type": "image_url", "frame_type": "first_frame",
                     "image_url": { "url": "data:image/jpeg;base64,…" } }],
  "duration": 5, "size": "1280x720", "generate_audio": false }
```
`frame_type` is **required** per frame image: `first_frame` | `last_frame`. Durations 4-15s. Sizes
480x480 → 5040x2160. `seed` and `generate_audio` supported.

⚠️ **POST with `curl -d @file`.** A base64 image inline blows the argv limit
(`OSError: [Errno 7] Argument list too long`).
⚠️ **`/chat/completions` does NOT work for video** — returns a bare `500`, which reads like an outage
and is actually the wrong endpoint.

### 💰 Real cost, not the sticker

The `/videos/models` entries carry `pricing_skus` (per second or per video token, model by model).
Treat them as a floor. Observed billing on 2026-08-07: a **5-second 1280x720 Seedance 2.0 clip cost
$0.756** against an advertised $0.06726/sec (which implies $0.34).

**Budget 2× the advertised per-second price.** Four clips ≈ $3, over the $1 dry-run threshold.
**Quote the real number and ask before submitting.**

### When video is the wrong tool

Blender 2.5D displacement moves a **camera** over static geometry. Real parallax, but **the content
does not animate** — a clock rendered that way does not tick. Called correctly at the time:

> *"You didn't really animate the image. You just did a zoom-in/zoom-out feature."*

**Camera moves → Blender, free. Subject moves → Seedance, $0.75.** Do not sell the former as the
latter.

---

## Text-to-3D, inside the `blender-assets` MCP

- **Hyper3D / Rodin** — ships a free-trial key (`vibecoding`), rate-limited
- **Hunyuan3D** — Tencent, text-to-3D
- **Sketchfab** — needs an API key, **not configured**
- **PolyHaven** — the default, CC0, no key

---

## Model routing note

Rauch's rule, which applies here: *"If I'm talking to an agent interactively, I want fast. If the
agent is doing an asynchronous job, I want accuracy."* Interactive iteration on a look → Nano Banana 2
Lite, 6 cheap variations. The final hero asset that ships → Nano Banana Pro or GPT-5.4 Image 2, once.

---

## 🔴 Deprecations — verified at the vendors' own docs, 2026-08-13

**Do not build on these. Both were checked by fetching the vendor deprecation tables directly.**

| Model | Shutdown | Replacement |
|---|---|---|
| `imagen-4.0-generate-001`, `-ultra-`, `-fast-` | **2026-08-17** | `gemini-3.1-flash-image` |
| `sora-2`, `sora-2-pro`, and the OpenAI **Videos API** itself | **2026-09-24** | **none — the column is `---`** |

**Imagen 4** was verified by me at `ai.google.dev/gemini-api/docs/deprecations`; the table lists all
three IDs shutting down 2026-08-17 with `gemini-3.1-flash-image` as the replacement. *(A research
agent initially reported this as independently double-verified when it was not. It is verified — at
the primary source, by the main session. Recording that because laundered corroboration is worse than
an honest single source.)* **Nothing in this repo referenced Imagen**, so nothing broke.

**Sora** is no longer in OpenRouter's video list (checked 2026-12-24); do not build on it. There is
still no Runway Gen-5 and no Veo 4 in that list.

### Routing note
Aggregators were price-checked against direct vendors on 2026-08-13 and showed **no markup**, so route
through an aggregator: going direct buys nothing and can cost you expiring prepaid units or
region-locked hosts. Coverage changes: on 2026-12-24 OpenRouter lists no Kling video model and no
Ideogram image model, so go elsewhere for those.

⚠️ **Recraft brand styles are V2/V3 only.** Verbatim from their docs: *"Styles are not supported on V4
and V4.1 models... The `style` and `style_id` parameters only apply to V2 and V3 models."* Only
`recraftv2`, `recraftv2_vector`, `recraftv3`, `recraftv3_vector` accept a custom `style_id`. So
brand-locked vector means `recraftv3_vector` at $0.08/image, and **you cannot combine V4.1 quality
with a custom brand style.** That is an architecture fork, not a footnote.

OpenRouter also lists `recraft/recraft-v4-styles*` models (2026-12-24), which take a style reference image
rather than a `style_id`; not tested here.
