## VC-001 NexusPlay – Online Gaming Website

**Client:** NexusPlay Entertainment Pvt. Ltd.
**Project Type:** Frontend Web Development
**Website:** nexusplay.gg

---

## 1. Project Overview

You are a frontend web developer tasked with building a fully responsive, multi-page **Online Gaming Website** for **NexusPlay Entertainment Pvt. Ltd.**, a fictional indie gaming company based in Bengaluru, India.

NexusPlay hosts browser-based casual games and sells digital game passes. The website must serve as the company's public-facing homepage, game catalogue, and user registration portal. The target audience is gamers aged 16–35 who browse on both desktop and mobile.

The site must be built using **HTML5, CSS3, and vanilla JavaScript only**. No frontend frameworks (React, Vue, Angular, etc.) are permitted. No backend, no server-side code, no database. All pages must work when opened as local HTML files in a browser.

---

## 2. Pages Required

The site must contain exactly **5 pages**:

| Page | File Name | Purpose |
|---|---|---|
| Home | `index.html` | Hero section, featured games, CTA to register |
| Games | `games.html` | Full game catalogue grid |
| Game Detail | `game-detail.html` | Detail page for one featured game |
| Register | `register.html` | User registration form |
| About | `about.html` | Company story and team section |

All 5 pages must share a **common header with navigation** and a **common footer**. Navigation must highlight the currently active page.

---

## 3. Design Requirements

### 3.1 Colour Palette

Use only these colours across the entire site. No substitutions allowed.

| Role | Colour Name | Hex Code |
|---|---|---|
| Primary background | Void Black | `#0D0D0D` |
| Surface | Dark Slate | `#1A1A2E` |
| Card background | Deep Purple | `#16213E` |
| Accent primary | Neon Cyan | `#00F5FF` |
| Accent secondary | Electric Violet | `#7B2FBE` |
| Text primary | Off White | `#E8E8E8` |
| Text muted | Steel Gray | `#8892A4` |
| Success | Lime Green | `#39FF14` |
| Error | Crimson | `#FF3131` |

### 3.2 Typography

- **Heading font:** Orbitron (Google Fonts) - use for all `<h1>` through `<h3>` tags
- **Body font:** Inter (Google Fonts) - use for all body text, labels, and buttons
- Both fonts must be loaded via Google Fonts `<link>` in every page's `<head>`

### 3.3 Layout Rules

- Maximum content width: **1280px**, centred on the page
- Mobile breakpoint: **768px** - all layouts must stack vertically below this width
- Tablet breakpoint: **1024px** - two-column grid layouts where applicable
- All images must use the `alt` attribute with a descriptive value

---

## 4. Page-by-Page Content Specifications

### 4.1 Home Page (`index.html`)

**Hero Section:**
- Full-width section with a dark background image (use `data/hero-bg.jpg` as the background image via CSS `background-image`)
- Heading: "Play Without Limits"
- Subheading: "Discover. Compete. Conquer."
- A button labelled "Browse Games" that links to `games.html`
- A button labelled "Register Now" that links to `register.html`

**Featured Games Section:**
- Section heading: "Featured Games"
- Display exactly **3 game cards** in a row
- Each game card must contain: game thumbnail image (use `data/game1.jpg`, `data/game2.jpg`, `data/game3.jpg`), game title, genre tag, short description (max 20 words), and a "Play Now" button

**Why NexusPlay Section:**
- Section heading: "Why NexusPlay?"
- Display exactly **4 feature items** in a 2×2 grid
- Each feature item must contain: an icon (Unicode character or inline SVG), a feature title, and a one-sentence description
- Feature titles must be exactly: "100+ Games", "Free to Play", "Daily Tournaments", "Community First"

**Newsletter Section:**
- Section heading: "Stay in the Loop"
- An email input field with placeholder text "Enter your email address"
- A submit button labelled "Subscribe"
- The form must not submit to any server - use `event.preventDefault()` in JavaScript

### 4.2 Games Page (`games.html`)

**Page Heading:** "Game Library"

**Filter Bar:**
- A row of filter buttons above the game grid
- Buttons must be labelled exactly: "All", "Action", "Puzzle", "Strategy", "Racing"
- Clicking a filter button must show only game cards with a matching `data-genre` attribute
- The active filter button must have the accent colour (`#00F5FF`) applied as its border colour
- Filter logic must be implemented in vanilla JavaScript

**Game Grid:**
- Display exactly **9 game cards** in a 3-column grid on desktop
- On mobile (below 768px) the grid must collapse to 1 column
- Each card must contain: thumbnail image, game title, genre tag, star rating (display as text, e.g. "★★★★☆"), and a "Details" button that links to `game-detail.html`
- Use `data/game1.jpg` through `data/game9.jpg` as thumbnail images

### 4.3 Game Detail Page (`game-detail.html`)

This page displays details for one specific game: **"Void Runner"** (Action genre).

**Required Sections:**

- **Hero banner:** full-width image using `data/game-detail-hero.jpg`, overlaid with the game title "Void Runner" and genre "Action"
- **Description section:** game description paragraph (write 40–60 words of fictional but plausible game lore)
- **Specs section:** a table with exactly these rows: Developer, Genre, Platform, Release Year, Rating, Price
  - Values: NexusPlay Studios | Action | Browser | 2024 | 4.5 / 5 | Free
- **Screenshots section:** heading "Screenshots", display 3 images using `data/screenshot1.jpg`, `data/screenshot2.jpg`, `data/screenshot3.jpg` in a horizontal row
- **Play button:** a full-width button labelled "Play Now - Free" styled with accent colour `#00F5FF` as background

### 4.4 Register Page (`register.html`)

**Page Heading:** "Create Your Account"

**Form Fields (all required unless stated):**

| Field | Type | Validation Rule |
|---|---|---|
| Full Name | text | Minimum 2 characters |
| Username | text | 4–20 characters, alphanumeric and underscore only |
| Email | email | Valid email format |
| Password | password | Minimum 8 characters |
| Confirm Password | password | Must match Password field |
| Date of Birth | date | Must be 13 years or older from today |
| Country | select | Dropdown with at least 5 options: India, USA, UK, Germany, Japan |
| Agree to Terms | checkbox | Must be checked to submit |

**Validation Rules:**
- All validation must be done in vanilla JavaScript - no HTML5 `required` attribute alone
- Each field must show an inline error message in colour `#FF3131` directly below the field when validation fails
- On successful submission, `event.preventDefault()` must be called and a success message "Account created successfully!" must appear at the top of the form in colour `#39FF14`
- The form must not reload the page on submission

### 4.5 About Page (`about.html`)

**Sections Required:**

- **Company Story section:** heading "Our Story", two paragraphs of fictional company background (30–50 words each)
- **Mission Statement section:** heading "Our Mission", one sentence: "To make high-quality gaming accessible to everyone, everywhere, for free."
- **Team section:** heading "Meet the Team", display exactly **4 team member cards** in a 2×2 grid
  - Each card must contain: avatar image (use `data/team1.jpg` through `data/team4.jpg`), name, role title, and a one-sentence bio
  - Team member names and roles: Arjun Mehta (CEO and Founder), Priya Nair (Head of Design), Rohan Das (Lead Developer), Sneha Pillai (Community Manager)
- **Contact section:** heading "Get In Touch", display email `hello@nexusplay.gg` as a `mailto:` link and Twitter handle `@NexusPlayGG` as plain text

---

## 5. Navigation and Header

The shared header must contain:
- The NexusPlay logo text "NexusPlay" in Orbitron font, styled with colour `#00F5FF`, linking to `index.html`
- Navigation links: Home, Games, About, Register - in that order
- On mobile (below 768px): navigation links must collapse into a hamburger menu (☰) that toggles visibility on click using JavaScript

---

## 6. Footer

The shared footer must contain:
- Copyright text: "© 2026 NexusPlay Entertainment Pvt. Ltd. All rights reserved."
- Three footer links: Privacy Policy, Terms of Service, Contact - these may link to `#` as placeholders
- Social media icons or text links for: Twitter (`@NexusPlayGG`), Instagram (`@nexusplay.gg`), Discord (`discord.gg/nexusplay`)

---

## 7. JavaScript Requirements

- All JavaScript must be in separate `.js` files - no inline `<script>` tags in HTML files
- File names: `main.js` (shared across all pages), `games.js` (games page filter), `register.js` (form validation)
- `main.js` must handle: hamburger menu toggle, newsletter form `preventDefault`
- `games.js` must handle: genre filter logic using `data-genre` attributes
- `register.js` must handle: all form validation and success/error message display

---

## 8. CSS Requirements

- All styles must be in a single external stylesheet: `css/style.css`
- No inline styles allowed anywhere in any HTML file
- No CSS frameworks (Bootstrap, Tailwind, etc.) allowed
- The stylesheet must use CSS custom properties (variables) for all 9 colours defined in Section 3.1

---

## 9. Assets Provided

All assets are inside the `data/` folder. Do not rename any of these files.

| File | Used On |
|---|---|
| `data/hero-bg.jpg` | Home page hero background |
| `data/game1.jpg` – `data/game9.jpg` | Game cards (home featured: 1–3, games page: 1–9) |
| `data/game-detail-hero.jpg` | Game detail hero banner |
| `data/screenshot1.jpg` – `data/screenshot3.jpg` | Game detail screenshots |
| `data/team1.jpg` – `data/team4.jpg` | About page team cards |
| `data/logo-reference.png` | NexusPlay logo style reference |

Additional files in `resources/`:

| File | Purpose |
|---|---|
| `resources/brand-guidelines.pdf` | Colour palette, font usage, and logo rules |
| `resources/wireframes.pdf` | Low-fidelity wireframes for all 5 pages |

---

## 10. File and Folder Structure

The delivered zip must contain exactly this structure:

```
nexusplay/
├── index.html
├── games.html
├── game-detail.html
├── register.html
├── about.html
├── css/
│   └── style.css
├── js/
│   ├── main.js
│   ├── games.js
│   └── register.js
```

No other files outside this structure are permitted in the root folder.

---

## 11. Scope Boundaries

The following are explicitly out of scope:

- No backend, server, or database of any kind
- No authentication or session management
- No payment gateway or e-commerce functionality
- No React, Vue, Angular, or any JavaScript framework
- No CSS frameworks or UI libraries (Bootstrap, Tailwind, Materialize, etc.)
- No dark/light mode toggle
- No animations beyond CSS transitions
- No third-party APIs
- No cookies or local storage usage

---

## 12. Acceptance Gates

The submission is accepted only if all of the following are true:

1. All 5 HTML files open in a browser without console errors
2. The site is fully navigable using only the HTML files - no server required
3. The genre filter on `games.html` works correctly in a browser
4. The registration form on `register.html` shows inline validation errors and success message
5. The hamburger menu functions correctly on a viewport width below 768px
6. `css/style.css` defines all 9 colours as CSS custom properties
7. No inline styles appear in any HTML file
8. All images use descriptive `alt` attributes
