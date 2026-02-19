# UX/UI Design Proposal: Bluesky Mobile App

## 1) Product Vision
Bluesky Mobile ควรให้ความรู้สึก **เร็ว โปร่งใส และควบคุมได้** โดยผู้ใช้มีอิสระในการเลือก feed, moderation, และ algorithm ของตัวเอง ในขณะเดียวกัน onboarding และการโพสต์ต้องเรียบง่ายเหมือน social app ทั่วไป

---

## 2) Design Principles
1. **Open by default, safe by design**  
   แสดงความเปิดกว้างของเครือข่าย แต่ให้ผู้ใช้ตั้งค่าความปลอดภัยได้ง่าย
2. **Composable experience**  
   ผู้ใช้ “ประกอบ” ประสบการณ์ตัวเองจาก feed, list, moderation labels
3. **Speed-first interactions**  
   โหลดไว เลื่อนลื่น โต้ตอบทันที โดยเฉพาะ timeline และ compose
4. **Low-friction creation**  
   ลดจำนวนขั้นตอนในการโพสต์/รีโพสต์/ตอบกลับ
5. **Accessible for everyone**  
   contrast ดี, touch target ใหญ่, รองรับ screen reader และ dynamic type

---

## 3) Primary Personas
- **Explorer (ผู้ใช้ใหม่)**: อยากลองโซเชียลใหม่ที่ไม่ toxic
- **Curator (ผู้จัด feed/list)**: สนใจปรับแต่ง timeline ตามความสนใจ
- **Creator (ผู้ผลิตคอนเทนต์)**: ต้องการเครื่องมือโพสต์และ analytics พื้นฐาน
- **Safety-conscious user**: ให้ความสำคัญกับการกรองเนื้อหา/ความเป็นส่วนตัว

---

## 4) Information Architecture (Mobile)
### Bottom Navigation (5 tabs)
1. **Home** – Following / Discover / Custom Feeds
2. **Search** – ค้นหาโพสต์ ผู้ใช้ และหัวข้อ
3. **Compose (FAB หรือ center action)** – สร้างโพสต์
4. **Notifications** – Mentions, replies, likes, follows
5. **Profile** – โปรไฟล์, lists, settings ย่อ

### Secondary Navigation
- Home segment: Following | Discover | Feeds
- Profile segment: Posts | Replies | Media | Likes

---

## 5) Core User Flows
### A) Onboarding (ใหม่)
1. Welcome → Sign up / Log in
2. เลือกความสนใจ (topics)
3. แนะนำ custom feeds ที่เหมาะสม
4. ตั้งค่า moderation แบบเร็ว (3 preset: Relaxed / Balanced / Strict)
5. Follow account แนะนำ 5–10 บัญชี
6. เข้า Home พร้อม empty-state tips

**UX goal:** ผู้ใช้ใหม่เห็นโพสต์ที่น่าสนใจภายใน 60 วินาที

### B) Post Creation
1. Tap Compose
2. ใส่ข้อความ + media/link/alt text
3. preview และ content warning (optional)
4. Post สำเร็จ พร้อม snackbar “View post”

**UX goal:** โพสต์สำเร็จใน ≤ 2 taps จากหน้า Home

### C) Feed Personalization
1. เข้า Home > Feeds
2. กด “+ Add feed”
3. ค้นหา feed, preview 3–5 โพสต์
4. Pin feed ในลำดับที่ต้องการ

**UX goal:** ผู้ใช้รู้สึกว่า feed ถูกปรับให้ “ของฉันเอง”

---

## 6) Screen-by-Screen UI Spec
## 6.1 Home Timeline
- Header: โลโก้ Bluesky + ปุ่ม inbox/setting ย่อ
- Segment control: Following / Discover / Feeds
- Composer shortcut: “What’s happening?”
- Post card ประกอบด้วย:
  - Avatar + display name + handle
  - Post text (รองรับ expandable)
  - Media grid (1/2/4)
  - Actions: reply, repost, like, share
  - Label chips (เช่น Sensitive, Political)
- Infinite scroll + pull to refresh

### 6.2 Search
- Search bar fixed top
- Tabs: Top | Latest | People | Feeds
- Suggestion chips ตามเทรนด์
- Empty state: “ลองค้นหา topic หรือผู้ใช้”

### 6.3 Notifications
- Filters: All | Mentions | Follows | Likes | Reposts
- Group notifications เพื่อลดความรก
- Quick actions: Follow back, Mute thread

### 6.4 Profile
- Cover + avatar + follow button
- Stats: Followers / Following / Posts
- CTA: Edit profile / Share profile
- Sticky tabs: Posts / Replies / Media / Likes

### 6.5 Settings & Moderation
- Privacy: account visibility, block/mute lists
- Moderation: label filters, keyword mutes
- Feed management: reorder, pin, remove
- Accessibility: text size, reduced motion, high contrast

---

## 7) Visual Design System
### Color Tokens (suggested)
- Primary: `#1185FE` (Bluesky Blue)
- Surface: `#FFFFFF`, `#F7F9FC`
- Text Primary: `#0F172A`
- Text Secondary: `#475569`
- Success: `#16A34A`, Warning: `#F59E0B`, Danger: `#DC2626`

### Typography
- Headline: 24/20 semibold
- Title: 18 semibold
- Body: 16 regular
- Caption: 13 regular
- Line height อย่างน้อย 1.4 เพื่อ readability

### Components (minimum set)
- Buttons: Primary / Secondary / Tertiary / Destructive
- Input: default, focused, error, disabled
- Chips: topic, moderation label
- Cards: Post, Feed preview, User recommendation
- Bottom sheet: report/mute/block actions

---

## 8) Accessibility Checklist
- Contrast ratio ไม่น้อยกว่า WCAG AA
- Touch target ขั้นต่ำ 44x44 pt
- รองรับ Dynamic Type ทั้ง iOS/Android
- ทุก media ต้องเพิ่ม alt text ได้ง่าย
- รองรับ screen reader labels สำหรับ action icon ทั้งหมด

---

## 9) UX Writing (Tone)
- น้ำเสียง: เป็นมิตร กระชับ ไม่ตัดสิน
- หลีกเลี่ยงข้อความ technical เกินไป
- ตัวอย่าง microcopy:
  - Empty feed: “ยังไม่มีโพสต์ในฟีดนี้ ลองเพิ่มแหล่งเนื้อหาใหม่”
  - Mute confirmation: “ซ่อนคอนเทนต์นี้แล้ว คุณเปลี่ยนได้ใน Settings”

---

## 10) MVP Scope (6–8 weeks)
### In scope
- Auth + onboarding
- Home (Following/Discover)
- Compose + media upload
- Notifications พื้นฐาน
- Profile + basic settings
- Moderation presets

### Out of scope (phase 2)
- Advanced analytics creator
- Cross-account posting
- Deep feed rule builder

---

## 11) Success Metrics
- Activation rate Day 0 (สมัครแล้วทำ first follow/post)
- Time-to-first-value (เห็นโพสต์ที่ relevant)
- 7-day retention
- Post creation conversion
- Mute/block usage + report resolution feedback

---

## 12) Prototype Plan
1. สร้าง low-fi wireframe: Onboarding, Home, Compose, Profile
2. ทดสอบ usability 5–8 คน (think-aloud)
3. ปรับ pain points แล้วทำ hi-fi UI kit
4. ส่ง dev handoff ผ่าน Figma specs + design tokens

