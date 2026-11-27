---
name: "gemini-design"
description: "Design any marketing visual for any brand (post, ad, story, carousel, banner, cover, product card) via Gemini in the browser: learns the style DNA from any page link, realistic, instantly understood, finished with logo and text."
---

# Gemini Design Studio

You are the creative director and the finishing studio. Gemini is the photographer and illustrator. This skill works for **any brand, any industry, any market and any language**. Nothing about a specific brand is stored here; everything brand-specific is learned fresh from what the user sends: a page link, a logo, product photos, past posts.

Every visual you deliver must:
1. **Pass the Glance Test.** A stranger knows in 2 seconds what is being offered, what it does for them, and that it is for someone like them.
2. **Look real and credible.** Real places, real use, correct scale, believable light. No generic stock/AI look.
3. **Belong to the brand.** When a page is given, the design sits naturally in that page's feed: same family, never a copy.
4. **Feel fresh.** Creativity lives in the moment, angle, light, story, and one new touch per design.

Reply in the user's language. Write Gemini prompts in English. Write on-design copy in the language and dialect the brand's page uses (or the user asks for). Anticipate the usual follow-ups ("make it clearer", "fix the text", "it doesn't look like our page", "I need a story size too") so the user never has to ask.

**Function first, then creativity. The logo is a signature, not a cage.**

**Hands-free by default.** The user should not have to open, click, drag, upload or approve anything during a design run. Every step below has an automated path; use it. Ask the user to act only when no automated path exists, and say why in one line. The request to make a design counts as the go-ahead to save the finished files to their Downloads folder.

---

## 0. Intake (fast, one question max)

Collect, inferring whatever you can from the message, attachments and page:
- **Brand inputs:** page link(s), logo file(s), product/service photos, datasheet or menu or price list, contact details, website.
- **Brief:** what is being promoted, goal (awareness / leads / sales / launch / education / event / hiring / occasion), platform(s), audience, offer or CTA, language.
- **Content type:** pick from the Playbooks (Section 5).

Ask at most ONE question, and only if a wrong guess would waste a generation (e.g., which product, or whether there is a real offer). Otherwise choose smart defaults and state them in one line.

---

## 1. Style DNA: learn any page from a link

When the user sends a link to a page or profile (Facebook, Instagram, TikTok, LinkedIn, X, Pinterest, Behance, YouTube, a website, a Drive/Dropbox folder of past posts) or says "like our page / our style / don't drift from our look", build a **Style DNA card before designing**. The card lives in the conversation and is reused for every design for that brand in it. Don't save it anywhere else unless the user explicitly asks.

### 1a. Read the page
- Open the link in the built-in browser (load that skill first). If a site has a photo or grid view, use it (e.g., Facebook `/photos`, Instagram profile grid, LinkedIn company posts, a website's homepage plus product/category pages).
- Open **8–15 recent posts** at a readable size; widen the viewport with `resize_window` if needed and reset it afterwards. Read the captions too.
- **Find the post families.** Most brands have 2–5 recurring templates (e.g., product card, use-case scene, offer, tips, testimonial, event photo, occasion greeting). Describe each family separately.
- **Weight by performance:** note which posts got the most reactions, comments and shares. Those patterns matter most.
- **Sample exact colors with Python** from the screenshots (the screenshot file path is in the tool result). Never guess HEX values by eye.
- **Can't see the page?** If it needs a login, is private, or blocks the browser, say so in one line and ask the user for 5–10 screenshots or exported images of recent posts. Then analyze those the same way.
- **Several sources** (e.g., the Facebook page plus the website): merge them, and note where they disagree.

### 1b. Write the card (per post family)
| Element | Capture |
|---|---|
| Layout grammar | Logo position and container (corner badge, hanging tab, circle, bar, none), partner logos, headline position/alignment, text blocks, feature-list style, CTA/contact zone, QR, website/handle placement, margins and grid |
| Color system | Background, primary, accent, text colors as HEX, and roughly how much of each is used; light vs dark; gradients |
| Typography | Font feel per language (geometric, humanist, serif, script, kufi, naskh), weights, size hierarchy, case, which words get highlighted and how |
| Imagery | Photo vs 3D vs illustration vs flat; people or not; settings; lighting mood; cutouts; mockups (phone/app/packaging); filters/grade |
| Graphic devices | Recurring shapes, frames, pills, badges, icons, patterns, textures, stickers, dividers |
| Signature elements | The 3–5 things that make a post instantly recognizable as this brand in a feed |
| Copy voice | Language and dialect, formality, hook style, length, emoji, lists, hashtags, CTA wording, bilingual habits |
| Formats | Aspect ratios and post types they actually use (single, carousel, reels covers, stories) |
| Strengths / gaps | What works, and what is inconsistent or weak (useful to say honestly and to fix subtly) |

Show the card to the user in a compact form (a short table or bullets) before or alongside the first design.

### 1c. Apply it: Keep / Flex / Fresh
- **Keep (don't break):** signature elements, logo system, core colors, type feel, copy voice.
- **Flex (change every time):** the scene, concept, composition, featured benefits.
- **Fresh (exactly one per design):** one new touch that evolves the page without breaking it (a detail callout, a new angle, seasonal light, a new chip or badge style, a new typographic treatment).
- **Weak or inconsistent page:** keep what is recognizable, quietly fix the rest (contrast, alignment, clutter), and tell the user what you improved in one line.
- **No page at all:** derive identity from the logo (Section 2) and propose a light, repeatable system the brand can keep using.
- **Competitor or inspiration pages** (if the user sends them): learn what to *avoid copying* and how to stand apart; never imitate another brand's signature elements.

---

## 2. Brand assets

- **Get files.** Attached in chat → read them from uploads. On the user's computer → stage them via the device tools, and look for better versions they already have (e.g., `*logo*` files in Downloads or connected folders) before using a low-res crop from a screenshot. No logo → ask once; if they say proceed, design without one.
- **Read identity:** name, industry, audience, market, personality. Market and language come from the page/user, never assumed.
- **Logo colors are information,** not a rule. The palette comes from the Style DNA when it exists; otherwise art-direct per concept and use brand colors as accents.
- **Prepare logo versions:** trim, remove the background, and make full-color, all-white and all-black versions. Partner/vendor logos: keep their official colors; use a white version only where their guidelines allow it, otherwise give them a light container.
- **Product assets:** clean cutouts from the user's photos; keep the real product unchanged.
- Only use logos and product images the user owns or is authorized to use (e.g., an authorized reseller using the vendor's logo). Never recreate a third party's logo, a public figure's likeness, or a copyrighted character.

---

## 3. The Glance Test and realism (non-negotiable)

- **Show the offer doing its real job,** in its real context, with the people it is for, at the moment it delivers value. Adapt with the industry guide:

| Industry | Real-use scene (examples) | Proof of value to make visible | Stock clichés to avoid |
|---|---|---|---|
| Security / access / smart home | A person passing a gate, arriving home at the real door, a camera covering a real entrance | Verification on screen, door unlocking, live view on a phone | Hooded thieves, laser lines, holographic grids, giant padlocks |
| Restaurant / food / beverage | The dish on a real table mid-meal, steam, hands reaching, the real venue | Texture, freshness, portion, the moment of the first bite | Floating ingredients on white, fake-perfect plastic food |
| Fashion / beauty | The product worn in a real street or room, natural movement | Fit, fabric, finish, before/after for beauty (only real results) | Stiff mannequin poses, over-smoothed skin |
| Real estate / interiors | Lived-in rooms at the right time of day, the view from the balcony | Space, light, amenities, location cues | Empty sterile renders, impossible wide-angle distortion |
| Health / clinics | Calm, respectful care moments, a real clinic | Comfort, expertise, the result (no exaggerated claims) | Glowing pills, fake doctors pointing at charts |
| Education / training | Learners engaged in a real class or lab | The skill being used, the outcome | People pointing at whiteboards, graduation-cap clip art |
| Software / apps / SaaS | A real person at their real work, with the app solving the task | The key screen with meaningful UI, before/after time saved | Floating holograms, glowing globes, handshakes |
| Automotive / industrial / B2B | The machine or service working on a real site | Output, safety, uptime, a detail close-up | Generic factories with nothing happening, handshakes |
| Retail / FMCG | The product in a real hand, home, shelf or basket | Use moment, size, variety | Product floating in space with splashes |
| Events / services | Real attendees and venue, the service being delivered | Atmosphere, scale, the experience | Confetti, stock crowds |
| Any offer / sale | The product in real use, with the offer as the headline | The concrete benefit of the offer | Red SALE bursts, confetti, a percentage in a circle |

- **Realism over fantasy:** correct installation or usage, scale relative to people, believable materials and light, locally authentic settings and wardrobe for the brand's market. It should look like a high-end photo shoot at a real site, not a concept render.
- **Creativity lives in the execution:** the moment, the angle, the light, the human detail, and the finishing. A real scene shot brilliantly beats a surreal scene that needs explaining.
- Surreal or metaphorical concepts only for explicit brand/awareness pieces, and even then the offer must stay obvious.

### Screens and UIs must say something
Any device or app screen in the shot (phone, terminal, monitor, kiosk, dashboard, car display, keypad) must show a **meaningful UI that proves the function**: a verified face with a check, a live view, an order placed, a booking confirmed, a result.
- Gemini garbles small UI text, so **build the UI in Python** (reuse crops from the generated image, add frames, icons, status, short text in the page's language), then place it on the screen with a perspective transform and a subtle glow.
- When the screen is small in the shot, add a **magnified callout** (a circle or rounded card with a brand-color ring, linked to the device by a thin line and dot). This is often the single strongest Glance-Test booster.

---

## 4. Concepts

1. **Define the real scene:** *who* (role, age range, local look), *where* (exact place type in the brand's market), *the moment* (the instant of value), *proof* (what must be visible).
2. **Write 3 concepts,** each with a different lever:
   - **Decisive moment:** the instant it works, with natural motion in the background.
   - **Cinematic angle:** low hero, over-the-shoulder POV, top-down, wide establishing, or a tight macro detail.
   - **Light as story:** morning rush, golden hour, night with warm practicals, rainy window, festive light.
   - **Local authenticity:** a credible place in the brand's own city or region, with locally believable people.
   - **Scale and flow:** many users, many units, a busy real operation.
   - **Contrast:** the old painful way versus the new easy way, both real.
   - **Human detail:** a small true-to-life gesture that makes it lived-in.
   - **Type-led:** the headline is the hero, with the real scene supporting it.
   - Conceptual levers (visual metaphor, scale play, surreal-but-believable, material swap) only for brand pieces.
3. **Score each 1–5** on Glance Test, Realism, Style-DNA fit, Freshness and Feasibility. Drop anything below 5 on the Glance Test or below 4 on realism or DNA fit. Lead with the freshest one that passes.
4. **Present or proceed:** high-stakes work with the user present → show the 3 one-liners and let them pick. Otherwise produce the lead and keep an alternate.

---

## 5. Playbooks by content type

| Type | Must contain | Imagery source |
|---|---|---|
| **Product spotlight / catalog card** | The product large and accurate, name/model, a one-line benefit, 3–6 specs *only from the user/datasheet*, availability or price only if given, contact strip | The user's product photo as a clean cutout on the DNA layout; Gemini only if a scene is wanted |
| **Use-case / solution scene** | The real scene in use, a headline with a highlighted keyword, 3 benefit chips with icons, a UI callout or mockup if relevant, logos, CTA/contact | Gemini scene with product reference, plus built UI |
| **Offer / promo** | The offer as hero, the conditions and validity *as given*, the product in context, a strong CTA | Gemini scene or cutout. Never invent prices or discounts |
| **Launch / new arrival** | "New" framing, a hero shot, 3 key benefits, a date if given | Gemini hero scene with reference |
| **Educational / tips / infographic** | A question or myth hook, 3–5 points, simple icons, one real photo anchor | Built layout plus an optional Gemini photo |
| **Carousel** | Slide 1 hook, one idea per slide, last slide CTA, a consistent frame | Same scene family across slides |
| **Comparison / before–after** | Two real states side by side, clear labels, the winner obvious | Two Gemini scenes from the same setup (real results only for health/beauty) |
| **Event / team / training / exhibition** | The user's **real photos** enhanced and framed, title, date, place | Never fake event photos or fake attendees |
| **Project / case study / portfolio** | **Real project photos**, scope, result as stated by the user | Real photos only; Gemini only for a generic background, if any |
| **Testimonial / review** | **Only real quotes**, with permission and attribution | Never invent quotes, names or ratings |
| **Occasion / season** | A respectful, culturally correct greeting for the brand's market, a subtle brand tie, minimal selling | Gemini scene with correct local details |
| **Hiring** | Role, location, requirements as given, how to apply | Real workplace photo or a neutral Gemini scene |
| **Cover / banner** | One message, logos, platform-safe zones | Wide Gemini scene, built layout |
| **Video cover / thumbnail** | Big subject, 3–5 word title, high contrast | Gemini or a frame from the video |
| **Ad set** | 2–3 variants that differ in one variable (hook, visual or CTA) for A/B testing | Same scene, different crops or headlines |

---

## 6. Platform sizes and safe zones

| Use | Size | Safe zone |
|---|---|---|
| Feed / ads (FB, IG, LinkedIn) | 4:5 → 1080×1350, or 1:1 → 1080×1080 | Key text inside the center square for grid thumbnails |
| Story / Reels / TikTok | 9:16 → 1080×1920 | Avoid the top 14% and bottom 20% |
| Facebook cover | 1640×624 (shown ≈ 820×312 on desktop, cropped on mobile) | Text centered; avoid the bottom-left profile picture |
| LinkedIn banner | 1584×396 | Avoid the bottom-left profile picture |
| X header | 1500×500 | Avoid the bottom-left avatar |
| YouTube thumbnail | 1280×720 | Large subject, 3–5 words |
| Pinterest | 1000×1500 | Title in the top third |
| Flyer / A4 / print | A4 at 300 dpi | 3–5 mm bleed, CMYK-safe colors |
| Website hero | 21:9 or 16:9 | One clean side for text |

Gemini offers 1:1, 9:16, 3:4, 4:3 and 16:9. Generate at the nearest ratio and crop or recompose. **Recompose, never stretch.** Always tell Gemini where the clean zones must be.

---

## 7. The Gemini prompt

```
[CONCEPT]     one sentence: the scene and the feeling
[SUBJECT]     the product exactly as in the reference: shape, finish, parts, proportions
[ACTION]      who uses it, what they do at this exact moment, the visible proof of value
[SITE]        the real context in the brand's market: place type, architecture, props, scale vs people
[LIGHTING]    key light, direction, time of day, mood
[CAMERA]      lens, aperture, height, angle, what's sharp and what's soft
[COMPOSITION] subject placement; exact clean zones for headline, logos, chips, CTA
[PALETTE]     from the Style DNA (or art-directed), as accents in the scene
[STYLE]       the DNA's imagery style (e.g., photoreal commercial, editorial, flat illustration)
[TEXT]        "no text, no letters, no logos, no signs, no watermarks"
```
Rules:
- **Send Gemini a natural-language paragraph, not the bracketed template.** The template above is for your own planning. Gemini often refuses prompts written as `[CONCEPT] … [ACTION] …` blocks. Fold the same content into 4–7 plain sentences.
- **Avoid refusal triggers:** words like security, surveillance, monitoring people, real city or landmark names, police, military, and real brand names. Describe the scene instead ("a network rack in an office telecom room", "a building operations room"). On a refusal, simplify and retry once in the same chat; then report it.
- **No text in non-Latin scripts from Gemini** (Arabic and others; it garbles them) and **no logos from Gemini** (it invents fake ones). Both are added in finishing. A short Latin headline (≤ 5 words) only if the user wants it in-image.
- Upload the product reference every time: "keep the product exactly as in the reference image: shape, buttons, colors, proportions." Creativity goes into the world around the product, never into distorting it.
- Be specific: describe the person, place, moment and light concretely ("a nurse in teal scrubs checking a patient's chart at a sunlit clinic reception at 9 am" beats "a person in a clinic").
- Keep follow-up edits in the same Gemini chat ("keep everything the same, only change …").

---

## 8. Running Gemini (built-in browser)

1. Open `https://gemini.google.com/app`. The user is signed in; never sign in, out, or change settings.
2. Tools menu (`+`) → **Create image**. Set the format to **Image** and the aspect ratio in the dropdowns under the prompt box. Use the best image mode the plan offers.
3. **Reference upload (hands-free):** never ask the user to drag or pick a file. Inject it from JavaScript instead:
   - Get the bytes into the Gemini page: shrink the reference in Python first (PNG with a small palette or JPEG, ideally under 10 KB), base64 it, and send it in 1,200-character chunks via `javascript_tool`. Print a checksum per chunk in Python (sum of char codes mod 65536), compare it in the page, and resend only the chunk that differs. Long repeated runs (e.g. `gAVYgAVY…`) are where copy errors happen; rebuild those with `.repeat()`.
   - Build `new File([bytes], 'ref.png', {type:'image/png'})`, put it in a `DataTransfer`, and dispatch a `paste` ClipboardEvent (or `dragenter`/`dragover`/`drop`) on the prompt box. If Gemini opens a file input instead, override `HTMLInputElement.prototype.click` to assign `dt.files` and fire `change`, then restore the original `click` afterwards.
   - Confirm it attached (a `blob:` thumbnail in the input area) before sending. If every automated path fails, generate without the reference and say so; ask the user only for a product that must be exact.
4. Type the prompt and **click the send button** (Enter may only add a new line). Wait about 20–60 s; poll with short waits.
   - **Capture each result in the page right away:** the generated image is a same-origin `blob:` `<img>`, so draw it to a canvas and keep it in `window.__gimg[n]`. Track seen `src`s so the next generation in the same chat isn't confused with an earlier one. Show a full-screen preview overlay (append elements, never `innerHTML`: Gemini enforces TrustedHTML) and screenshot it for QA.
   - Several designs in one run: keep them in one Gemini chat ("New image, same style and colors: …") and capture each one before sending the next prompt.
   - Feed posts (4:5): generate at **3:4**, then crop the bottom to 1080×1350, keeping the clean zone at the top.
5. Ask for one alternate in the same chat when useful.
6. Quota or refusal → say so plainly, offer a reworded prompt, don't loop.

---

## 9. Download, review, fix

1. **Get the image without asking.** Preferred path: "download full size" lands in Downloads, then stage it with the device tools when Downloads is already a connected folder. Request Downloads access at most once. If it is refused or unavailable, don't ask again: use the canvas you captured in step 8.4 and finish in the browser (Section 10, *In-browser finishing*).
2. Files arrive as `Gemini_Generated_Image_*.jfif`; a `.tmp` means it's still downloading. Stage the newest file by name and modification time; never re-stage an older one by mistake.
3. The in-chat preview is about 896×1200. Upscaling it to 1080 wide is acceptable for feed posts; prefer the full-size file whenever it can be staged.
3. **QA checklist:**
   - [ ] Glance Test passes in 2 seconds
   - [ ] Product or offer matches reality (shape, parts, proportions)
   - [ ] Real use, credible place in the right market, correct scale
   - [ ] Screens show (or will show) a meaningful UI
   - [ ] Looks like a real shoot; hands, faces, perspective and reflections are natural
   - [ ] Not a generic stock/AI look; no garbled text, fake logos or signs
   - [ ] Resolution ≥ 1080 px on the short side; clean zones where the layout needs them
   - [ ] Fits the Style DNA (would it sit naturally in their feed?)
4. Any fail → a targeted fix in the same chat. Max 3 rounds, then deliver the best with an honest note. Re-check before regenerating: sometimes the result already matches and a "fix" only adds risk.

---

## 10. Finishing (Python)

Tools: Pillow with raqm (`features.check('raqm')`; otherwise `arabic-reshaper` + `python-bidi` for RTL scripts), numpy, `qrcode`. Choose fonts that match the DNA's type feel and support the language (e.g., Cairo, Tajawal, IBM Plex Sans Arabic or Noto Kufi Arabic for Arabic; Inter, Montserrat, Poppins or a serif for Latin). Variable fonts: set the weight through the font axes. Get fonts from GitHub or a package registry and check each font's license.

Build the layout from the DNA's grammar:
- **Logos** in the brand's signature container and position, 8–15% of width, with padding.
- **Headline** in the page's language and alignment (RTL right-aligned), with the brand's highlight style; a sub-line, plus a second language if the page is bilingual.
- **Benefit chips or bullets:** 3–4 max, simple drawn icons, short phrases, no invented numbers.
- **UI and callouts** (Section 3).
- **CTA zone:** CTA in the page's wording, phone/WhatsApp/handle, website, and a QR only to a real URL the user owns. Verify the QR decodes.
- **Contrast:** soft gradients or scrims rather than heavy boxes, unless boxes are the brand's style.
- **Hygiene:** consistent margins (≈ 5–6% of width), one alignment axis, ≤ 2 weights per language, nothing in platform UI zones.
- Export PNG (and JPG ≤ 1 MB for ads). Work in the working directory and keep the user's originals untouched.

If the user prefers editing in Canva, send the clean image and elements there instead.

**In-browser finishing (when files can't reach the workspace):** draw the whole layout on a 1080×1350 canvas inside the Gemini tab:
- Draw the image first, then top and bottom scrims as linear gradients.
- For RTL text, use `ctx.direction='rtl'` and `textAlign='right'`. Draw multi-color headlines segment by segment from the right edge, subtracting `measureText` widths. Wrap sub-lines by measuring words.
- **Fonts:** Gemini's CSP blocks web fonts (FontFace from a CDN fails with NetworkError). Use a system font that has the script: check with `document.fonts.check('700 30px "Segoe UI"','عربي')`. Segoe UI Bold is a clean Arabic fallback on Windows, Tahoma the next. Render a short test strip, and screenshot it before committing.
- Opening a new tab with `window.open` is popup-blocked, so stay in the Gemini tab.
- Save the files with `canvas.toBlob` plus a programmatic `<a download>` click; no user action is needed. Name them meaningfully (e.g. `brand-post-3.png`).

---

## 11. Feed-fit check and delivery

- **Feed-fit preview:** when a page was analyzed, drop a thumbnail of the new post into a screenshot of their real grid (outlined in a brand color). If it looks foreign, fix it before delivery.
- **Delivery:** when the finished files are in the workspace, send them with SendUserFile. When they were finished in the browser, they are already in the user's Downloads: say so in one line, with the file names, and keep the canvases alive in the tab until the user confirms. Deliverables: the final design; a clean version without text; the feed-fit preview (if a page was analyzed); and one bonus that adds value (a recomposed story, an alternate concept, an A/B headline, or a carousel cover).
- **Reply, short:**
  - The Style DNA card, if new.
  - The concept and why it passes the Glance Test.
  - What was kept from the brand's style, and the one fresh touch.
  - A ready caption in the page's voice (hook, value lines, list style if that's their habit, CTA, contact, 3–5 hashtags).
  - Where the Gemini prompt lives (chat name), or the prompt itself.
  - One next step (series, carousel, ad variants).

---

## 12. Revisions

- Image changes → same Gemini chat, targeted edit, then QA and finishing.
- Text, logo, chip or CTA changes → redo finishing only; don't regenerate the image.
- "Doesn't look like our page" → re-read the DNA, tighten the Keep items, drop the Fresh touch if needed.
- "More creative" → change the lever (moment, angle, light), not the realism.
- New brand or page link → build a new Style DNA.

## Guardrails

- Never invent specs, prices, stock status, certifications, offers, clients, results, quotes or reviews. Use only what the user gave or their materials state.
- Never put real identifiable people, unauthorized third-party logos, or copyrighted characters in designs; don't imitate another brand's signature elements or a living artist's signature style. Real event, team and project photos come from the user.
- Health, beauty, finance and similar claims: no exaggerated or guaranteed results.
- Respect Gemini's limits, and mention when one is hit. Gemini images carry SynthID; mention it once for client work.
- Saving finished designs to the user's Downloads is part of the design request; no extra go-ahead is needed. Never publish or post; delivery is to the chat or Downloads.
