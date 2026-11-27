# Gemini Design Studio — a Claude Skill

**Turn Claude into a creative director that uses Google Gemini as its illustrator.**
Send a rough idea and your logo. Claude comes up with original concepts, writes an expert prompt, generates the image in Gemini, checks it, adds your logo, headline (including properly rendered **Arabic**), and CTA, then hands back a ready-to-post design.

> 🇪🇬 [النسخة العربية بالأسفل](#بالعربي)

---

## What it does

| Phase | What happens |
|---|---|
| **0. Brand read** | Reads identity from your logo (name, industry, personality). Logo colors are *optional*. Each concept gets its own art-directed palette. Prepares color / white / black logo versions. |
| **1. Creative engine** | Lists the cliché visuals for your subject and bans them. Builds 3 original concepts from 10 creative levers (visual metaphor, unexpected scale, cinematic moment, surreal-but-believable, material swap, radical angle…). Scores each one on novelty and clarity. |
| **2. Layout** | Picks the right aspect ratio and safe zones for the platform (feed, story, LinkedIn, cover, thumbnail, catalog, web hero). |
| **3. Prompt** | Writes a structured English prompt (concept, subject, composition, lighting, camera, palette, style). Asks for no text and no logos, so Gemini doesn't garble either. |
| **4. Generate** | Drives `gemini.google.com` in the browser with your own Gemini subscription. Uploads product references so the real product stays accurate. |
| **5. QA** | Downloads the full-resolution image and runs an 8-point check. Fixes issues for up to 3 rounds. |
| **6. Finish** | Adds the logo, headline, and CTA with Python, with correct Arabic shaping and RTL. |
| **7. Deliver** | Final design, a clean version, one bonus (alternate concept, another platform size, or an A/B headline), a caption, and the prompt for reuse. |

## Requirements

- **Claude** with Skills enabled. The **Claude desktop app** is recommended, because the skill uses Claude's built-in browser to operate Gemini.
- A **Google account signed in to Gemini** in that browser. Any plan works; image limits depend on your plan.
- Claude needs access to your **Downloads** folder so it can pick up the generated image. It asks once.

No Gemini API key or billing is needed. The skill uses the Gemini web app.

## Install

**Claude.ai / Claude desktop app**
1. Download this repo as a ZIP, or zip only the `gemini-design/` folder.
2. In Claude, go to **Settings → Capabilities → Skills → Upload skill**, then select the zip.

**Claude Code**
```bash
git clone https://github.com/engabdulrahmanpkheet/gemini-design-skill.git
cp -r gemini-design-skill/gemini-design ~/.claude/skills/
```

## Use it

Attach your logo and describe the design, for example:

> "Facebook ad for a smart lock with a built-in camera, CTA: order on WhatsApp"
> "LinkedIn cover for an access-control company"
> "صمم بوست انستجرام لعرض خصم 20% على كاميرات المراقبة"

## Notes and limits

- Gemini has daily image limits, and its images may carry Google's watermark / SynthID.
- On-image text uses only what you provide. The skill never invents prices, specs, or offers.
- No third-party logos, real people's likenesses, or copyrighted characters.

## License

[MIT](LICENSE). Use it, fork it, improve it. PRs are welcome.

---

## بالعربي

**Skill لـ Claude بيخليه يشتغل كمدير إبداعي، وGemini هو اللي بيرسم.**
ابعت اللوجو وفكرة بسيطة. Claude بيعمل الآتي:
- يطلّع 3 أفكار مختلفة بعد ما يستبعد الأفكار المستهلكة.
- يكتب برومبت احترافي.
- يولّد الصورة في Gemini بحسابك.
- يفحص الجودة.
- يحط اللوجو والعنوان بخط **عربي سليم** والـ CTA.
- يسلّمك التصميم جاهز للنشر، ومعاه كابشن والبرومبت.

**المتطلبات:** تطبيق Claude للديسكتوب، وحساب Gemini متسجّل في البراوزر اللي جوّه التطبيق. مش محتاج API key.

**التثبيت:** نزّل الريبو كـ ZIP (أو اضغط مجلد `gemini-design` بس)، وبعدين ارفعه من **Settings → Capabilities → Skills**.
