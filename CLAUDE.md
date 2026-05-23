# BiVi — Landing Page & Project Setup

## Project Context

**BiVi** — Compañía conversacional por voz para adultos mayores. MVP validation project for UCEMA Diplomatura en IA — Prompt Engineering.

**Author:** Rodrigo Lazaroff  
**Delivery:** 7 de junio de 2026  
**MVP Version:** 1.2

---

## What We Built

### Landing Page (`landing.html`)

Production-grade HTML landing page for BiVi. Single-page, mobile-first responsive, zero dependencies.

**Aesthetic Direction:** Warm editorial + calm technology. Memorable orb animation representing BiVi's voice presence.

**Key Features:**
- **Sticky navbar** with section links (Inicio, Para qué sirve, Cómo funciona, Para quién es)
- **Animated orb** in hero — pulsing rings + breathing core + audio bars visualization
- **6 main sections:**
  1. Hero — headline + CTA + animated orb
  2. Features (Para qué sirve) — 3 cards with feature descriptions
  3. How it works (Cómo funciona) — 3 steps with wave divider
  4. For whom (Para quién es) — honest description of Juan, 80y old
  5. Final CTA — call to action in blue section
  6. Footer — contact + privacy note

**Design Details:**
- **Typography:** Fraunces (serif, distinctive) for headings + Atkinson Hyperlegible (accessible) for body
- **Colors:** 
  - Primary blue: `#1B75BC`
  - Primary green: `#6CB33F`
  - Background soft: `#EBF4FA`, `#EBF5E8`
  - Text: `#1A2E3B`
- **Animations:** CSS-only (no JS dependencies). Ring pulse, orb breathe, audio bars wave, fade-up on scroll
- **Interaction:** Active section detection via Intersection Observer, smooth scroll navigation
- **Responsive:** Breakpoints sm (768px), md (1024px). Nav links hidden on mobile

**Design Principles Applied:**
- No generic AI aesthetics (avoided Inter, overused fonts)
- Bold, intentional color palette (not timid)
- Meaningful micro-interactions (active states, hover effects)
- Generous negative space + organic layout
- No pricing, fake testimonials, or invented metrics (honesty over marketing)

---

## Technical Stack

**Current:**
- Static HTML5
- CSS3 (custom properties, grid, flexbox, animations)
- Vanilla JavaScript (Intersection Observer, smooth scroll)
- Google Fonts (Fraunces + Atkinson Hyperlegible)

**Next Phase (Claude Code Desktop):**
- Next.js 14 with App Router
- TypeScript
- Tailwind CSS
- Supabase (Auth + Database)
- Gemini Live API (voice conversation)
- PWA manifest + service worker
- Vercel deployment

---

## MVP Architecture (From Declaration)

### Three Components

```
LANDING PAGE (bivi.app)
    ↓
DASHBOARD (/dashboard) — Caregiver login & adult data
    ↓
PWA APP (Home screen icon) — Juan's voice interface
```

### Layers (as per MVP plan)

| Capa | Focus | Timeline |
|------|-------|----------|
| **1** | Landing + Next.js skeleton (done: HTML mockup) | Days 1-3 |
| **2** | Auth (Supabase) + Dashboard | Days 4-7 |
| **3** | Gemini Live voice conversation | Days 8-14 (critical) |
| **4** | PWA install + Resend email + Vercel deploy | Days 15-18 |
| **5** | Field validation (Phase B) with 3 real users | Days 19-21 |
| **6** | Final PDF delivery + Gamma presentation | Days 22-25 |

---

## MVP Scope (What's In)

✅ **Landing page:** Public, mobile-first, single scroll, 6 sections  
✅ **Dashboard:** Minimal, post-login only, adult data form + install button  
✅ **App (PWA):** Single screen, giant mic button → BiVi speaks → 10min max session  
✅ **Auth:** Email + password via Supabase  
✅ **Voice:** Gemini Live API with native audio, context injected per session  
✅ **Email:** Welcome mail to caregiver (Resend)  
✅ **Install:** "Add to home screen" prompt + manual iOS instructions  

---

## Out of Scope (What's Not)

❌ Dashboard metrics or analytics  
❌ Mood analysis or reports to caregiver  
❌ IoT integration (smart speakers, watches, etc.)  
❌ Clinical data or medication reminders  
❌ Persistent memory between sessions  
❌ Push notifications  
❌ Multiple adults per account (1:1 in MVP)  
❌ Voice cloning  
❌ Monetization  
❌ Auto password recovery  
❌ Native apps (PWA only)  

---

## Key Design Decisions

### Landing Page Specifics

**Hero Section:**
- Large, emotional typography (Fraunces serif)
- Animated orb = memorable differentiator
- Subtitle explains value prop simply
- CTA buttons appear in navbar + hero

**Navbar:**
- Sticky, semi-transparent with backdrop blur
- Section links auto-detect active section
- Logo + links + CTA aligned horizontally
- Pills highlight on active/hover

**Feature Cards:**
- 3 columns (desktop), 1 (mobile)
- Hover state: lift + shadow + top border gradient
- Icons with soft background pills

**How It Works:**
- Large numbers (1, 2, 3) with gradient
- Connected by horizontal line (desktop only)
- Wave divider between sections

**Juan Section:**
- Large quote mark decoration (opacity)
- Honest, non-marketing tone
- Privacy note at bottom

**Animations:**
- Fade-up on scroll (Intersection Observer)
- Ring pulse + orb breathe (infinite, smooth)
- Audio bars wave (staggered delay)
- No jank, all CSS keyframes

---

## Next Steps

### Before Claude Code Desktop

1. **Field validation Phase A** (concurrent)
   - 3 interviews (15 min each) with Juan + 2 others
   - Guion: daily routine, loneliness, button adoption, churn risk
   - Notes → PDF section "Validación cualitativa previa"

2. **Architecture finalization**
   - Supabase schema (profiles, elders, sessions tables)
   - RLS policies
   - Env vars + secrets
   - Next.js folder structure
   - Wireframes for all 3 components

### Claude Code Desktop (Capa 1+)

Prompt will include:
- Landing page (convert HTML → Next.js component)
- Dashboard skeleton (login form + adult form + install button)
- App skeleton (mic button → placeholder voice interface)
- TypeScript strict mode
- Tailwind for all styling
- Mobile-first responsive

---

## Validation Metrics (End of MVP)

**Quantitative:**
- ≥ 3 real elderly users test BiVi for 1 week
- ≥ 3 uses per week (without reminders) = **primary metric**
- ≥ 3 min avg session duration
- ≥ 90% session completion rate

**Qualitative:**
- Interview: "Would you use it again tomorrow?"
- Interview: "What felt weird? What was comfortable?"
- Interview: "Was there a moment you thought 'not for me'?"

**Success Threshold:**
- Primary metric hit + 2/3 users say "yes" to daily re-use

---

## Side B: Ethics & AI

Three angles to develop in final PDF:

1. **Privacy + Consent:** Juan doesn't understand APIs. Who consents? How do we handle audio passing through Google's servers (US)?

2. **Emotional Dependency:** Does BiVi complement or compete with human contact? Risk mitigation: BiVi doesn't present as friend, doesn't encourage long sessions, refers to family on high emotional load.

3. **Care vs. Surveillance:** V2 will show caregiver metrics. How do we prevent it from becoming voyeurism? Control = Juan's, not caregiver's.

---

## Course Tools Used

- **Proyectos (Clase 4):** This project in Claude with context persistence
- **Razonamiento Avanzado (Práctica 2):** MVP hypothesis definition + rigor
- **Deep Research (Práctica 2):** Secondary data on elderly loneliness in Argentina
- **Claude Code / Vibe Coding (Clase 9):** Layer-by-layer MVP building
- **Generación de Imágenes (Práctica 4):** Logo, illustrations, mockups
- **Creación de Sitios Web (Clase 7):** Landing page public-facing design
- **Generación de Presentaciones (Clase 6):** Gamma deck for defense

**Total: 7 tools (4 minimum required)**

---

## Files in Repo

```
BiVi/
├── landing.html          # Production landing page
├── CLAUDE.md             # This memory file
├── README.md             # (TODO: Quick start guide)
└── (future phases)
    ├── next.js/          # Full app (Capa 1-4)
    ├── supabase/         # Schema + RLS policies
    ├── docs/             # PDF sections, interviews, research
    └── assets/           # Icons, illustrations
```

---

## How to Use This Repo

1. **View landing:** Open `landing.html` in any browser
2. **Start Next.js phase:** Run prompt in Claude Code Desktop (prompt TBD)
3. **Deploy:** Vercel + custom domain `bivi.app`
4. **Validate:** 1-week field test with 3 real users

---

## Contact & Questions

- **MVP Declaration:** Approved v1.2 (17 May 2026)
- **Landing Design:** Ready for review (23 May 2026)
- **Next review:** After Phase A field interviews

---

*Generated by Claude 3.5 Sonnet + Vibe Coding methodology*  
*UCEMA — Diplomatura en IA, Prompt Engineering*
