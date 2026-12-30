# Faceless AI Shorts Factory — Make.com + ElevenLabs Automation Blueprint

Turn **1 single row in Google Sheets** into a retention-engineered YouTube Shorts / TikTok script, studio-quality ElevenLabs voiceover MP3, 9:16 visual scene prompts, and SEO description — automatically in **under 45 seconds**.

> **Want the ready-to-import Make.com JSON Blueprint + 10-Minute Setup Playbook + 15 Viral Shorts Hook Templates?**
>
> 👉 **[Get the Complete Blueprint on Gumroad ($9)](https://annpigeon.gumroad.com/l/wcjmcp)**

---

## Architecture Overview (6-Module Pipeline)

```text
Google Sheets (Watch Rows)
  └─▶ HTTP Request: LLM Strict JSON Mode (GPT-4o-mini / Claude / Gemini)
        └─▶ JSON Parser (Unpacks script, captions, 9:16 prompts, SEO)
              └─▶ HTTP Request: ElevenLabs TTS (eleven_multilingual_v2)
                    └─▶ Google Drive (Upload MP3 Voiceover)
                          └─▶ Google Sheets (Update Row -> READY_TO_PUBLISH)
```

### Module Breakdown
1. **Google Sheets (`Watch Rows`)** — Triggers whenever a new topic row is added.
2. **HTTP Request → LLM (`response_format: json_object`)** — Generates strict JSON containing `title`, `voiceover_script` (125–145 words with a 3-second hook), `captions_chunks` (12 short lines), `image_prompts` (4 vertical 9:16 scene prompts), and `description_seo`.
3. **JSON Parser** — Cleanly maps every structured field so downstream modules never break on markdown fences.
4. **HTTP Request → ElevenLabs TTS API** — Converts the script into a studio-quality MP3 via REST.
5. **Google Drive (`Upload a File`)** — Saves `{{title}}_voiceover.mp3` directly into your production folder.
6. **Google Sheets (`Update a Row`)** — Writes the title, script, SEO description, and Drive MP3 link back to your sheet and sets status to `READY_TO_PUBLISH`.

---

## Google Sheets Schema (`Topics` Tab, Columns A–I)

| Column | Header | Purpose |
| :--- | :--- | :--- |
| **A** | `Topic` | Core topic of the Short |
| **B** | `Hook_Angle` | 3-second scroll-stopping hook angle |
| **C** | `Target_Audience` | Who the Short is written for |
| **D** | `CTA_Link` | Call-to-action or destination link |
| **E** | `Status` | Auto-updated to `READY_TO_PUBLISH` |
| **F** | `Generated_Title` | Auto-filled SEO title |
| **G** | `Voiceover_Script` | Auto-filled 125–145 word narration script |
| **H** | `SEO_Description` | Auto-filled Shorts/TikTok description |
| **I** | `Audio_MP3_Link` | Auto-filled Google Drive MP3 link |

---

## Optimal ElevenLabs Voice Settings (Anti-Robotic Narration)

Default TTS settings often sound flat for vertical video. Use these exact parameters with `eleven_multilingual_v2`:

```json
{
  "model_id": "eleven_multilingual_v2",
  "voice_settings": {
    "stability": 0.42,
    "similarity_boost": 0.82,
    "style": 0.35,
    "use_speaker_boost": true
  }
}
```

- **`stability: 0.42`** — Adds natural expressive cadence so viewers don't swipe away in 2 seconds.
- **`similarity_boost: 0.82`** — Keeps the vocal tone crisp and consistent.
- **`style: 0.35`** — Punchy short-form pacing without over-exaggeration.

---

## Prerequisites & Setup Links

- **Make.com (Free Tier works):** [Register on Make.com](https://www.make.com/en/register?pc=cennguyen)
- **ElevenLabs (AI Voiceover API):** [Get started with ElevenLabs](https://try.elevenlabs.io/csm8euefmize)
- **LLM API Key:** OpenAI (`gpt-4o-mini`), or swap Module 2's endpoint to Claude / Gemini / OpenRouter.
- **Google Account:** Google Sheets + Google Drive.

---

## Skip the Manual Wiring — Import in 2 Minutes

You can build the 6 modules yourself using the architecture above, or grab the complete plug-and-play package (importable Make.com JSON blueprint, step-by-step setup guide, 15 proven viral Shorts hooks, and 3-minute CapCut desktop workflow):

👉 **[Faceless AI Shorts Factory — Make.com + ElevenLabs Automation Blueprint ($9)](https://annpigeon.gumroad.com/l/wcjmcp)**
