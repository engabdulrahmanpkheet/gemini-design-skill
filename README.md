# Gemini Design Studio — a Claude Skill

**Turn Claude into a creative director that uses Google Gemini as its photographer.**
Send a page link, your logo, and a rough idea. Claude learns your brand's visual style from the page, plans a realistic scene that explains your product at a glance, generates it in Gemini, checks it, and finishes it with your logo, headline (with properly rendered **Arabic** and other RTL text), and CTA. You get back a post that fits your feed and is ready to publish.

Works for **any brand, any industry, any language**. No brand is hard-coded in the skill; every brand is learned fresh from what you send.

**Hands-free.** You send the brief; Claude does the rest. No uploading, dragging, clicking or approving during a run: reference images are injected into Gemini automatically, and finished designs are saved to your Downloads folder.

> 🇪🇬 [النسخة العربية بالأسفل](#بالعربي)

---

## What it does

| Step | What happens |
|---|---|
| **Style DNA** | Reads any page link (Facebook, Instagram, TikTok, LinkedIn, X, Pinterest, Behance, YouTube, a website, or a folder of past posts). Finds your post families and weights the ones with the best engagement. Samples exact colors with code and writes a style card: layout grammar, colors, typography, imagery, signature elements, copy voice, formats. |
| **Keep / Flex / Fresh** | Keeps what makes your page recognizable, changes the scene and concept every time, and adds exactly one fresh touch per design. |
| **Glance Test** | Every design must explain *what it is, what it does, and who it's for* in 2 seconds. It shows the product in real use, in a real place, at the moment it delivers value. An industry guide covers security, food, fashion, real estate, health, education, SaaS, industrial, retail, and events. |
| **Smart screens** | Any device or app screen in the shot gets a meaningful UI built in code (for example, a verified face with a check, or an order confirmed). Small screens also get a magnified callout. |
| **Playbooks** | 15 content types: product card, use-case scene, offer, launch, tips/infographic, carousel, before/after, event, case study, testimonial (real quotes only), occasion, hiring, cover, thumbnail, and A/B ad sets. |
| **Generate** | Drives `gemini.google.com` in the browser with your own Gemini account. Uploads your product photo so the real product stays accurate. |
| **QA** | Downloads the full-resolution image and runs a checklist. Fixes issues for up to 3 rounds. |
| **Finish** | Adds the logo, headline, benefit chips, callouts, CTA, and QR code (verified) with Python, following your page's layout grammar. |
| **Feed-fit preview** | Places the new post inside a screenshot of your real grid so you can see it belongs. |
| **Deliver** | Final design, a clean version, the feed-fit preview, one bonus (story size, alternate, or A/B headline), a caption in your page's voice, and the prompt. |

## Requirements

- **Claude** with Skills enabled. The **Claude desktop app** is recommended, because the skill uses Claude's built-in browser to read pages and operate Gemini.
- A **Google account signed in to Gemini** in that browser. Any plan works; image limits depend on your plan.
- Claude asks once for access to your **Downloads** folder so it can pick up generated images.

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

Attach your logo and product photo, add your page link, and describe the post. For example:

> "Here's our Instagram: instagram.com/yourbrand. Make a launch post for this espresso machine, CTA: order on our website"
> "Use our Facebook page style and make an offer post for these smart locks"
> "صمم بوست بنفس ستايل صفحتنا ده لجهاز الحضور والانصراف"

## Notes and limits

- Gemini has daily image limits, and its images carry SynthID.
- On-image text uses only what you provide. The skill never invents prices, specs, results, quotes, or reviews.
- Event, team, and project posts use your real photos. No fake people at real events.
- No unauthorized third-party logos, real people's likenesses, or copyrighted characters.

## License

[MIT](LICENSE). Use it, fork it, improve it. PRs are welcome.

---

## بالعربي

**Skill لـ Claude بيخليه يشتغل كمدير إبداعي، وGemini هو المصوّر.**
ابعت لينك صفحتك واللوجو والفكرة. Claude هيعمل الآتي:
- يقرا ستايل الصفحة ويطلّع منه **Style DNA**، فيه الألوان بالكود، والخطوط، وترتيب العناصر، والعناصر اللي بتميّزك، وأسلوب الكلام.
- يصمم مشهد واقعي يشرح المنتج من أول نظرة.
- يولّد الصورة في Gemini بحسابك ويراجع جودتها.
- يحط اللوجو والعنوان بخط **عربي سليم**، والـ CTA، وQR.
- يوريك البوست الجديد وسط بوستات صفحتك الحقيقية، عشان تتأكد إنه ماشي معاهم.

بيشتغل مع **أي براند وأي مجال وأي لغة**، ومفيش أي براند محفوظ جواه.

**من غير ما تلمس حاجة.** إنت تبعت الطلب، والباقي عليه: مش هتحتاج ترفع ملف أو تسحبه أو تضغط أو توافق على حاجة وهو شغال. صورة المنتج بتتحط في Gemini أوتوماتيك، والتصميمات النهائية بتتحفظ في فولدر Downloads عندك.

**المتطلبات:** تطبيق Claude للديسكتوب، وحساب Gemini متسجّل في البراوزر اللي جوّه التطبيق. مش محتاج API key.

**التثبيت:** نزّل الريبو كـ ZIP (أو اضغط مجلد `gemini-design` بس)، وبعدين ارفعه من **Settings → Capabilities → Skills**.
