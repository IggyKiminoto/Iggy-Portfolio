# Handoff สำหรับแชทใหม่ — 3 ธันวาคม 2026

ไฟล์นี้รวมบริบทจาก 2 แหล่ง: แชท Claude ที่ทำ PR #12 และ #15 (ส่วนใหญ่ของไฟล์) และบันทึกของ **Codex** (หัวข้อ "ประวัติจาก Codex" ท้ายไฟล์)
แชทใหม่: อ่าน `CLAUDE.md` → ไฟล์นี้ → `public/images/covers/README.md` แล้วสรุปสถานะกับแผนให้เจ้าของเป็นภาษาไทยสั้น ๆ ก่อนลงมือ

> ไฟล์นี้เป็นภาพ ณ วันที่เขียน ข้อมูลจริงล่าสุดอยู่ใน repo และ PR บน GitHub เสมอ ถ้าไม่ตรงกันให้เชื่อ repo

---

## 1. สถานะตอนนี้

- เว็บจริง https://iggyscreation.com = branch `main` (PR #12 merge แล้ว + `handoff.md` ของ Codex)
- **มี PR เปิดค้าง 3 อัน ที่แก้ไฟล์ทับกัน** (ผลจากการทำงานซ้ำซ้อนระหว่าง Claude หลาย session กับ Codex):

| PR | branch | ทำอะไร | ชนกับอะไร | แนะนำ |
|---|---|---|---|---|
| [#15](https://github.com/IggyKiminoto/Iggy-Portfolio/pull/15) | `claude/peaceful-maxwell-7o0rqw` | เรียงงานอัตโนมัติ (ดาว → ปีใหม่ → ลำดับไฟล์), ป้าย ★, ป้ายที่มา `source`, ซ่อน Internal Podcast, แก้ข้อความ iCreator ตามประกาศผล, รวม handoff นี้ | merge เข้า main ได้ไม่ชน | **merge ก่อน** |
| [#13](https://github.com/IggyKiminoto/Iggy-Portfolio/pull/13) | `portfolio/clarify-icreator-results` | แก้ข้อความ iCreator (เรื่องเดียวกับ #15) | ชนกับ #15 ใน `public/content.js` | **ปิดทิ้ง** (#15 ทำครบแล้ว) |
| [#14](https://github.com/IggyKiminoto/Iggy-Portfolio/pull/14) | `claude/project-thread-lyv7yj` | ปรับ UX สำหรับ HR: หน้าต่างบนปกโชว์งาน featured 4 ชิ้น ("Start here"), `SITE.workOrder` (Video ขึ้นก่อน), โชว์ 2 แถวเต็ม, ปุ่ม Copy อีเมล, เรียง Work → About → Services | หลัง merge #15 จะชนใน `HOW-TO.md` และ `public/content.js` | **ถามเจ้าของก่อน** ว่าเอาไหม ถ้าเอา: merge main เข้า branch #14 แก้ชน แล้วเช็กว่า "Start here" ใช้ลำดับดาวแบบใหม่ |

- ผลทดลอง merge (3 ธ.ค.): main + #15 = ไม่ชน · ตามด้วย #13 = ชน `content.js` · ตามด้วย #14 = ชน `HOW-TO.md`, `content.js`
- เจ้าของ merge PR เองหลังดู Cloudflare preview (ลิงก์ preview อยู่ในคอมเมนต์ของบอท Cloudflare ในแต่ละ PR)

## 2. สิ่งที่แชทนี้ทำไปแล้ว (PR #12 merge แล้ว, PR #15 รอ merge)

- **BODY HACK: Work Pain Podcast — EP.1** งานล่าสุด ★ · YouTube · ชื่อตอนตามคลิปบน YouTube · ปก 1:1 จาก Canva หน้า 6
- **SB Design Square: Mattress Expo** (2025, ลูกค้าจ้าง) 4 คลิป: งานแรกบน IG ของเจ้าของ + 3 คลิปบนเพจ Mattress World · ผลลัพธ์ "งานแรกทำให้ได้งานต่ออีก 3 งาน"
- **AIS Sports Day 2024**, **iCreator Camp Gen 2: SONY Briefs** (5th winner จาก 100 คน), **UGC Reviews: Food & Shopping**, **Green Screen: Zero-Budget Movie Scene** เพิ่มใหม่
- Songkran Greeting มี 2 คลิป (2026 แนวนอน, 2025 แนวตั้ง) · RoV Day 2026 เพิ่มคลิปทีเซอร์ AI · ลูกค้า Rebranding = Chem by Jaejo, Character Design Proposals = OAZisCare · Mascot Animation ลิงก์ไป Microsoft Sway
- ซ่อน (`wip`): Project VTR, Instagram Filters, NFT Game Characters, Internal Podcast
- ระบบ: `format` ทีละคลิป (กรอบตัวเล่นเปลี่ยนตามคลิป), `thumbnail` (ปกสำรอง), `source`, การเรียงอัตโนมัติ, ป้ายดาว
- ระบบปก: ขั้นตอน + เช็กลิสต์ใน `public/images/covers/README.md` · ไกด์มุมไอคอน `design/cover-guide-800.png`

## 3. งานปก (เจ้าของกำลังทำผ่านมือถือ)

- Canva: ดีไซน์ **Iggy Portfolio Covers** (id `DAHcHkEK67g`) 800×800 · Codex ตั้งชื่อหน้าตามชื่อไฟล์ `.jpg` ไว้แล้ว แต่เจ้าของเรียงหน้าใหม่ได้ → **จับคู่ด้วยชื่อหน้า + ดูภาพจริงเสมอ** ถ้าไม่แน่ใจให้ถาม
- ที่เสร็จแล้ว: หน้า 6 = BODY HACK (ขึ้นเว็บแล้ว) · หน้า 1 (นกฮูก AIS) ยังทำไม่เสร็จ
- **ขั้นตอนเมื่อเจ้าของบอกว่าหน้าไหนเสร็จ:**
  1. หาดีไซน์ด้วย Canva connector (`search-designs` คำว่า "Iggy Portfolio Covers") → `export-design` เฉพาะหน้านั้น เป็น JPG 800×800 (ใส่ `pages`, `width`, `height`)
  2. ดาวน์โหลด → ตรวจว่าเป็นงานไหน → บีบให้ไม่เกิน 150 KB → บันทึกเป็น `public/images/covers/<ชื่อไฟล์>.jpg`
  3. อัปเดตเช็กลิสต์ใน `public/images/covers/README.md` (ช่อง "หน้า Canva" และ ✅)
  4. ทดสอบ Playwright จอคอม 1440×900 + มือถือ 390×844 → ส่งภาพหน้าจอ → push เข้า PR ของรอบนั้น
  5. ถ้า Canva ดึงไม่ได้ ให้บอกตรง ๆ แล้วขอ JPG ทางแชท ห้ามให้เจ้าของอัป GitHub เอง
- ข้อห้ามบนปก: มุมขวาบน (กรอบแดง 28%×20% บังทุกจอ, กรอบส้ม 45%×30% บังบนมือถือ) ห้ามวางข้อความหรือหน้าคน · ไม่ต้องใส่ชื่องานหรือป้ายประเภทงาน · ซ่อนไกด์ก่อนส่ง

### ลิงก์ผลงานตามชื่อไฟล์ปก (เปิดจากมือถือ กดแคปภาพได้เลย)

✅ ขึ้นเว็บแล้ว · ⬜ ยังไม่มีปก · 🙈 งานซ่อน (ไม่ต้องทำตอนนี้) · ★ งานติดดาว · รูปของงานกราฟิกเปิดจากเว็บจริง

| # | สถานะ | ผลงาน | ชื่อไฟล์ปก | หน้า Canva | ลิงก์ |
|---|---|---|---|---|---|
| 1 | ✅ | BODY HACK: Work Pain Podcast — EP.1 ★ | `body-hack-work-pain-podcast-ep-1.jpg` | 6 | [คลิป](https://www.youtube.com/watch?v=712x-5HYMkE) |
| 2 | ⬜ | HR Chatbot Launch Animation ★ | `hr-chatbot-launch-animation.jpg` |  | [คลิป](https://www.tiktok.com/@ais_club/video/7538425611467902216) |
| 3 | ⬜ | AIS Club Launch: Employer Branding ★ | `ais-club-launch-employer-branding.jpg` |  | [คลิป 1](https://www.tiktok.com/@ais_club/video/7161622924850367771) · [คลิป 2](https://www.tiktok.com/@ais_club/video/7173988177990913306) · [คลิป 3](https://www.tiktok.com/@ais_club/video/7189203236740533530) |
| 4 | ⬜ | RoV Day 2026 at Siam ★ | `rov-day-2026-at-siam.jpg` |  | [คลิป 1](https://www.tiktok.com/@iggylengame/video/7658989879522626836) · [คลิป 2](https://www.tiktok.com/@iggylengame/video/7664258469968612629) · [คลิป 3](https://www.tiktok.com/@iggylengame/video/7657973131671293204) |
| 5 | ⬜ | AI & VFX Edits for AIS | `ai-vfx-edits-for-ais.jpg` |  | [คลิป 1](https://www.tiktok.com/@ais_club/video/7701369408421154068) · [คลิป 2](https://www.tiktok.com/@ais_club/video/7481265093930437895) · [คลิป 3](https://www.tiktok.com/@ais_club/video/7638923717929651477) |
| 6 | ⬜ | JUMP Thailand Hackathon 2026 | `jump-thailand-hackathon-2026.jpg` |  | [คลิป 1](https://www.tiktok.com/@ais_club/video/7676400754101423380) · [คลิป 2](https://www.tiktok.com/@ais_club/video/7683364721118039313) · [คลิป 3](https://www.tiktok.com/@ais_club/video/7685719654207311124) · [คลิป 4](https://www.tiktok.com/@ais_club/video/7689094466644282645) |
| 7 | ⬜ | AIS Wellness: Hack Your Health | `ais-wellness-hack-your-health.jpg` |  | [คลิป](https://www.tiktok.com/@ais_club/video/7669755196855110919) |
| 8 | ⬜ | MAKE IT CONTENT Workshop | `make-it-content-workshop.jpg` |  | [คลิป](https://www.tiktok.com/@ais_club/video/7694612498561207572) |
| 9 | ⬜ | AIS 36th Anniversary | `ais-36th-anniversary.jpg` |  | [คลิป](https://www.tiktok.com/@ais_club/video/7692056564957564181) |
| 10 | ⬜ | RoV 10th Anniversary Exhibition | `rov-10th-anniversary-exhibition.jpg` |  | [คลิป](https://www.tiktok.com/@iggylengame/video/7693598745371495700) |
| 11 | ⬜ | RoV Community Party | `rov-community-party.jpg` |  | [คลิป 1](https://www.tiktok.com/@iggylengame/video/7597129496097082645) · [คลิป 2](https://www.tiktok.com/@iggylengame/video/7596625148455783701) · [คลิป 3](https://www.tiktok.com/@iggylengame/video/7597141740008508693) · [คลิป 4](https://www.tiktok.com/@iggylengame/video/7596649416795163924) · [คลิป 5](https://www.tiktok.com/@iggylengame/video/7597438483124276500) |
| 12 | ⬜ | RoV × Pasulol Songkran Campaign | `rov-pasulol-songkran-campaign.jpg` |  | [คลิป 1](https://www.tiktok.com/@iggylengame/video/7622302000113700117) · [คลิป 2](https://www.tiktok.com/@iggylengame/video/7625189174424980757) · [คลิป 3](https://www.tiktok.com/@iggylengame/video/7625287795392744724) · [คลิป 4](https://www.tiktok.com/@iggylengame/video/7622321059538144532) |
| 13 | ⬜ | Behind the Scenes: RoV Songkran Music Video | `behind-the-scenes-rov-songkran-music-video.jpg` |  | [คลิป 1](https://www.tiktok.com/@iggylengame/video/7629455901514124564) · [คลิป 2](https://www.tiktok.com/@iggylengame/video/7489839347240275208) |
| 14 | ⬜ | AIS × 3BB Mascot | `ais-3bb-mascot.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/char-ais3bb-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/char-ais3bb-2.jpg) |
| 15 | ⬜ | Character Design Proposals | `character-design-proposals.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/char-proposal-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/char-proposal-2.jpg) · [รูป 3](https://iggyscreation.com/images/work/char-proposal-3.jpg) · [รูป 4](https://iggyscreation.com/images/work/char-proposal-4.jpg) |
| 16 | ⬜ | Sticker Sheets & LINE Stickers | `sticker-sheets-line-stickers.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/illus-stickers-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/illus-stickers-2.jpg) · [รูป 3](https://iggyscreation.com/images/work/illus-stickers-3.jpg) · [รูป 4](https://iggyscreation.com/images/work/illus-stickers-4.jpg) · [รูป 5](https://iggyscreation.com/images/work/illus-stickers-5.jpg) · [รูป 6](https://iggyscreation.com/images/work/illus-line-sticker.jpg) · [รูป 7](https://iggyscreation.com/images/work/illus-brand-collab.jpg) |
| 17 | ⬜ | Internal Comms Infographics | `internal-comms-infographics.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/gfx-infographic-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/gfx-infographic-2.jpg) · [รูป 3](https://iggyscreation.com/images/work/gfx-infographic-3.jpg) · [รูป 4](https://iggyscreation.com/images/work/gfx-infographic-4.jpg) · [รูป 5](https://iggyscreation.com/images/work/gfx-infographic-5.jpg) |
| 18 | ⬜ | Staff Party TikTok Challenge | `staff-party-tiktok-challenge.jpg` |  | [รูป](https://iggyscreation.com/images/work/gfx-tiktok-challenge.jpg) |
| 19 | ⬜ | Social Posts for AIS Club | `social-posts-for-ais-club.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/gfx-social-posts-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/gfx-social-posts-2.jpg) · [ลิงก์](https://www.facebook.com/share/p/1DseW6jCqz/) · [ลิงก์](https://www.facebook.com/share/p/1BJoRyqCSD/) · [ลิงก์](https://www.facebook.com/share/p/1R8phXSvxq/) · [ลิงก์](https://www.facebook.com/share/p/17a1dhpMTq/) |
| 20 | ⬜ | Podcast Summary Infographics | `podcast-summary-infographics.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/gfx-podcast-summary-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/gfx-podcast-summary-2.jpg) |
| 21 | ⬜ | Rebranding: Visual Identity | `rebranding-visual-identity.jpg` |  | [รูป](https://iggyscreation.com/images/work/gfx-rebranding.jpg) · [ลิงก์](https://www.instagram.com/chem.by.jaejo/) |
| 22 | ⬜ | Festival E-card | `festival-e-card.jpg` |  | [รูป](https://iggyscreation.com/images/work/gfx-ecard-songkran.jpg) |
| 23 | 🙈 | Instagram Filters | `instagram-filters.jpg` |  | [รูป](https://iggyscreation.com/images/work/gfx-ig-filters.jpg) |
| 24 | 🙈 | NFT Game Characters | `nft-game-characters.jpg` |  | [รูป](https://iggyscreation.com/images/work/char-nft.jpg) |
| 25 | ⬜ | Competition Entries | `competition-entries.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/gfx-comp-fastwork.jpg) · [รูป 2](https://iggyscreation.com/images/work/gfx-comp-australian-embassy.jpg) |
| 26 | ⬜ | Better Content with Generative AI | `better-content-with-generative-ai.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/ld-ai-class-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/ld-ai-class-2.jpg) · [รูป 3](https://iggyscreation.com/images/work/ld-ai-class-3.jpg) · [รูป 4](https://iggyscreation.com/images/work/ld-ai-class-4.jpg) |
| 27 | 🙈 | Internal Podcast (Video Series) | `internal-podcast-video-series.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/video-podcast-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/video-podcast-2.jpg) |
| 28 | ⬜ | SB Design Square: Mattress Expo ★ | `sb-design-square-mattress-expo.jpg` |  | [คลิป 1](https://www.facebook.com/reel/1368411784467787) · [คลิป 2](https://www.instagram.com/reel/DF47eIpPx4c/) · [คลิป 3](https://www.facebook.com/SBMattressWorld/videos/3974091859510343/) · [คลิป 4](https://www.facebook.com/SBMattressWorld/videos/1226994228963363/) |
| 29 | ⬜ | Songkran Greeting: Before / After | `songkran-greeting-before-after.jpg` |  | [คลิป 1](https://www.facebook.com/reel/1726035329111426) · [คลิป 2](https://www.facebook.com/reel/1379832099821431) |
| 30 | 🙈 | Project VTR | `project-vtr.jpg` |  | [รูป](https://iggyscreation.com/images/work/video-project-vtr.jpg) |
| 31 | ⬜ | AIS × 3BB Mascot Animation | `ais-3bb-mascot-animation.jpg` |  | [รูป 1](https://iggyscreation.com/images/work/anim-ais3bb-1.jpg) · [รูป 2](https://iggyscreation.com/images/work/anim-ais3bb-2.jpg) · [Sway](https://sway.cloud.microsoft/jgscij4XgmxJVDFh?ref=Link) |
| 32 | ⬜ | AIS Sports Day 2024: Team Captains | `ais-sports-day-2024-team-captains.jpg` |  | [คลิป](https://www.facebook.com/reel/870470888570657) |
| 33 | ⬜ | iCreator Camp Gen 2: SONY Briefs ★ | `icreator-camp-gen-2-sony-briefs.jpg` |  | [คลิป 1](https://www.instagram.com/reel/DJu9Cd9z8Fm/) · [คลิป 2](https://www.instagram.com/reel/DJIZD18zAYo/) |
| 34 | ⬜ | UGC Reviews: Food & Shopping | `ugc-reviews-food-shopping.jpg` |  | [คลิป 1](https://www.instagram.com/reel/DFE5inbvAk_/) · [คลิป 2](https://www.instagram.com/reel/DHSbKQOPv_5/) · [คลิป 3](https://www.instagram.com/reel/DEh_RnLygUq/) · [คลิป 4](https://www.instagram.com/reel/CySKFP3yZSY/) |
| 35 | ⬜ | Green Screen: Zero-Budget Movie Scene | `green-screen-zero-budget-movie-scene.jpg` |  | [คลิป](https://www.tiktok.com/@ikkyoxd/video/7616574995463982357) |

## 4. คำถามที่ยังรอเจ้าของตอบ

| เรื่อง | คำถาม |
|---|---|
| PR #14 | เอาการปรับ UX ชุดนี้ไหม (หน้าต่าง "Start here", Video ขึ้นก่อน, 2 แถว, ปุ่ม Copy อีเมล, About ก่อน Services) |
| บทบาท | iCreator Camp, UGC Reviews, Green Screen: คิด / ถ่าย / พากย์ / ตัด ทำเองหมดไหม (ตอนนี้ `role: []` + TODO) |
| SB Design Square | งานแรกบน IG ทำส่วนไหน และเป็นงานจ้างหรือทำเพิ่มเอง |
| ดาว Graphic | ยังไม่มีงานติดดาว ให้เจ้าของเลือก 2–3 ชิ้น |
| ปีงานกราฟิก | 8 ชิ้นไม่มีปี (AIS × 3BB Mascot, Character Design Proposals, Sticker Sheets, Internal Comms Infographics, Social Posts, Podcast Summary, Rebranding, Festival E-card, Competition Entries) → ตอนนี้ไปอยู่ท้ายโฟลเดอร์ |
| Sticker Sheets | `source` เป็น client หรือ personal |
| ข้อมูลจาก Notion ที่รอยืนยัน | Jungle Juice เกี่ยวกับ Sale Here จริงไหม (เว็บเขียน "barter via Sale Here" ตามที่เจ้าของบอกในแชท) · Index Living Mall เป็น barter หรือทำเอง · ฟุตเทจ Green Screen มาจากไหน และขึ้นเว็บได้ไหม |
| ลิงก์ที่รอ | Internal Podcast: คลิปสั้นบน YouTube unlisted (แล้วเอา `wip` ออก) · Mascot Animation: ถ้าอัป YouTube unlisted ได้จะเล่นในเว็บได้ · Instagram Filters: มีคลิปอัดหน้าจอไหม |
| อื่น ๆ (ค้างจากเดิม) | เลือก `cardStyle` polaroid/overlay หลังทำปกครบ · ชุดตัวละคร `character/<mode>/1..6.png` · `asOf` ของ side projects |

Notion ของเจ้าของ: หน้า "🎥 Creator Work & Portfolio" (มีฐานข้อมูล Creator Projects / Creator Pieces และรายการ "สิ่งที่ Iggy ต้องยืนยัน") เป็นรายการทำงานที่ยังไม่ครบ ข้อที่เขียนว่า "รอยืนยัน" ห้ามขึ้นเว็บ

## 5. เรื่องทางเทคนิคที่เรียนรู้จากแชทนี้

- **Facebook:** ลิงก์ `share/v/…` ให้เปิดเบราว์เซอร์ (Playwright) ดูว่าไปจบที่ `facebook.com/<page>/videos/<id>/` แล้วเก็บลิงก์นั้น · `/videos/` อาจเป็นแนวตั้ง และ `/reel/` อาจเป็นแนวนอน → ใส่ `format` ทีละคลิป · Facebook ไม่มีปกอัตโนมัติ: ดึง `og:image` ของหน้า reel มาทำ `images/thumbs/fb-<id>.jpg` แล้วใส่ `thumbnail`
- **Instagram:** ภาพปกจาก `og:image` มีไอคอนปุ่มเล่นติดมา ให้ดึงภาพใหญ่สุดจากหน้า `/reel/<code>/embed` แทน → `images/thumbs/ig-<code>.jpg`
- **TikTok:** oEmbed ตอนนี้ไม่ส่งภาพปกแล้ว ให้ดึง poster จาก `tiktok.com/player/v1/<id>` → `images/thumbs/tt-<id>.jpg`
- **YouTube:** ใช้ `maxresdefault` 960×540 เป็น `images/thumbs/yt-<id>.jpg` + `thumbnail`
- ห้ามปลอม User-Agent เป็น crawler (ระบบปฏิเสธ) ใช้ Playwright ปกติแทน
- งาน **AIS Wellness: Hack Your Health** ปกอัตโนมัติจาก TikTok เป็นภาพดำ ต้องมีปกทำเองถึงจะหาย
- หลัง merge ทุกครั้ง: รีเซ็ต branch จาก `origin/main` แล้ว push `--force-with-lease` · หนึ่งรอบ feedback = หนึ่ง PR

---

## 6. ประวัติจาก Codex (บันทึกเดิม 3 ธ.ค. 2026 ย่อ)

- 27 พ.ย. Codex ตั้งชื่อหน้าใน Canva **Iggy Portfolio Covers** ตามชื่อไฟล์ `.jpg` และเพิ่มหน้าจนครบ 30 หน้า (ตอนนั้นยังไม่มีงานที่เพิ่มทีหลัง) · ไฟล์: https://www.canva.com/design/DAHcHkEK67g/mCc5vlJz83Ada0EiyLXqRQ/edit
- ลองวางภาพผ่าน Canva connector ไม่สำเร็จ ยกเลิกแล้ว ไม่มีภาพถูกวางใน Canva
- Codex ไม่ได้แก้โค้ดเว็บ ไม่ได้อัปปก ไม่ได้ deploy · เพิ่มแค่ `handoff.md` ตรงเข้า main
- PR #13 (iCreator) ถูกเปิดจาก branch `portfolio/clarify-icreator-results` ระหว่างที่ #15 แก้เรื่องเดียวกัน
- เจ้าของต้องการทำปกผ่านมือถือ: เปิดลิงก์ → แคปภาพ → ใส่ Canva บนมือถือ → บอก Claude ว่าหน้าไหนเสร็จ → Claude นำขึ้นเว็บตามขั้นตอนในหัวข้อ 3 · ไม่ต้องพยายามแคปภาพแทนเจ้าของ และไม่เปลี่ยน UI เว็บระหว่างทำปกถ้าไม่ได้ขอ

---

## 7. ข้อความเริ่มแชทใหม่ (copy ไปวางได้เลย)

```
อ่าน CLAUDE.md, handoff.md และ public/images/covers/README.md ฉบับล่าสุดใน repo ก่อน
(ถ้า handoff.md ใน main ยังเป็นฉบับเก่าของ Codex ให้อ่านจาก branch claude/peaceful-maxwell-7o0rqw หรือ PR #15)
แล้วสรุปสถานะกับแผนทำต่อสั้น ๆ เป็นภาษาไทย:
1. PR ที่ค้าง (#13, #14, #15) ควรทำยังไงตามลำดับ
2. คำถามที่ยังรอฉันตอบ

ตอนนี้ฉันจะเปิดคลิป แคปภาพ และใส่ Canva ผ่านมือถือเอง
ใช้ตาราง "ลิงก์ผลงานตามชื่อไฟล์ปก" ใน handoff.md เป็นลิงก์ให้กดง่าย (อัปเดตให้ตรง repo ถ้ามีงานเปลี่ยน)
แล้วรอฉันแจ้งว่าปกไหนเสร็จ ค่อยนำขึ้นเว็บตามขั้นตอนเดิม (ดึงจาก Canva → 800×800 ≤150 KB → เช็กลิสต์ → ทดสอบ → PR)
```
