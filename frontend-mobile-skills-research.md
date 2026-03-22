# Frontend & Mobile Design Skills Research
## Finding the Best Skills for Professional, Non-Generic Websites

**Date:** February 5, 2026  
**Goal:** Identify the best available skills that ensure websites look professional and polished on mobile — not like vibe-coded AI slop.

---

## The Honest Assessment

Here's the reality: **no single skill will magically make your sites look amazing on mobile.** The existing ecosystem is still young, and most skills focus on either aesthetics OR responsive behavior — rarely both at a professional level. That said, there are a few standouts worth combining.

---

## 🏆 Tier 1: The Best Available Skills

### 1. `elite-frontend-ux` by Majid Manzarpour
**Source:** [GitHub Gist](https://gist.github.com/majidmanzarpour/8b95e5e0e78d7eeacd3ee54606c7acc6)  
**What it is:** The most comprehensive single skill I found. A 10-section monster covering everything from design tokens to conversion optimization.

**Why it's the best for you:**
- Has a complete **design token system** (typography scale, spacing scale, color system, animation timing) — this is what separates professional sites from amateur ones
- Explicit **mobile anti-patterns** section (touch targets < 44×44px, body text < 16px, horizontal scrolling, no tap feedback, fixed elements blocking thumb zone)
- **WCAG accessibility** baked in as non-negotiable requirements, not afterthoughts
- **SaaS dashboard patterns** AND **landing page patterns** — covers both MediaWave client work and app-style interfaces
- Tailwind best practices with `cn()` helper, CVA variants, dark mode
- Explicit **anti-patterns list** for visual, UX, technical, and mobile — this is gold for avoiding AI clichés
- Pre-delivery checklist you can run before handing off to clients

**What it lacks:**
- No RTL/Hebrew-specific guidance (you'd need to add that yourself)
- Doesn't cover performance optimization (Core Web Vitals, image loading)
- No testing/verification workflow

**Verdict:** ⭐ Install this one first. It's the closest thing to a comprehensive professional frontend standard.

---

### 2. `frontend-design` (Official Anthropic Plugin)
**Source:** [GitHub - anthropics/claude-code](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)  
**What it is:** Anthropic's own skill, focused on bold aesthetic direction and avoiding "AI slop."

**Why it matters:**
- Already installed in your Claude.ai environment (the `frontend-design` skill you already have)
- Strong on **aesthetic philosophy** — forces Claude to commit to a bold direction rather than defaulting to safe choices
- Good typography guidance (avoid Inter/Roboto/Arial, pair distinctive display + body fonts)
- Motion/animation principles (staggered reveals, scroll-triggering)
- Spatial composition (asymmetry, overlap, grid-breaking)

**What it lacks:**
- Almost **zero mobile/responsive guidance** — this is its biggest weakness
- No design tokens or systematic values
- No accessibility requirements
- No component patterns or code structure guidance
- It's about *taste*, not *craft*

**Verdict:** Good for creative direction, but alone it will NOT produce professional mobile experiences. Use it as a complement to `elite-frontend-ux`, not a replacement.

---

### 3. `frontend-responsive-design-standards` by maxritter (Claude CodePro)
**Source:** [claude-plugins.dev](https://claude-plugins.dev/skills/@maxritter/claude-codepro/frontend-responsive-design-standards)  
**What it is:** A focused skill specifically for responsive/mobile-first layouts.

**Why it's useful:**
- Dedicated to the exact problem you're asking about — making things work across screen sizes
- Mobile-first CSS methodology with proper breakpoint hierarchy
- Fluid containers, flexible units, responsive grids
- Touch-friendly target sizing
- Image optimization patterns for different screens
- Testing verification at key breakpoints

**What it lacks:**
- Part of the paid Claude CodePro suite (free 7-day trial, then subscription)
- Narrowly focused — no design aesthetics, no component patterns
- More of a "coding standards" reference than a creative skill

**Verdict:** The best dedicated responsive skill available, but needs to be paired with aesthetic skills. Note: it's behind a paywall as part of the CodePro bundle.

---

### 4. `frontend-designer` by jamesrochabrun
**Source:** [claude-plugins.dev](https://claude-plugins.dev/skills/@jamesrochabrun/skills/frontend-designer)  
**What it is:** A comprehensive design system skill with code patterns for accessible, responsive components.

**Why it's useful:**
- Full design token system (colors, spacing, typography, shadows, radii)
- Component composition patterns (React + Vue examples)
- Mobile-first responsive approach with `clamp()` for fluid typography
- 12-column grid with mobile fallbacks
- Accessibility built into every component (skip links, ARIA, focus management)
- Framework-agnostic — works with React, Vue, Svelte, or plain HTML/CSS

**What it lacks:**
- Less opinionated about aesthetic direction than the Anthropic skill
- Doesn't cover landing page / marketing page patterns
- No conversion optimization or UX psychology

**Verdict:** Excellent for systematic, accessible component development. Pair with the Anthropic `frontend-design` skill for creative direction.

---

## 🥈 Tier 2: Worth Knowing About

### 5. `frontend-dev` by hemangjoshi37a (Visual Testing Plugin)
**Source:** [GitHub](https://github.com/hemangjoshi37a/claude-code-frontend-dev)  
**What it is:** A Claude Code plugin with visual testing — AI that can actually *see* your UI.

**Why it's interesting:**
- Closed-loop visual testing: Write code → Screenshot → AI validates → Auto-fix
- Coordinates 5 specialized agents (UX Design, SEO, Dev Server, Testing, Coordinator)
- Could theoretically verify mobile rendering issues

**Limitation:** Claude Code plugin only (not for Claude.ai), requires Playwright setup.

### 6. `web-artifacts-builder` (Official Anthropic)
**Source:** [GitHub - anthropics/claude-code](https://github.com/anthropics/claude-code/tree/main/plugins)  
**What it is:** Builds complex artifacts using React, Tailwind CSS, and shadcn/ui instead of single HTML files.

**Why it's interesting:** Multi-file builds with modern tooling produce more professional results than single-file HTML. Useful for Claude.ai artifact creation specifically.

### 7. `frontend-design-pro-demo` by claudekit
**Source:** [GitHub](https://github.com/claudekit/frontend-design-pro-demo)  
**What it is:** 11 distinct design aesthetic demos (neumorphism, glassmorphism, brutalism, OLED luxury, etc.) with "Master Prompt" sections.

**Why it's interesting:** Good reference for specific aesthetic directions. Each demo shows the prompting technique that produced it.

---

## 🚫 What's Missing From ALL Skills

After this research, here are the gaps I see — things no available skill properly addresses:

1. **RTL/Hebrew support** — No skill handles bidirectional text, Hebrew typography, or RTL layout patterns
2. **Real device testing** — Skills describe responsive patterns but don't verify on actual viewports
3. **Core Web Vitals / PageSpeed** — Only your own `pagespeed-100` skill addresses performance (and it does it well)
4. **Image/media optimization** — Lazy loading, responsive images, WebP/AVIF, proper `srcset`
5. **Touch gesture patterns** — Swipe, pull-to-refresh, bottom sheets — the patterns that make mobile feel native
6. **Progressive Web App** — Service workers, offline support, install prompts
7. **Real-world mobile UX** — Thumb zones, bottom navigation, sticky headers, safe areas for notch/home indicator

---

## 📋 My Recommendation: The Combo Stack

For your MediaWave work and personal projects, here's what I'd actually recommend:

### Install These (in order of priority):

| Priority | Skill | Why |
|----------|-------|-----|
| 1 | `elite-frontend-ux` | Your foundation — design tokens, accessibility, mobile anti-patterns, conversion |
| 2 | `frontend-design` (Anthropic) | Already installed — creative direction, anti-AI-slop aesthetics |
| 3 | `frontend-designer` (jamesrochabrun) | Component patterns, design system structure, accessibility |
| 4 | Your `pagespeed-100` skill | Performance verification — the thing nobody else covers |

### Consider Building (custom skills):

| Skill Idea | What It Would Cover |
|------------|-------------------|
| `mobile-ux-pro` | Thumb zones, bottom navigation, gesture patterns, safe areas, native-feeling PWA patterns |
| `hebrew-rtl-frontend` | RTL layout, Hebrew typography, bidirectional text handling, RTL-specific Tailwind patterns |
| `responsive-images` | srcset, sizes, picture element, lazy loading, WebP/AVIF, responsive video |

---

## How to Install These Skills

### For Claude.ai (Upload as ZIP):
1. Go to **claude.ai/settings/capabilities** → Skills section
2. Download the SKILL.md file from the GitHub source
3. Upload as a ZIP containing the SKILL.md

### For Claude Code:
```bash
# elite-frontend-ux (manual — it's a Gist)
mkdir -p ~/.claude/skills/elite-frontend-ux
curl -o ~/.claude/skills/elite-frontend-ux/SKILL.md \
  "https://gist.githubusercontent.com/majidmanzarpour/8b95e5e0e78d7eeacd3ee54606c7acc6/raw/SKILL.md"

# Anthropic frontend-design (official plugin)
claude plugin add anthropics/claude-code --skill frontend-design

# frontend-designer (jamesrochabrun)
mkdir -p ~/.claude/skills/frontend-designer
# Download from claude-plugins.dev or GitHub
```

### For Project-level (per-project):
```bash
mkdir -p .claude/skills/elite-frontend-ux
# Copy SKILL.md into the directory
```

---

## Bottom Line

The `elite-frontend-ux` skill is the single best skill available right now for professional mobile-ready websites. But honestly? **The real gap is in mobile-native UX patterns** — the kind of details that make users *feel* like an app was designed by a real studio. That's something you'd need to build as a custom skill, pulling from resources like Apple HIG, Material Design 3, and real-world mobile UX research.

The skills ecosystem is growing fast but it's still mostly focused on desktop-first aesthetics with responsive as an afterthought. Your `pagespeed-100` skill already puts you ahead of most people on performance. Adding `elite-frontend-ux` for design standards and building a custom `mobile-ux-pro` skill would give you a stack that's genuinely better than what 95% of developers are using.
