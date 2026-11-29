# 🏠 حوّل رسمة شقة لجولة 3D تتمشى فيها من الموبايل — بـ Claude Code

<p align="center">
  <a href="#prompt"><img src="https://img.shields.io/badge/%E2%9A%A1%20GET%20THE%20PROMPT-COPY%20%26%20PASTE-F97316?style=for-the-badge" alt="خد الـ Prompt على طول" height="44"></a>
  <a href="#fill"><img src="https://img.shields.io/badge/%F0%9F%93%9D%20FILL%20YOUR%20DETAILS-NAME%20%C2%B7%20PLAN%20%C2%B7%20STYLE-2563EB?style=for-the-badge" alt="املا بياناتك" height="44"></a>
</p>

<p align="center"><b>👆 دوس على الزرار البرتقاني وهتروح للـ Prompt على طول — املا الخانات والصقه في Claude Code.</b></p>

العميل اللي بيشتري شقة على الماكيت مش بيشوف غير خطوط على ورقة بيضا، ومش قادر يتخيل نفسه عايش جواها.
الـ Prompts دي بتخلّي **Claude Code** ياخد صورة الرسمة، يرسم كل حيطة بالمقاس، يبني البيت 3D بشمس حقيقية، ويطلعلك **لينك واحد** العميل يفتحه على الموبايل ويتمشى جوه البيت كأنه في لعبة.

هنا هتلاقي **الـ Prompts اللي استخدمتها بالظبط** في الريل، وكل واحد معاه شرح بيعمل إيه وامتى تستخدمه.

> 💡 انسخ الـ Prompt زي ما هو، وغيّر بس الحاجات اللي بين `[ ]`.
> مش محتاج تفهم في الـ 3D خالص: Claude Code بيكتب الكود كله — الموديل، والإضاءة، والـ viewer.

---

## 🔌 الأول: جهّز الأدوات (كلها مجانية ما عدا اشتراك Claude)

1. سطّب **Claude Code** على جهازك (Mac أو Windows): الشرح الرسمي هنا 👉 https://docs.claude.com/en/docs/claude-code/overview
2. نزّل **Blender** (مجاني ومفتوح المصدر، من غير اشتراك): https://www.blender.org/download/ — ده اللي بيعمل الشمس والإضاءة الحقيقية.
3. اعمل فولدر جديد للمشروع، وحط فيه **صورة الرسمة** (صورة بالموبايل أو PDF)، وافتح Claude Code جوه الفولدر ده.
4. (اختياري للّينك) اعمل حساب مجاني على **Netlify**: https://www.netlify.com — عشان ترفع الجولة وتاخد لينك تبعته.

---

<a id="fill"></a>

## 📝 املا بياناتك الأول (مرة واحدة بس)

كل الـ Prompts اللي تحت بتستخدم نفس الخانات دي — املاها مرة واحدة وانسخها في أي Prompt.

| الخانة | تكتب فيها إيه | مثال |
|---|---|---|
| `[YOUR NAME]` | اسمك أو اسم شركتك | Steven — Vida AI |
| `[PROJECT NAME]` | اسم المشروع / الوحدة | Palm Grove — Villa L |
| `[PLAN FILE]` | اسم ملف الرسمة اللي في الفولدر | plan.jpg |
| `[TOTAL SIZE]` | المقاس الكلي لو مكتوب على الرسمة (أو اكتب unknown) | 16.40 m × 15.00 m |
| `[STYLE]` | ستايل التشطيب والعفش | modern, warm oak floors, white walls |
| `[EXTRAS]` | اللي برا البيت | covered patio, pool, garden |
| `[LANGUAGE]` | لغة أسماء الأوض في الجولة | English + Arabic |
| `[CLIENT NAME]` | اسم الشركة أو العميل اللي هتبعتله | Palm Grove Developments |

<a id="prompt"></a>

### ⚡ Prompt واحد شامل — املا والصق

املا الخانات والصق ده في Claude Code جوه فولدر المشروع. هيعمل الخطوات كلها بالترتيب، ويقف يسألك قبل أي حاجة تتنشر.

```
Here are my details:
- Name: [YOUR NAME]
- Project: [PROJECT NAME]
- Floor plan file in this folder: [PLAN FILE]
- Overall size: [TOTAL SIZE]
- Interior style: [STYLE]
- Outdoor: [EXTRAS]
- Room labels language: [LANGUAGE]

Build a walkable 3D tour of this floor plan that opens on a phone from one link. Work step by step and show me the result of each step before moving on:

1. TRACE: Read [PLAN FILE]. Trace every wall to scale into plan/plan.json: walls as centre lines with thickness (exterior ~0.25 m, interior ~0.12 m), every door, window and sliding door (position along the wall, width, sill and head height), every room (name, rectangle, floor type), and the outdoor areas. Use the written dimensions; if [TOTAL SIZE] is unknown, estimate from door widths (~0.9 m). List anything you are unsure about.
2. CHECK: Generate a clean 2D plan (plan/plan.svg) from plan.json with room names, areas and overall dimensions, so I can compare it with the original. Wait for my OK.
3. BUILD: Create a static web viewer (viewer/index.html + app.js, three.js, no build step) that builds the whole house from plan.json: walls with real openings, floors per room, ceilings, windows with glass, open doors, [EXTRAS], and furniture that fits each room in a [STYLE] style.
4. FURNITURE: Use free CC0 models from Poly Haven (polyhaven.com, glTF 1k) for the main pieces, with simple stand-ins that get replaced when the models load. Keep a CREDITS.md.
5. PHONE: Walk mode for mobile (joystick + drag to look + tap the floor to walk there) and desktop (WASD + drag), wall/furniture collision, room buttons with a check mark when visited, a minimap, a Share button, and a dollhouse view.
6. INTRO: On load, show the flat plan on the ground, raise the walls out of it, grow the furniture in, then tilt the camera into the dollhouse view.
7. LIGHT: Add real sunlight: a Blender script that imports the house, sets a golden-hour sun + sky, bakes the light of the walls/floors/ceilings into a lightmap with Cycles, denoises it, and the viewer loads it. Blender is installed at the default path.
8. QA: Take phone-size screenshots of every room and test walking through every door before telling me it's done.
9. LINK: Prepare the viewer folder for Netlify, but do NOT deploy or publish anything until I say so.
```

**بيعمل إيه؟** بيمشي معاك من صورة الرسمة لحد جولة 3D شغالة على الموبايل بالإضاءة والعفش، خطوة خطوة، ويوريك كل خطوة قبل اللي بعدها. ولو عايز تشتغل خطوة بخطوة بنفسك، استخدم الـ Prompts اللي تحت.

---

## 💬 الـ Prompts خطوة بخطوة

## 📐 1. ارسم كل حيطة بالمقاس (اللي في الريل)

ابدأ بيه دايماً: دي أهم خطوة، لأن كل حاجة بعد كده مبنية على المقاسات دي.

```
Read the floor plan image [PLAN FILE] (project: [PROJECT NAME]).
Trace it to scale into plan/plan.json:
- walls: centre lines in metres (x to the right, y down the page), thickness (exterior ~0.25, interior ~0.12), written from the lower coordinate to the higher one
- openings on each wall: type (door / window / sliding door / arch), distance from the wall start, width, sill height, head height
- rooms: name in [LANGUAGE], rectangle [x1, y1, x2, y2], floor type (wood / tile / marble / stone)
- outdoor: [EXTRAS] with their rectangles
Overall size: [TOTAL SIZE]. Use every dimension written on the plan. If something is unreadable, estimate it, mark it as "estimated" and list it at the end.
```

**بيعمل إيه؟** بيحوّل الصورة لملف مقاسات واحد (plan.json)، وده "مصدر الحقيقة" اللي البيت الـ 3D والرسمة والخريطة بيطلعوا منه كلهم.
**نصيحة:** لو الرسمة مفيهاش مقاسات، اكتب مقاس أوضة واحدة بس تعرفه، وClaude هيقيس الباقي على أساسه.

---

## 🗺️ 2. اعمل رسمة نضيفة عشان تراجع المقاسات

```
From plan/plan.json, generate a clean architectural 2D plan as plan/plan.svg (white background, black walls with gaps for openings, door swings, thin double lines for windows), with each room's name, size and area in m², overall dimensions on two sides, and a title "[PROJECT NAME] — Ground floor". Then put it side by side with [PLAN FILE] and list every difference you see.
```

**بيعمل إيه؟** بيطلعلك رسمة بنفس شكل الرسومات المعمارية، وتقارنها بالأصل. ولو فيه حيطة غلط، صلّحها في plan.json قبل ما تكمّل.

---

## 🧱 3. ابني البيت 3D في البراوزر

```
Create a static web viewer in viewer/ (index.html, style.css, app.js) using three.js with an import map (no build step, works offline). Build the house entirely from plan.json:
- walls as boxes split around each opening (sill and head pieces), window frames + glass, open door leaves
- floors per room with procedural textures (wood planks, tiles, marble), ceilings, a roof slab
- [EXTRAS] outside, a lawn, hedges and a few trees
- golden-hour sun with soft shadows, a sky gradient, ACES tone mapping
- furniture made from rounded boxes that fits each room ([STYLE])
Avoid coplanar faces (they flicker): offset overlapping surfaces by a few millimetres and use a logarithmic depth buffer.
```

**بيعمل إيه؟** بيبني البيت كله بالكود من ملف المقاسات. يعني لو غيّرت حيطة في plan.json، البيت بيتغيّر لوحده.
**نصيحة:** لو شفت "رعشة" على الأرض أو الحيطان وإنت بتتحرك، دي اسمها z-fighting، والسطر الأخير في الـ Prompt بيمنعها.

---

## 🛋️ 4. حط عفش حقيقي مجاني

```
Replace the main furniture with free CC0 models from Poly Haven (https://polyhaven.com, use the API https://api.polyhaven.com, glTF 1k versions): TV console, coffee table, armchairs, dining chairs, a lounge chair, nightstands and potted plants in a [STYLE] style. Show me thumbnails of the candidates first and skip anything classic or rustic. Load each model once and clone it, sit it on the floor, keep the simple stand-in until the model loads, and add viewer/models/CREDITS.md.
```

**بيعمل إيه؟** بيجيب عفش حقيقي بخامات (جلد، خشب، قماش) بدل الأشكال البسيطة. موديلات Poly Haven مجانية حتى للشغل التجاري.

---

## 📱 5. خلّي العميل يتمشى من الموبايل

```
Add walk mode to the viewer:
- phone: a virtual joystick (bottom left) to walk, drag anywhere to look, tap the floor to walk to that spot
- desktop: WASD / arrow keys + mouse drag
- collision with walls, windows and big furniture (people can walk through doors, the open sliding door and the front door)
- eye height 1.6 m, smooth camera transitions
- room buttons at the bottom (tap = fly to that room), with a check mark on rooms already visited
- a minimap with my position and heading, a "Dollhouse" view, and a Share button that copies a link to the current room (?room=kitchen)
Then test walking through every door automatically and report which ones pass.
```

**بيعمل إيه؟** ده الجزء اللي العميل بيحس فيه إنه "في لعبة": يمشي، يلف، يدوس على "المطبخ" يروحله على طول.

---

## ✨ 6. المقدمة: الرسمة تتحوّل لبيت

```
Add an intro to the viewer: start top-down on the flat plan (plan.svg as a texture lying on the ground), then raise the walls out of the plan, grow the furniture in, fade the plan out, and tilt the camera into the 3D dollhouse view — about 5–6 seconds. Skip it with ?nointro, replay it with ?intro=6.
```

**بيعمل إيه؟** أول ما العميل يفتح اللينك، يشوف رسمته هي اللي بتتحوّل لبيت قدامه. دي اللقطة اللي بتبيع.

---

## ☀️ 7. شمس حقيقية بـ Blender

```
Add real light with Blender (free, installed at the default path):
1. Add tour.exportGLB() to the viewer to export the built house as a .glb (no lights, no sky).
2. Write tools/blender_house.py (run with blender -b -P): import the .glb, set Cycles on the GPU (OptiX on NVIDIA, Metal on Mac), a golden-hour sun + sky, dim warm room lights; bake ONLY the walls, floors and ceilings (furniture stays in the scene for shadows) into a 4096 lightmap with a second UV map; export house_baked.glb.
3. Write tools/blender_denoise.py that denoises the lightmap with OpenImageDenoise (Cycles bakes are not denoised).
4. Make the viewer load the baked house + lightmap automatically (?live = old look), and compare screenshots before/after.
```

**بيعمل إيه؟** Blender بيحسب الشمس الحقيقية والضوء اللي بيرتد من الأرض والحيطان مرة واحدة، ويحفظه في صورة. الموبايل بيعرض النتيجة من غير ما يتقل.
**نصيحة:** لو عندك لابتوب بكارت NVIDIA، اعمل الـ bake عليه، هيبقى أسرع بكتير.

---

## 🔗 8. لينك واحد تبعته

```
Prepare viewer/ for Netlify: make every path relative, compress the lightmap to JPEG, check the total size, and write a short deploy checklist. Do NOT deploy until I confirm. When I confirm, deploy with the Netlify CLI and give me the public link and a link that opens straight in the great room (?room=great).
```

**بيعمل إيه؟** بيجهّز الجولة عشان تترفع وتاخد لينك عام تبعته لأي حد. ومش بيرفع حاجة غير لما تقوله.

---

## 🎬 9. لقطات فيديو واقعية للتسويق

```
Add an "anim" mode to tools/blender_house.py: read blender/shots.json (camera keyframes per shot in plan coordinates, lens, optional orbit and optional sun movement) and render vertical 1080×1920, 30 fps PNG sequences with Cycles: a dollhouse orbit, a walk into the living room, sunlight sweeping across the floor, a kitchen dolly, the patio and the pool. Then encode each shot to MP4.
```

**بيعمل إيه؟** بيطلعلك لقطات فيديو شكلها واقعي للبيت، تنفع لريل أو إعلان أو تبعتها للعميل.

---

## 💬 10. رسالة البيع للشركة (Draft بس)

```
Write a short WhatsApp message (draft only, do NOT send) from [YOUR NAME] to the sales manager of [CLIENT NAME]: one line on the problem (buyers can't picture a flat drawing), the walkable 3D tour link of their own plan [PROJECT NAME], one line on what it does for their sales, and a soft ask for a 10-minute call. Write it in Egyptian Arabic, friendly and short, no hard selling.
```

**بيعمل إيه؟** ده الـ trick اللي في الريل: قبل ما تعرض أي حاجة، ابعتلهم بيتهم هم يتمشوا فيه. مش presentation.

---

## 🇪🇬 تقدر تكتبله بالمصري كمان

```
اقرا صورة الرسمة [اسم ملف الرسمة] بتاعة [اسم المشروع]، وارسم كل حيطة بالمقاس في ملف plan.json: الحيطان، والأبواب، والشبابيك، والأوض بأساميها، و[اللي برا البيت].
بعد كده اعمل جولة 3D على المتصفح من الملف ده، بعفش [ستايل التشطيب] وشمس غروب حقيقية، وخلّي الواحد يتمشى جواها من الموبايل بـ joystick، وفيها زراير للأوض.
ورّيني كل خطوة قبل اللي بعدها، وماترفعش أي حاجة على النت غير لما أقولك.
```

---

## ⚠️ نصايح مهمة

- **راجع المقاسات** في الرسمة النضيفة (Prompt 2) قبل ما تبني: غلطة في حيطة واحدة بتبوّظ البيت كله.
- **ماتنشرش رسمة عميل** من غير إذنه، وشيل اسم الشركة واللوجو من أي حاجة هتصوّرها أو تنشرها.
- **جرّب على الموبايل** قبل ما تبعت اللينك: افتحه بنفسك وامشي في كل الأوض.
- **Claude مش بيرفع ولا بيبعت حاجة لوحده**: كل الـ Prompts فيها "ماترفعش / Draft بس" — خليها زي ما هي.
- **Blender مجاني** وموديلات Poly Haven مجانية حتى للشغل التجاري (CC0)، فالتكلفة الوحيدة هي اشتراك Claude.

---

## 🚀 الخلاصة

| قبل | بعد |
|---|---|
| خطوط على ورقة بيضا | بيت 3D بشمس حقيقية |
| العميل بيتخيّل | العميل بيتمشى جوه البيت من الموبايل |
| استوديو 3D بآلاف الدولارات | Claude Code + أدوات مجانية |
| presentation زي كل الناس | لينك لبيتهم هم قبل أول مكالمة |

---

لو استفدت، تابعني عشان فيه Prompts وأتمتة أكتر جاية 🔥

**Steven Ayman — Vida AI**
