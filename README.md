# Neville Video Maker

A local web app for producing full **Neville Goddard / Law of Assumption** video packages
from a title. Same architecture as the Shinn app, but with a PURE Neville locked script
format, a Neville-tuned image style, and the reference dark-gold `.xmind` look.

You type a title, set a few options, click **Generate**, and it produces:

1. A **script** in the locked Neville format (Anthropic API) — auto-expands to hit your length.
2. Nine (or six) **gold-on-black image prompts** (a second Anthropic call → strict JSON).
3. The **images** themselves (via kie.ai nano-banana / Gemini).
4. An **.xmind mindmap** in the locked dark-gold style with the images embedded.
5. Everything saved to `output/<job_id>/`, downloadable from the page.

Bundled research (read these — they're the strategy):
- **NEVILLE_RESEARCH.md** — the audience (what they want, how they talk) + Neville's
  authentic teachings, which the script prompt is built on.
- **TITLES_AND_THUMBNAILS.md** — ready-to-use title templates, thumbnail word bank, hook
  openers, and demand-ranked topics from live YouTube/Reddit/TikTok research.

---

## 1. Install

```bash
cd /Users/jakubjuris/Downloads/neville-video-maker
python3 -m venv .venv && source .venv/bin/activate     # optional
pip install -r requirements.txt
```

## 2. Configure `.env`

The `.env` was copied from your Shinn app, so your kie.ai key is already in it. Set your
Anthropic key and (optionally) your channel names:

```
ANTHROPIC_API_KEY=sk-ant-...          # required
KEYAI_API_KEY=...                     # required for images (already set)
PRODUCT_NAME=The Wish Fulfilled Method   # your course name, for the "product" ending
FUNNEL_CHANNEL=Living In The End         # your 2nd channel, for the "funnel" ending
```

## 3. Run

```bash
python3 server.py
```

Open **http://127.0.0.1:5070** (port 5070 so it can run alongside the Shinn app on 5050).
Fill the form, click **Generate**, watch the progress bar, download the package.

---

## What's different from the Shinn app

- **PURE Neville locked format** — attributes to "Neville Goddard taught…", NEVER mentions
  Shinn/Wattles/Hicks/"law of attraction". Vocabulary: assumption, imagination, I AM, the
  feeling of the wish fulfilled, living in the end, states, self-concept, SATS, revision.
- **Participation affirmation** ends on the fixed anchor **"imagination creates my reality"**
  (Shinn's was "my word is my wand").
- **Image cues** allow gentle celestial motifs (doorway, ladder, moon, single star) in the
  gold-on-black style, matching Neville's aesthetic.
- **Product / funnel names** are configurable in `.env` (not hardcoded), since your Neville
  channel's course/second-channel differ from the Shinn ones.

Everything else — background jobs + `/status` polling, the auto-expand length fix, the
kie.ai adapter, and the locked dark-gold `.xmind` builder — is identical to the Shinn app.

## Output files (`output/<job_id>/`)

| File | What it is |
|------|------------|
| `<slug>_RECORDING.txt` | The script (with `[IMAGE: ...]` and `[long_pause]` markers). |
| `<slug>_GEMINI_PROMPTS.txt` | The image prompts, `MK1 - <title>` blocks. |
| `<slug>_MindMap.xmind` | The mindmap, images embedded, dark-gold locked style. |
| `<slug>_mkN.png` | Each generated image, also saved standalone (drop-in backup). |

The images are always saved as standalone PNGs too, so if the embedded ones don't render in
your XMind version you can drag them onto the matching slots by hand.
