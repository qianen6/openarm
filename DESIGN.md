# Design System — OpenArm Robotics

## 1. Visual Theme & Atmosphere

OpenArm's website is a dark-canvas, cinematic technology showcase that treats robotic hardware like aerospace engineering — every section is a display stage, every photograph reveals precision. The design philosophy borrows SpaceX's cinematic full-screen drama, NVIDIA's industrial color discipline, and Tesla's radical product-first minimalism.

The page is built on a deep near-black (`#0A0A0F`) with a subtle blue undertone that suggests the interior of a tech lab. Color enters exclusively through two accent signals: Electric Cyan (`#00BFFF`) and Ultraviolet (`#7B61FF`), used as gradient pairs on CTAs and as ambient atmospheric glows — never as surface fills. This dual-accent system creates a "reactor glow" aesthetic: cyan for precision/data, violet for intelligence/AI.

Typography uses Geist for all display headings — a geometric typeface with engineered proportions. Inter handles body text with its wide language support and legibility at small sizes. Geist Mono provides the technical/code layer, used sparingly for labels and tags with positive letter-spacing to create a specification-stencil feel.

**Key Characteristics:**
- Deep lab-black canvas (`#0A0A0F`) with atmospheric gradient glows — the void of a precision workspace
- Dual-accent gradient: Cyan (`#00BFFF`) → Violet (`#7B61FF`) — reactor/intelligence duality
- Geist / Inter / Geist Mono type stack — engineered, readable, technical
- Uppercase + letter-spacing on labels/tags — aerospace stencil aesthetic
- Feature cards with 1px borders (`#2A2A38`) on dark surfaces — precision containment
- AI-generated product renders as hero imagery — full-width, atmospheric
- Neon streak decorations as atmospheric blur — ambient light in a dark lab
- Zero noise in the UI: no patterns, no textures, no unnecessary decoration

## 2. Color Palette & Roles

### Primary
- **Lab Black** (`#0A0A0F`): Page background — deep near-black with blue undertone
- **Section Dark** (`#111118`): Alternate section background — barely visible shift from base
- **Card Surface** (`#1A1A24`): Elevated surface for cards and containers

### Text
- **Primary Text** (`#EEEEF0`): Headlines and primary content — warm near-white
- **Secondary Text** (`#9090A0`): Body text, descriptions — muted with lavender tint

### Accent
- **Electric Cyan** (`#00BFFF`): Primary accent — spec values, tags, icon highlights
- **Ultraviolet** (`#7B61FF`): Secondary accent — gradient terminus, AI-related highlights
- **Accent Gradient**: `linear-gradient(90deg, #00BFFF, #7B61FF)` — CTA buttons, badge borders

### Borders & Dividers
- **Border Subtle** (`#2A2A38`): Card borders, section dividers — barely visible precision lines

### Atmospheric
- **Cyan Glow** (`#00BFFF1A`): Ambient shadow/glow for product frames — 10% opacity
- **Violet Glow** (`#7B61FF10`): Icon backgrounds, subtle atmospheric wash

### Shadows & Depth
- **Product Glow**: `0 20px 80px 0 rgba(0, 191, 255, 0.1)` — ambient cyan glow on hero product frame
- **Card Shadow**: None — depth via 1px borders only

## 3. Typography Rules

### Font Families
- **Display**: `Geist`, system-ui, sans-serif — geometric, engineered
- **Body**: `Inter`, system-ui, sans-serif — humanist, legible
- **Technical**: `Geist Mono`, monospace — specification labels

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display Hero | Geist | 56px | 800 | 1.1 | normal | Center-aligned, max 800px width |
| Section Heading | Geist | 44px | 700 | 1.15 | normal | Product names, CTA titles |
| Section Title | Geist | 40px | 700 | 1.15 | normal | Feature section headings |
| Card Title | Geist | 20px | 600 | 1.3 | normal | Feature card headings |
| Spec Value | Geist | 28px | 700 | 1.2 | normal | Technical spec numbers, accent color |
| Body Large | Inter | 18px | 400 | 1.6 | normal | Hero subtitle text |
| Body | Inter | 16px | 400 | 1.6 | normal | Section descriptions |
| Body Small | Inter | 15px | 400 | 1.6 | normal | Card descriptions |
| Tag/Label | Geist Mono | 13px | 500 | 1.0 | 3px | `UPPERCASE` — section tags, badges |
| Spec Label | Inter | 13px | 400 | 1.4 | normal | Under spec values |
| Nav Link | Inter | 15px | 400 | 1.0 | normal | Navigation menu items |
| Logo | Geist | 22px | 700 | 1.0 | normal | Brand wordmark |
| Footer | Inter | 14px | 400 | 1.5 | normal | Footer links and content |
| Copyright | Inter | 13px | 400 | 1.0 | normal | Bottom bar text |

### Principles
- **Geist Mono for labels**: Uppercase tags ("CAPABILITIES", "FLAGSHIP MODEL") use monospace with 3px letter-spacing — creates aerospace specification stencil voice
- **Weight hierarchy**: 800 for hero → 700 for headings → 600 for cards → 400 for body — clear cascade
- **Accent-colored spec values**: Technical numbers (7 DOF, 20kg) render in Electric Cyan to signal precision data
- **No uppercase on body text**: Only tags/labels use uppercase — body stays natural case

## 4. Component Stylings

### Buttons

**Primary Gradient**
- Background: `linear-gradient(90deg, #00BFFF, #7B61FF)`
- Text: `#FFFFFF`, Inter 16px weight 600
- Padding: 14px 32px
- Radius: 8px
- Border: none
- Hover: brightness increase, subtle shadow glow

**Outline / Ghost**
- Background: `#FFFFFF0A` (white at 4% opacity)
- Text: `#EEEEF0`, Inter 16px weight 500
- Padding: 14px 32px
- Radius: 8px
- Border: `1px solid #2A2A38`
- Hover: border brightens to `#4A4A58`

### Cards (Feature Card)
- Background: `#1A1A24`
- Border: `1px solid #2A2A38`
- Radius: 12px
- Padding: 32px
- Shadow: none
- Icon container: 48x48px, `linear-gradient(180deg, #00BFFF20, #7B61FF10)` background, 8px radius
- Title: Geist 20px weight 600, `#EEEEF0`
- Description: Inter 15px weight 400, `#9090A0`, line-height 1.6

### Navigation
- Background: transparent (inherits page Lab Black)
- Layout: horizontal, space-between, vertically centered
- Padding: 20px 80px
- Logo: bot icon (Lucide, 28px, cyan) + "OpenArm" Geist 22px weight 700
- Links: Inter 15px weight 400, `#9090A0`
- CTA: Primary gradient button

### Badge / Pill
- Background: `#FFFFFF08`
- Border: `1px solid #2A2A38`
- Radius: 100px (full pill)
- Padding: 8px 20px
- Content: 8px cyan dot + Geist Mono 13px label in cyan

### Image Treatment
- Product renders in dark frames with 1px border and subtle cyan ambient glow
- AI-generated images: detailed robotic hardware on dark backgrounds
- Corner radius: 16px (rounded-lg)
- No overlay gradients — images are rendered on dark backgrounds inherently

## 5. Layout Principles

### Spacing System
- Base unit: 8px
- Scale: 8 / 16 / 24 / 32 / 48 / 56 / 64 / 80 / 100 / 120
- Section vertical padding: 80px top/bottom
- Section horizontal padding: 120px left/right
- Card gap: 24px
- Feature rows gap: 24px

### Grid & Container
- Page width: 1440px
- Content area: 1200px (1440 - 240px padding)
- Feature cards: 3-column equal-width with 24px gap
- Product section: 2-column (image left, content right) with 80px gap
- Hero: centered, max-width 800px for text block

### Whitespace Philosophy
- **Sections as stages**: Each section is a distinct "scene" with generous 80px vertical breathing room — similar to SpaceX's viewport-height approach but without strict 100vh
- **Cards create density**: 24px gaps between cards create a technical dashboard feel — close enough to feel systematic, wide enough to breathe
- **Centered hero, distributed features**: The hero section centers all content, while feature and product sections use horizontal distribution — this rhythm creates visual variety

### Border Radius Scale
| Value | Token | Use |
|-------|-------|-----|
| 8px | rounded-sm | Buttons, icon containers, small elements |
| 12px | rounded-md | Feature cards |
| 16px | rounded-lg | Product frames, hero image containers |
| 100px | pill | Badge/status pills |

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow, no border | Text, icons, inline elements |
| Contained (Level 1) | `1px solid #2A2A38` | Cards, containers, nav CTA |
| Atmospheric (Level 2) | `0 20px 80px rgba(0,191,255,0.1)` | Product hero frame — ambient glow |
| Decorative (Level 3) | Blurred rectangles, 30-50px radius | Neon streaks — behind content |

**Shadow Philosophy**: OpenArm uses no traditional drop shadows. Depth is communicated through three strategies: (1) subtle 1px borders for containment, (2) ambient glow effects using accent colors at very low opacity for hero elements, and (3) atmospheric neon streak blurs that create a sense of light sources existing behind the content layer. This creates a "lab environment" where light comes from the technology itself, not from above.

## 7. Do's and Don'ts

### Do
- Use the cyan/violet gradient exclusively for primary CTAs — it's the highest-energy signal
- Apply Geist Mono uppercase with 3px letter-spacing for all section tags
- Keep spec values in Electric Cyan (`#00BFFF`) — data is highlighted, labels are muted
- Use 1px borders (`#2A2A38`) for card containment — sharp, minimal, precise
- Let AI-generated product imagery carry the emotional weight — dark backgrounds, accent lighting
- Maintain the Lab Black → Section Dark rhythm for alternate sections
- Use neon streaks sparingly (3-6 per page) as atmospheric depth cues

### Don't
- Use accent colors as surface fills — cyan/violet are signals, not backgrounds
- Apply traditional box-shadows — depth comes from borders and ambient glows
- Mix more than two accent colors — the system is strictly cyan + violet
- Use rounded-pill on anything except badges — buttons are 8px radius
- Set body text below 14px or above 18px — the comfortable reading band
- Add decorative patterns, textures, or noise to surfaces — the darkness IS the texture
- Center-align more than 3 lines of body text — long centered text is hard to read
- Use letter-spacing on body text — only tags/labels get tracking

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <768px | Single column, 24px horizontal padding, hero 32px, nav hamburger |
| Tablet | 768-1024px | 2-column cards, 48px padding, hero 40px |
| Desktop | 1024-1440px | Full 3-column layout, 80-120px padding |
| Large | >1440px | Content centered, max 1440px width |

### Touch Targets
- Buttons: 14px vertical padding + 32px horizontal = adequate touch targets
- Nav links: 15px text with generous spacing
- Cards: entire card is a tap target on mobile

### Collapsing Strategy
- Feature cards: 3-col → 2-col → 1-col stacked
- Product section: side-by-side → stacked (image above, content below)
- Spec grid: 2-col → 1-col
- Navigation: horizontal → hamburger with slide-out panel
- Hero image: maintains aspect ratio, scales to container width

## 9. Agent Prompt Guide

### Quick Color Reference
- Page background: Lab Black (`#0A0A0F`)
- Section alt bg: Section Dark (`#111118`)
- Card bg: Card Surface (`#1A1A24`)
- Heading text: Primary Text (`#EEEEF0`)
- Body text: Secondary Text (`#9090A0`)
- Primary accent: Electric Cyan (`#00BFFF`)
- Secondary accent: Ultraviolet (`#7B61FF`)
- Borders: Border Subtle (`#2A2A38`)

### Example Component Prompts
- "Create a hero section on Lab Black (#0A0A0F). Pill badge with 1px #2A2A38 border and cyan dot. Headline at 56px Geist weight 800, #EEEEF0, center-aligned, 1.1 line-height. Subtitle at 18px Inter weight 400, #9090A0, center-aligned. Two CTA buttons: primary gradient (cyan→violet) and outline ghost."
- "Design a feature card: #1A1A24 background, 1px solid #2A2A38 border, 12px radius, 32px padding. 48x48 icon container with gradient bg. Title at 20px Geist weight 600, #EEEEF0. Description at 15px Inter, #9090A0, line-height 1.6."
- "Build a product spec: Geist 28px weight 700 in Electric Cyan (#00BFFF) for the value. Inter 13px weight 400 in #9090A0 for the label. Bottom border 1px #2A2A38."
- "Create a section tag: Geist Mono 13px weight 500, uppercase, letter-spacing 3px, color #00BFFF."

### Iteration Guide
1. Background is always Lab Black or Section Dark — never lighter than `#1A1A24`
2. Accent colors are signals: cyan for data/precision, violet for AI/intelligence
3. The gradient (cyan→violet) appears only on primary CTAs — never on surfaces
4. All labels/tags use Geist Mono uppercase with 3px tracking
5. Cards use 1px borders, not shadows — precision over softness
6. Spec values are always Electric Cyan; labels are always Secondary Text
7. Neon streaks are background decoration: 20-50px blur, 20-30% opacity, behind content
8. Maximum 2 CTAs per viewport — don't clutter the conversion path
