# Frontend-Super Skill: Upgrade Plan

> **Purpose**: Close the 4 remaining gaps between "files exist" and "production-ready."
> **Created**: 2026-02-05
> **Skill Location**: `C:\Users\User\.claude\skills\frontend-super\` (32 files, ~5,500 lines)
> **Status**: Structurally complete. Needs validation testing and integration verification.

---

## Current State

The `frontend-super` skill has been fully built:
- **30 files** listed in manifest.json, all exist and contain complete content
- **13 slash commands** (design-intake, evaluate-design, progressive-refine, extract-reference, audit, critique, polish, bolder, rtl-validate, new-component, fix-and-verify, responsive-check, perf-audit)
- **10 reference files** (typography-system, spacing-system, color-system, motion-system, rtl-hebrew, anti-patterns, evaluation-criteria, visual-feedback, framework-tips, testing-verification)
- **3 GSD integration files** (frontend-domain-profile, task-templates, verify-checklist)
- **3 templates** (claude-md-frontend, aesthetics-block, design-tokens-template)
- **Smart intake flow** (`/design-intake`) with Hebrew AskUserQuestion, visual tool auto-detection, answer-to-configuration mapping

### What Has NOT Been Done

1. No command has been executed on a real component
2. GSD integration needs verification (may already be registered)
3. Visual tool auto-detection (Playwright MCP) never tested on Windows
4. Reference file content (code examples, font recommendations) not manually verified

---

## Gap 1: Real-World Command Testing

### Problem
Every command was written as instructions for Claude to follow, but none were actually executed. We don't know if Claude will:
- Follow the `/evaluate-design` rubric and output valid JSON
- Execute `/progressive-refine` stages sequentially (not skip ahead)
- Generate a proper `<frontend_aesthetics>` block from `/design-intake`
- Produce actionable critique from `/critique` (not generic praise)

### Test Plan

**Test Project**: `G:\Web-Dev\MediaWaveIsrael` (React + Vite + Tailwind + Framer Motion, Hebrew RTL)

This project already has components in `src/components/sections/` — use existing code as test targets.

#### Test 1: `/design-intake` (the main entry point)

**Steps**:
1. In the MediaWaveIsrael project, run `/design-intake`
2. Verify: 4 Hebrew questions appear via AskUserQuestion simultaneously
3. Answer: "בנייה חדשה", "להיות נועז", "מקצועי (70+)", "עברית RTL"
4. Verify: Follow-up question appears ("מה אתה בונה?")
5. Answer: "הירו/לנדינג"
6. Verify: Configuration summary appears in Hebrew with correct mapping:
   - References: typography-system, spacing-system, motion-system, rtl-hebrew
   - Command sequence starts with `/new-component`
   - Quality threshold: 70, max 2 iterations

**Success Criteria**:
- All questions in Hebrew (not English)
- AskUserQuestion tool used correctly (max 4 questions, max 4 options, headers < 12 chars)
- Answer mapping produces correct reference files
- Execution plan matches the mapping table in design-intake.md lines 120-138

**If it fails**: Note which step failed and why. Common issues:
- Claude might not use AskUserQuestion (might just ask in chat) — fix by strengthening the instruction
- Hebrew headers might exceed 12 chars — fix by shortening
- Mapping might load wrong references — fix the mapping table

#### Test 2: `/evaluate-design` (structured scoring)

**Steps**:
1. Point at an existing component: `/evaluate-design src/components/sections/Hero.tsx` (or whichever section exists)
2. Verify: Claude reads `references/evaluation-criteria.md`
3. Verify: Claude reads the component code
4. Verify: Output is valid JSON matching this schema:
   ```json
   {
     "overall_score": <number 0-100>,
     "categories": {
       "typography": { "score": <number>, "issues": [<strings>] },
       "color": { "score": <number>, "issues": [<strings>] },
       "spacing": { "score": <number>, "issues": [<strings>] },
       "layout": { "score": <number>, "issues": [<strings>] },
       "motion": { "score": <number>, "issues": [<strings>] },
       "accessibility": { "score": <number>, "issues": [<strings>] }
     },
     "verdict": "PASS" | "REFINE" | "REDESIGN",
     "priority_fixes": [<3 strings>]
   }
   ```
5. Verify: Scores are realistic (not all 50, not all 100)
6. Verify: Issues reference specific code (not vague "improve typography")
7. Verify: priority_fixes are actionable with file:line references

**Success Criteria**:
- Valid JSON output (parseable)
- 6 categories scored independently
- Issues are specific to the actual code reviewed
- Verdict matches overall_score threshold (>=70 PASS, 40-69 REFINE, <40 REDESIGN)
- priority_fixes mention specific Tailwind classes, font names, or spacing values

**If it fails**: Common issues:
- Claude might output prose instead of JSON — strengthen "Output structured JSON" instruction in evaluate-design.md
- Scores might be inflated (everything 80+) — add calibration examples to evaluation-criteria.md
- Issues might be generic — add "reference specific CSS classes and line numbers" requirement

#### Test 3: `/progressive-refine` (staged pipeline)

**Steps**:
1. Run `/progressive-refine src/components/sections/Hero.tsx`
2. Verify: Claude reads evaluation-criteria.md first
3. Verify: Stage 1 (LAYOUT) executes — Claude reads spacing-system.md, makes layout changes
4. Verify: Claude evaluates layout score before moving to Stage 2
5. Verify: If layout score < 70, Claude iterates on layout (doesn't skip to typography)
6. Verify: Stage 2 (TYPOGRAPHY) loads typography-system.md
7. Continue through all 5 stages or until max 3 iterations

**Success Criteria**:
- Stages execute IN ORDER (Layout → Typography → Color → Spacing → Motion)
- Each stage loads the correct reference file
- Score evaluation happens between stages
- Claude doesn't skip ahead if score < 70
- Maximum 3 full iterations respected

**If it fails**: Common issues:
- Claude might do all 5 stages in one pass (ignoring stage gates) — strengthen "Do NOT advance" instruction
- Claude might not evaluate between stages — add explicit "Run /evaluate-design after each stage"
- Reference file might not get loaded — check that file paths are correct (absolute vs relative)

#### Test 4: `/critique` (read-only analysis)

**Steps**:
1. Run `/critique src/components/sections/Hero.tsx`
2. Verify: Claude does NOT make any code changes
3. Verify: 7 criteria scored 1-10 each
4. Verify: Critique is honest (not all 8+)
5. Verify: Exactly 3 priority improvements listed
6. Verify: Improvements reference specific code lines

**Success Criteria**:
- Zero file edits (critique is read-only)
- Harsh but constructive feedback
- Specific code references (not "improve the design")

#### Test 5: `/rtl-validate` (Hebrew compliance)

**Steps**:
1. Run `/rtl-validate src/` (entire src directory)
2. Verify: Claude searches for physical CSS properties (margin-left, padding-right, text-align: left, etc.)
3. Verify: Claude checks for letter-spacing on Hebrew text
4. Verify: Claude checks for font-style: italic on Hebrew
5. Verify: Report includes file:line references
6. Verify: Severity levels used (CRITICAL/WARNING/INFO)

**Success Criteria**:
- Finds real violations (MediaWaveIsrael likely has some)
- Reports with file:line format
- No false positives on LTR-only elements
- Correctly identifies physical CSS that should be logical

### How to Execute Tests

Open a **new Claude Code session** in the MediaWaveIsrael project directory. For each test:

```
1. Tell Claude: "Use the frontend-super skill. Run /[command] [args]"
2. Observe the output
3. Record: Did it follow the command spec? What went wrong?
4. If issues found: Note the exact failure and which file needs fixing
```

After all tests, create a `TESTING-RESULTS.md` in the skill directory with:
- Test name, pass/fail, specific observations
- List of command files that need fixes
- List of reference files that need fixes

---

## Gap 2: GSD Integration Verification

### Current Status (Likely Already Done)

Evidence suggests GSD registration was completed in a previous session:
- `C:\Users\User\.claude\skills\gsd-orchestration\references\DOMAIN-INTEGRATION.md` already contains a **Frontend Domain Profile** section (lines 293-506) with:
  - Detection keywords (React, Vite, Tailwind, Framer Motion, CSS, responsive, Hebrew/RTL, animation — 26 keywords)
  - Skill System Reference pointing to `frontend-super/SKILL.md`
  - 11 commands listed
  - 5 Frontend Discuss Questions
  - Sub-Skill Routing table (9 rows mapping phases to references)
  - 3 Frontend Task Templates (XML format)
  - 12-item Frontend Verification Checklist
  - 5-Step Workflow to GSD Phase Mapping
- `C:\Users\User\.claude\skills\gsd-orchestration\SKILL.md` Integrations section (lines 443-462) lists Frontend as a supported domain alongside ML/DL

### Verification Steps

1. **Confirm GSD detects frontend keywords**:
   - Open a project with React/Vite/Tailwind in tech stack
   - Run `gsd discuss`
   - Verify: Frontend domain is detected and frontend-specific questions appear

2. **Confirm sub-skill routing works**:
   - During `gsd plan`, check that tasks reference `<domain-skill>` tags pointing to frontend-super references
   - During `gsd execute`, check that the correct reference files are loaded per task

3. **Confirm verification checklist appends**:
   - Run `gsd verify`
   - Check that frontend-specific checks appear (visual score, responsive, typography, spacing, color, motion, accessibility, RTL, performance)

### If Registration Is Missing

If the DOMAIN-INTEGRATION.md does NOT have the Frontend section, add it following the exact ML/DL pattern (lines 60-290). The content already exists in `C:\Users\User\.claude\skills\frontend-super\gsd-integration\frontend-domain-profile.md` — copy and adapt it to match the DOMAIN-INTEGRATION.md format.

Key differences from the standalone file:
- DOMAIN-INTEGRATION.md uses `### Skill System Reference` section listing root skill + commands
- Task templates must follow the exact XML format from `XML-TEMPLATES.md`
- Verification checklist uses `[check]` markers

### File References

| File | Purpose | Location |
|------|---------|----------|
| GSD DOMAIN-INTEGRATION.md | Where frontend profile should be registered | `C:\Users\User\.claude\skills\gsd-orchestration\references\DOMAIN-INTEGRATION.md` |
| GSD SKILL.md | Where integrations are listed | `C:\Users\User\.claude\skills\gsd-orchestration\SKILL.md` |
| Frontend domain profile (standalone) | Source content for GSD registration | `C:\Users\User\.claude\skills\frontend-super\gsd-integration\frontend-domain-profile.md` |
| Frontend task templates | XML templates for PLAN-X.md | `C:\Users\User\.claude\skills\frontend-super\gsd-integration\task-templates.md` |
| Frontend verify checklist | Verification items | `C:\Users\User\.claude\skills\frontend-super\gsd-integration\verify-checklist.md` |

---

## Gap 3: Visual Tool Auto-Detection Testing

### Problem

The `/design-intake` command (lines 75-110) instructs Claude to auto-detect Playwright MCP → Chrome → Screenshot Paste. This has never been tested.

### Test A: Playwright MCP Installation

**Steps**:
1. Install Playwright MCP on Windows:
   ```powershell
   claude mcp add playwright -- cmd /c npx -y @playwright/mcp@latest
   ```
2. Verify installation: `claude mcp list` should show `playwright` server
3. Restart Claude Code
4. In a session, verify Playwright tools are available: `/mcp` should show playwright with its tools
5. Test navigation: Ask Claude to "Use Playwright MCP to navigate to https://godly.website and take a screenshot"
6. Verify: A browser window opens (or runs headless), screenshot is captured, Claude can see the visual output

**Known Issues on Windows**:
- `npx` requires `cmd /c` wrapper on Windows (already in the install command)
- First run auto-downloads browser binaries (Chromium) — may take time
- Recent Playwright MCP versions (post @playwright/mcp@1.x) have known issues with tool registration ([GitHub issue #1359](https://github.com/microsoft/playwright-mcp/issues/1359))
- If `browser_navigate` doesn't appear in tools, try pinning version: `@playwright/mcp@0.0.20`

**If it fails**: Try alternative installation approaches:
```powershell
# Option 1: Pin to known working version
claude mcp add playwright -- cmd /c npx -y @playwright/mcp@0.0.20

# Option 2: Add via settings JSON
# In C:\Users\User\.claude.json, add:
{
  "mcpServers": {
    "playwright": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@playwright/mcp@latest"]
    }
  }
}

# Option 3: Use headless mode
claude mcp add playwright -- cmd /c npx -y @playwright/mcp@latest --headless
```

### Test B: Auto-Detection Flow

**Steps**:
1. With Playwright MCP installed, run `/design-intake`
2. Answer questions, select "יש URL/Figma" for reference
3. Provide a URL (e.g., https://godly.website)
4. Verify: Claude says "מזהה Playwright MCP — אנווט לאתר ואצלם אוטומטית ב-3 רזולוציות"
5. Verify: Claude navigates to URL and takes screenshots at 3 viewports
6. Verify: Claude analyzes the screenshots visually and generates `<frontend_aesthetics>` block

**Steps (without Playwright)**:
1. Remove Playwright MCP: `claude mcp remove playwright`
2. Run `/design-intake` again
3. Answer same questions with "יש URL/Figma"
4. Verify: Claude falls back to screenshot paste
5. Verify: Claude says "אין לי כלי ניווט ויזואלי מותקן כרגע" and asks for Win+Shift+S screenshot
6. Verify: Claude suggests Playwright MCP setup for next time

### Test C: Chrome Integration (optional)

**Steps**:
1. Install "Claude in Chrome" extension from Chrome Web Store
2. Run `claude --chrome` or use `/chrome` in session
3. Run `/design-intake` with "יש URL/Figma"
4. Verify: If Playwright not installed but Chrome is connected, Claude uses Chrome (Priority 2)

### Files to Update Based on Results

| Issue Found | File to Fix | What to Change |
|-------------|-------------|----------------|
| Playwright tools not detected | `commands/design-intake.md` lines 79-80 | Change detection method (try tool name format) |
| Wrong tool names | `references/visual-feedback.md` lines 89-93 | Update tool names to match actual Playwright MCP tools |
| `cmd /c` fails | `references/visual-feedback.md` lines 57-87 | Update installation commands |
| Screenshots not returned | `commands/design-intake.md` lines 82-89 | Adjust screenshot workflow |
| Auto-detection skips to fallback | `commands/design-intake.md` lines 77 | Strengthen detection instructions |

---

## Gap 4: Reference File Content Verification

### Problem

10 reference files were written by subagent tasks in a previous session. The file structure audit confirmed they're complete (correct sections, correct line counts, no TODOs), but content accuracy was not verified.

### Verification Approach

For each reference file, verify:
1. **Code examples compile/work** — Do the CSS/TSX snippets have syntax errors?
2. **Font recommendations are real** — Do the listed fonts exist on Google Fonts or the specified foundries?
3. **Tailwind classes are valid** — Are the used Tailwind classes real (not made up)?
4. **Numbers are correct** — Are spacing values, contrast ratios, timing values accurate?
5. **Links/references are valid** — Do cited tools/libraries exist?

### Priority Order (highest risk first)

#### 1. `references/typography-system.md` (386 lines) — HIGH RISK

**Why high risk**: Font names are easy to hallucinate. If a recommended font doesn't exist, the entire recommendation is useless.

**Verify**:
- [ ] All 9 display fonts exist: Playfair Display, Clash Display, Cabinet Grotesk, Bricolage Grotesque, Space Mono, JetBrains Mono, DM Serif Display, Fraunces, Syne
- [ ] All 5 body fonts exist: Satoshi, General Sans, Switzer, Plus Jakarta Sans, Source Serif 4
- [ ] All Hebrew display fonts exist: Noa Shalev, Frank Ruhl Libre, Alef
- [ ] All Hebrew body fonts exist: Heebo, Rubik, Assistant, Yarden
- [ ] CSS `clamp()` examples produce reasonable sizes
- [ ] Weight ranges listed are valid for each font (e.g., Playfair Display actually has weight 400-900)
- [ ] Modular scale ratios are mathematically correct (Perfect Fourth = 1.333, Golden Ratio = 1.618)
- [ ] Font pairing rules make typographic sense

**How to verify fonts**:
- Google Fonts: search at https://fonts.google.com
- Clash Display, Cabinet Grotesk, Satoshi, General Sans, Switzer: check https://www.fontshare.com
- Noa Shalev: this is a custom Israeli font — verify it exists (AlefAlefAlef foundry or similar)
- Yarden: check if this is a real Hebrew font (may be from Fontef or similar Israeli foundry)

#### 2. `references/motion-system.md` (512 lines) — MEDIUM RISK

**Why medium risk**: Framer Motion API is well-documented, but spring physics values and pattern combinations could be wrong.

**Verify**:
- [ ] `motion.div` props are correct (initial, animate, exit, transition)
- [ ] `AnimatePresence` usage pattern is correct
- [ ] Spring physics values are sensible (stiffness 300-500, damping 20-30)
- [ ] `useInView` API matches current Framer Motion (v11+)
- [ ] `staggerChildren` and `delayChildren` are used correctly in variants
- [ ] `layoutId` usage is correct for shared layout animations
- [ ] `whileHover` and `whileTap` patterns are valid
- [ ] `useReducedMotion` hook exists in Framer Motion
- [ ] Timing values match guidelines (max 0.6s UI, 1.2s decorative)
- [ ] Referenced libraries exist: Magic UI, Aceternity UI, Cult UI

**How to verify**: Check against https://www.framer.com/motion/ API docs

#### 3. `references/color-system.md` (281 lines) — MEDIUM RISK

**Verify**:
- [ ] OKLCH syntax is correct: `oklch(65% 0.25 30)` format
- [ ] 60/30/10 rule is accurately described
- [ ] WCAG AA contrast ratios are correct (4.5:1 body text, 3:1 large text)
- [ ] CSS custom property patterns are valid
- [ ] Tailwind color configuration is valid for Tailwind v3/v4

#### 4. `references/spacing-system.md` (335 lines) — LOW RISK

**Verify**:
- [ ] 8pt grid values are correct (4, 8, 12, 16, 24, 32, 48, 64, 96, 128)
- [ ] Named concepts (inset, stack, inline) match EightShapes terminology
- [ ] Gestalt proximity principle is correctly stated
- [ ] CSS custom properties use correct rem values (8px = 0.5rem, etc.)

#### 5. `references/rtl-hebrew.md` (288 lines) — LOW RISK

**Verify**:
- [ ] CSS logical property mappings are complete and correct
- [ ] `dir="rtl"` and `lang="he"` usage is correct
- [ ] Hebrew typography rules are accurate (no letter-spacing, no italics, line-height 1.7-1.8)
- [ ] Directional icons guidance is correct (flip arrows/chevrons, don't flip media controls)
- [ ] Tailwind `rtl:` prefix usage is valid

#### 6. Other references — LOW RISK

- `anti-patterns.md` (257 lines) — Mostly subjective guidance, low hallucination risk
- `evaluation-criteria.md` (210 lines) — Scoring rubric is self-defined, consistency matters more than external accuracy
- `visual-feedback.md` (208 lines) — Already verified against official Claude Code docs
- `framework-tips.md` (321 lines) — Framework patterns should be spot-checked against current docs
- `testing-verification.md` (344 lines) — Testing workflows are mostly procedural

### Verification Process

For each file:
1. Read the file
2. Web search to verify key claims (font names, API names, CSS syntax)
3. If errors found: fix in place and note the correction
4. If content is correct but could be clearer: leave it (avoid unnecessary edits)

Output a `VERIFICATION-LOG.md` with:
```markdown
## [filename]
- [x] Claim verified: [what was checked]
- [!] Issue found: [what was wrong] → Fixed: [what was changed]
- [x] Code example verified: [which example]
```

---

## Execution Order

### Phase A: Quick Wins (do first)

1. **Verify GSD registration** (Gap 2) — Read DOMAIN-INTEGRATION.md, confirm Frontend section exists. If yes, mark as done. If no, add it.

2. **Install & test Playwright MCP** (Gap 3, Test A) — One command, quick feedback on whether auto-detection will work.

### Phase B: Content Verification (do second)

3. **Verify typography-system.md fonts** (Gap 4, priority 1) — Web search for each font name
4. **Verify motion-system.md patterns** (Gap 4, priority 2) — Check against Framer Motion docs
5. **Spot-check other references** (Gap 4, priorities 3-6) — Quick pass on high-risk claims

### Phase C: Command Testing (do third, requires working project)

6. **Test `/design-intake`** (Gap 1, Test 1) — Full intake flow
7. **Test `/evaluate-design`** (Gap 1, Test 2) — JSON scoring output
8. **Test `/progressive-refine`** (Gap 1, Test 3) — Staged pipeline
9. **Test `/critique`** (Gap 1, Test 4) — Read-only analysis
10. **Test `/rtl-validate`** (Gap 1, Test 5) — Hebrew compliance

### Phase D: Fixes & Polish

11. **Fix any command issues** found in Phase C
12. **Fix any reference issues** found in Phase B
13. **Update MEMORY.md** with learnings from testing
14. **Final `/evaluate-design` run** to confirm the skill works end-to-end

---

## Key File Paths Reference

### Frontend-Super Skill (the skill being upgraded)
```
C:\Users\User\.claude\skills\frontend-super\
├── SKILL.md                              # Main router (~261 lines)
├── manifest.json                         # Skill metadata (89 lines)
├── MEMORY.md                             # Cross-session learnings (20 lines)
├── UPGRADE-PLAN.md                       # THIS FILE
│
├── references\
│   ├── typography-system.md              # 386 lines — VERIFY FONTS
│   ├── spacing-system.md                 # 335 lines
│   ├── color-system.md                   # 281 lines — VERIFY OKLCH
│   ├── motion-system.md                  # 512 lines — VERIFY FRAMER MOTION API
│   ├── rtl-hebrew.md                     # 288 lines
│   ├── anti-patterns.md                  # 257 lines
│   ├── evaluation-criteria.md            # 210 lines — JSON SCHEMA FOR SCORING
│   ├── visual-feedback.md                # 208 lines
│   ├── framework-tips.md                 # 321 lines
│   └── testing-verification.md           # 344 lines
│
├── commands\
│   ├── design-intake.md                  # 222 lines — SMART INTAKE (Hebrew)
│   ├── evaluate-design.md                # 50 lines — JSON SCORING
│   ├── progressive-refine.md             # 82 lines — 5-STAGE PIPELINE
│   ├── extract-reference.md              # 60 lines
│   ├── audit.md                          # 87 lines
│   ├── critique.md                       # 70 lines — READ-ONLY
│   ├── polish.md                         # 68 lines
│   ├── bolder.md                         # 69 lines
│   ├── rtl-validate.md                   # 75 lines — RTL COMPLIANCE
│   ├── new-component.md                  # 60 lines
│   ├── fix-and-verify.md                 # 43 lines
│   ├── responsive-check.md              # 61 lines
│   └── perf-audit.md                     # 67 lines
│
├── gsd-integration\
│   ├── frontend-domain-profile.md        # 139 lines
│   ├── task-templates.md                 # 222 lines
│   └── verify-checklist.md               # 106 lines
│
└── templates\
    ├── claude-md-frontend.md             # 86 lines
    ├── aesthetics-block.md               # 46 lines
    └── design-tokens-template.md         # 121 lines
```

### GSD Orchestration (integration target)
```
C:\Users\User\.claude\skills\gsd-orchestration\
├── SKILL.md                              # Lines 443-462: Integrations section
├── manifest.json                         # Files list (does NOT include DOMAIN-INTEGRATION.md — loaded on demand)
└── references\
    ├── DOMAIN-INTEGRATION.md             # Lines 293-506: Frontend Domain Profile
    ├── XML-TEMPLATES.md                  # Format reference for task templates
    └── CONTEXT-ENGINEERING.md            # Context budget rules
```

### Test Project
```
G:\Web-Dev\MediaWaveIsrael\
├── CLAUDE.md                             # Project instructions (references frontend-design skill)
├── CONTENT.md                            # Hebrew text content (DO NOT MODIFY)
├── src\
│   ├── components\sections\              # Test targets for /evaluate-design, /critique, /rtl-validate
│   ├── fonts\                            # Noa Shalev, Yarden custom fonts
│   └── styles\                           # Global styles
└── package.json                          # React 18, Vite, Tailwind, Framer Motion, TypeScript
```

---

## Success Criteria

The skill is production-ready when ALL of these are true:

- [ ] `/design-intake` produces Hebrew questions via AskUserQuestion and maps answers to correct references
- [ ] `/evaluate-design` outputs valid JSON with realistic, specific scores
- [ ] `/progressive-refine` executes stages in order with score gates
- [ ] `/critique` produces honest, specific feedback without making changes
- [ ] `/rtl-validate` finds real violations in Hebrew project code
- [ ] Playwright MCP installs and works on Windows (or fallback to screenshot paste works correctly)
- [ ] GSD detects frontend keywords and routes to frontend-super during `gsd discuss`
- [ ] All font names in typography-system.md are verified as real fonts
- [ ] All Framer Motion patterns in motion-system.md match current API
- [ ] All CSS/OKLCH examples in color-system.md are syntactically valid
