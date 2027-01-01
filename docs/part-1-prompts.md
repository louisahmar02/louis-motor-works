# Part 1 Prompts — Car Motor Workshop Website

Use these prompts in order, as in The AI Dojo website series Part 1:
page brief → colour palette → build `index.html` → check → fix one thing → go live.

**Important:** replace every `[bracket]` with your real details before sending a prompt.
Do not leave brackets in, and do not let the AI invent clients, numbers, reviews or results.
If it is a demo/concept workshop, write that clearly in Prompt 1.

---

## Prompt 1 — Page brief

```text
Help me plan a one-page website for a car motor workshop.

Workshop name: [workshop name]
City and area: [city, area]
Real workshop or demo concept: [real / demo concept]
Cars we serve: [BMW only / German cars / all cars]
Three main services: [service 1], [service 2], [service 3]
Contact to show: [WhatsApp/phone number, opening hours — only if real]
Audience: car owners in [city] who will open this page on a phone and decide whether to contact the workshop.

Give me a simple page brief only, no code yet:
1. One-line headline idea
2. One-line intro: who we help and how
3. Page sections in order
4. What each section should say, in short bullet points
5. Call to action

Use only the facts I gave you. Do not invent clients, numbers, reviews, results, prices or years of experience. If something important is missing, ask me instead of inventing it.
```

## Prompt 2 — Colour palette (BMW-style look)

```text
Give me a hex colour palette for this car motor workshop website.

Style I want: premium and clean, inspired by BMW's website look — dark hero section, black and white, one strong blue accent, bold typography, lots of space. Style inspiration only: no BMW logo and no claim that we are BMW or affiliated with BMW.

Give me exactly 4 colours with hex codes:
1. Dark background colour
2. Light background colour
3. Accent colour for buttons only
4. Text colour

For each colour, tell me in one short line where to use it. Keep it simple and readable on a phone.
```

## Prompt 3 — Build the page (index.html)

Before sending, paste in the brief from Prompt 1 and the hex codes from Prompt 2.

```text
Build my one-page car motor workshop website as one complete HTML file.

Use this page brief:
[paste the brief from Prompt 1 here]

Workshop facts — use only these, invent nothing:
- Name: [workshop name]
- City and area: [city, area]
- Cars we serve: [BMW only / German cars / all cars]
- Three services: [service 1], [service 2], [service 3]
- Contact: [WhatsApp/phone, opening hours — only if real]

Colours — use exactly these hex codes:
- Dark background: [hex 1]
- Light background: [hex 2]
- Accent for buttons only: [hex 3]
- Text: [hex 4]

Design: premium, clean, BMW-website-inspired look — dark hero, bold headline, lots of space, service cards. No BMW logo, no BMW affiliation claim, no outside libraries, no external images yet.

Structure:
- Header with workshop name and links to Services, About, Contact
- Hero with one main headline (only one H1), one-line intro, and a call-to-action button
- Three services, each with a heading and two sentences
- About section: two short paragraphs using only my facts
- Contact section with the contact details above
- Footer

Rules:
- One single HTML file, CSS inside a style tag, phone-friendly and responsive
- No placeholder text like [your name] or Service One — if a fact is missing, ask me first
- No invented clients, numbers, reviews, results or prices
- Give me only the complete code, from <!DOCTYPE html> to </html>, in one code block
```

**Then, by yourself:**
1. Create a folder on your Desktop named `my-site`.
2. Save the code inside it as `index.html`.
3. Open `index.html` in your browser and check it on desktop and phone size.
4. Write down one thing to fix.

## Prompt 4 — Fix one thing

```text
Here is my current index.html code:

[paste your full index.html code here]

Fix only this one thing: [the one problem you noticed, for example "the hero headline is too big on phone" or "the services cards are too close together"].

Rules:
- Change nothing else — keep my text, colours and structure the same
- Keep it one single HTML file with no outside libraries
- Give me the complete updated code in one code block
- After the code, tell me in two short lines what you changed
```

**Then, by yourself:**
1. Replace `index.html` in your `my-site` folder with the updated code.
2. Open it again and confirm the fix.
3. Go live: drag the `my-site` folder to app.netlify.com/drop, claim the site, and open the live link on your phone.

Part 1 is complete when the page is live, checked on your phone, and you have the live link.
Part 2 (images, SEO, competitor-gap headline) comes next.
