# AI Video Prompt Templates (2026) — Seedance 2.6, Kling 4.5, Veo 3.1, HappyWan & Wan 3.0

Copy-paste **production prompt blueprints** and **JSON shot templates** tested for **December 2026** AI video models — complete with camera language, native audio cues, keyframe workflows, and real per-clip credit estimates.

- **Free Reverse-Prompt Tools (No Login):** [Video to Prompt](https://aivd.ai/video-to-prompt?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) · [Image to Prompt](https://aivd.ai/image-to-prompt?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) · [Video Frame Extractor](https://aivd.ai/video-frame-extractor?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) · [Cost Calculator](https://aivd.ai/video-cost-calculator?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)
- **Full Online Prompt Library:** [aivd.ai/prompts](https://aivd.ai/prompts?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)
- **Run All Models on One Pay-As-You-Go Balance:** [aivd.ai Video Studio](https://aivd.ai/aivd-video?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) (packs from [$4.9 / 375 credits](https://aivd.ai/pricing?buy=prod_aivd_pack_trial&utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates), valid 1 year, no subscription, auto-refund on failed runs)

---

## 1. The 4-Part 2026 AI Video Prompt Formula

Modern 2026 engines (**Seedance 2.6**, **Kling 4.5**, **Veo 3.1**, **HappyWan**, **Wan 3.0**) perform best with concise, deterministic shot direction instead of adjective spam:

```text
[Shot & Lens] + [Subject & Keyframe Anchor] + [Chronological Action Beats (0s -> 5s)] + [Lighting, Color & Native Audio]
```

> **Pro Cost-Saving Tip:** Generate your locked hero still frame first on **Seedream 5.5** (6 cr), **GPT Image 2.6 Sunburst** (7 cr), or **Nano Banana Pro** (30 cr), then animate via image-to-video. Draft motion at **480p** (`Kling 4.5` 8 cr/s or `Wan 3.0` 6 cr/s + audio) before rendering the winning take at **1080p** or **4K**.

---

## 2. High-Converting Ecommerce & Product Ad Prompts

| # | Use Case | Recommended Model | Est. 5s Cost | Prompt Blueprint |
| --- | --- | --- | ---: | --- |
| 1 | **Luxury Beverage Pour** | Seedance 2.6 (720p + audio) / Veo 3.1 Lite (1080p) | 75–220 cr | `Macro 85mm locked tripod shot of a frosted amber glass bottle on wet black slate. Golden cold-brew coffee pours slowly over clear square ice cubes, condensation droplets rolling down glass, crisp studio rim light. Audio: glass clink, crisp fizzing pour, quiet studio ambience.` |
| 2 | **Skincare Serum Macro** | Kling 4.5 (1080p) / HappyWan (720p) | 75–160 cr | `Slow 15-degree orbital dolly around a frosted glass dropper bottle resting on pale travertine stone. Morning sunlight casts caustic water ripples across the wall; a single translucent serum drop glides smoothly down the bottle shoulder. Shallow depth of field, commercial beauty grading.` |
| 3 | **Sneaker Runway Reveal** | Kling 4.5 (480p draft → 1080p) | 40–160 cr | `Low-angle 24mm push-in shot on wet concrete street at dusk. A futuristic white-and-lime running shoe lands firmly into a shallow puddle, sending a crisp slow-motion radial water splash illuminated by cool cyan streetlights, then settles razor-sharp in frame.` |
| 4 | **Tech Gadget Unfold** | Wan 3.0 (720p + audio) | 55 cr | `Overhead 50mm top-down studio shot on matte charcoal desk. Matte anodized aluminum earbuds case smoothly clicks open on its own, subtle white LED pulsing softly as soft overhead key light sweeps across beveled edges. Audio: crisp magnetic snap and gentle electronic chime.` |

More ecommerce & UGC blueprints: [`prompts/ecommerce-ugc-prompts.md`](./prompts/ecommerce-ugc-prompts.md) · Live guide: [Product Photo to Video Ads](https://aivd.ai/use-cases/product-ads?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates).

---

## 3. Native-Audio & Dialogue Prompts (Seedance 2.6 / Veo 3.1 / HappyWan)

Keep spoken lines under 8–10 words per 4–5 second clip and anchor every sound effect to a visible object:

```text
Medium close-up handheld 35mm shot in a cozy rain-streaked Tokyo cafe at night. A young woman in an oversized cream sweater lifts a steaming ceramic matcha cup, looks toward camera with a relaxed smile, and says naturally: "Wait until you taste the roasted foam." Warm tungsten key light, soft bokeh streetlights outside. Audio: gentle rain tapping glass, ceramic saucer clink, quiet cafe hum.
```

```text
Wide static 28mm shot of a wooden cabin porch overlooking misty pine mountains at sunrise. Thick morning fog drifts slowly across the valley as a cast-iron kettle begins whistling gently on a camp stove. Warm amber rim light through pine needles. Audio: crisp morning birdsong, soft kettle steam whistle, gentle wind through needles.
```

---

## 4. Kling 4.5 Long-Take Camera Choreography (10s–45s)

Kling 4.5 excels at sustained single-take camera trajectories (480p draft: **8 cr/s**, 1080p final: **32 cr/s**):

```text
Continuous 15-second Steadicam tracking shot starting behind a lone cyclist riding down an empty neon-lit Osaka alley after rain, smoothly arcing around to a front three-quarter profile as paper lanterns sway overhead, then tilting upward to reveal a glowing monorail gliding across the night sky. Natural wet asphalt reflections, 24fps anamorphic film grain.
```

---

## 5. Structured JSON Prompt Template (`prompts/video-prompts-2026.json`)

Structured JSON prompts improve repeatability across batch ad pipelines and agent workflows:

```json
{
  "id": "ugc-skincare-hook-01",
  "recommended_models": ["veo-3-1-lite", "seedance-2-6", "happywan"],
  "duration_sec": 5,
  "aspect_ratio": "9:16",
  "camera": {
    "shot_type": "selfie_medium_closeup",
    "lens_mm": 28,
    "movement": "subtle natural handheld sway"
  },
  "subject": "Woman in her late 20s in a bright sunlit bathroom mirror reflection, holding a minimalist glass serum bottle",
  "action_beats": [
    "0-2s: holds bottle toward lens with enthusiastic raised eyebrows",
    "2-5s: applies two drops cleanly onto cheek with natural smile"
  ],
  "lighting": "soft north-facing window daylight, realistic skin texture, zero plastic smoothing",
  "audio": {
    "ambience": "quiet bright room tone",
    "foley": "subtle glass dropper click",
    "dialogue": "Okay, this five-second glow actually shocked me."
  }
}
```

Explore all **20 structured JSON prompts** in [`prompts/video-prompts-2026.json`](./prompts/video-prompts-2026.json) and anime/character-sheet playbooks in [`prompts/anime-cinematic-prompts.md`](./prompts/anime-cinematic-prompts.md).

---

## 6. Model Selection Cheat Sheet (Dec 25, 2026 Live Rates)

| Goal | Best Model | Rate (cr/s) | Entry Pack Cost | Live Link |
| --- | --- | ---: | ---: | --- |
| Cheapest audio hook testing | **Wan 3.0 (480p)** | 6 cr/s | $0.13–$0.16 (2s) | [Wan 3.0](https://aivd.ai/models/wan-3-0?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) |
| Long 15s–45s camera shots | **Kling 4.5** | 8 (480p) / 32 (1080p) | $0.27–$0.31 (3s) | [Kling 4.5](https://aivd.ai/models/kling-4-5?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) |
| Budget 1080p + Google sound | **Veo 3.1 Lite** | 10 (720p) / 15 (1080p) | $0.44–$0.52 (4s) | [Veo 3.1 Lite](https://aivd.ai/models/veo-3-1-lite?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) |
| All-around value + audio | **HappyWan** | 8 / 15 / 31 cr/s | $0.18–$0.21 (2s) | [HappyWan](https://aivd.ai/models/happywan?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) |
| Flagship 4K + native audio | **Seedance 2.6** | 44 / 109 / 174 cr/s | $1.95–$2.30 (4s) | [Seedance 2.6](https://aivd.ai/models/seedance-2-6?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates) |

### Deep-Dive Prompt & Cost Guides (Dec 2026)

- [Seedance 2.6 Prompt Guide & Camera Templates](https://aivd.ai/blog/seedance-2-6-prompt-guide-and-camera-templates?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)
- [Kling 4.5 Prompt Guide & 45-Second Multi-Beat Workflow](https://aivd.ai/blog/kling-4-5-prompt-guide-45-second-workflow?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)
- [Kling 4.5 vs Veo 3.1 & Veo 3.1 Lite Cost Per Second](https://aivd.ai/blog/kling-4-5-vs-veo-3-1-cost-quality?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)
- [Seedance 2.6 vs Veo 3.1 Native Audio & 4K Pricing](https://aivd.ai/blog/seedance-2-6-vs-veo-3-1-audio-pricing?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)
- [Kling 4.5 vs Wan 3.0 1080p Comparison](https://aivd.ai/blog/kling-4-5-vs-wan-3-0-pricing-comparison?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)
- [Interactive Free AI Video Cost Calculator](https://aivd.ai/video-cost-calculator?utm_source=github&utm_medium=referral&utm_campaign=ai_video_prompt_templates)

## License

MIT License — copy, remix, and use in commercial video pipelines freely.
