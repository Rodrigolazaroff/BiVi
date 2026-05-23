# BiVi

**Una compañía cuando no hay nadie cerca.**

Compañía conversacional por voz para adultos mayores. MVP validation project.

## Quick Start

### View Landing Page

```bash
# Just open landing.html in your browser
open landing.html
```

### Project Structure

- **`landing.html`** — Production-grade landing page (responsive, no deps)
- **`CLAUDE.md`** — Full project context & memory

### Next: Claude Code Desktop

The full Next.js app (dashboard + voice interface) builds in Claude Code Desktop using Capa 1-4 from the MVP plan.

See `CLAUDE.md` for architecture details.

## Colors

- **Primary Blue:** `#1B75BC`
- **Primary Green:** `#6CB33F`
- **Background:** `#EBF4FA`, `#EBF5E8`, `#F4F8FB`

## Typography

- **Headings:** Fraunces (serif)
- **Body:** Atkinson Hyperlegible (accessibility-focused)

Both from Google Fonts.

## MVP Phases

| Fase | Scope | Status |
|------|-------|--------|
| **0** | MVP Declaration | ✅ Done |
| **1** | Landing + skeleton (HTML mockup) | ✅ Done |
| **2** | Auth + Dashboard | ⏳ Next |
| **3** | Voice conversation (Gemini Live) | ⏳ |
| **4** | PWA + Deploy | ⏳ |
| **5** | Field validation (3 real users) | ⏳ |
| **6** | Final PDF + Presentation | ⏳ |

## Notes

- Single user (elder) per caregiver in MVP
- No metrics or memory between sessions
- Privacy-first: no conversation transcripts stored
- Field test: 1 week with 3 real elderly users

See `CLAUDE.md` for full design decisions, scope, and ethics discussion.

---

**Author:** Rodrigo Lazaroff  
**Diplomatura en IA — Prompt Engineering, UCEMA**  
**Delivery:** 7 de junio de 2026
