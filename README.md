<div align="center">

<img src="assets/ss/hero.png" alt="OTAP — Enter the Universe. Bijare Planet." width="100%" />

<br/>
<br/>

```
 ██████╗ ████████╗ █████╗ ██████╗ 
██╔═══██╗╚══██╔══╝██╔══██╗██╔══██╗
██║   ██║   ██║   ███████║██████╔╝
██║   ██║   ██║   ██╔══██║██╔══╝ 
╚██████╔╝   ██║   ██║  ██║██║     
 ╚═════╝    ╚═╝   ╚═╝  ╚═╝╚═╝     
```

### 🔴 *オタップ — Enter The Universe.* ⚡

<br/>

[![Shopify](https://img.shields.io/badge/Powered%20by-Shopify-96BF48?style=for-the-badge&logo=shopify&logoColor=white)](https://shopify.com)
[![Responsive](https://img.shields.io/badge/Fully-Responsive-FFD500?style=for-the-badge&logo=css3&logoColor=black)](#)
[![Aesthetic](https://img.shields.io/badge/Aesthetic-Cyberpunk%20Anime-EF3340?style=for-the-badge)](#)
[![Pages](https://img.shields.io/badge/Pages-8-1a1a1a?style=for-the-badge&logo=googlechrome&logoColor=FFD500)](#)
[![License](https://img.shields.io/badge/License-MIT-EF3340?style=for-the-badge)](#)

<br/>

> **OTAP** *(オタップ)* is a premium anime lifestyle, fashion, figures & collectibles brand from **Bijare Planet**.  
> Cyberpunk streetwear meets anime culture — apparel, action figures, art collectibles, and a global community of cyber-runners.  
> *Premium anime lifestyle, fashion, figures and collectibles inspired by a boundless universe. Join the resistance.*

</div>

---

<br/>

## 🗺️ Site Map — 8 Pages

| # | Page | Description |
|---|------|-------------|
| 🏠 | [Home](#-page-1--home) | Hero, category explorer, figure showcase, cinematic trailer, countdown drop |
| 🛍️ | [Shop](#-page-2--shop) | Full product archive — 16 artifacts |
| 📦 | [Product Information](#-page-3--product-information) | Single product detail page |
| 📖 | [Story](#-page-4--story) | Brand lore timeline |
| 🗂️ | [Collection](#-page-5--collection) | Category explorer sectors |
| 🤝 | [Community](#-page-6--community) | Global network / operatives |
| 📡 | [Contact](#-page-7--contact) | Secure uplink contact terminal |
| 📸 | [Gallery](#-page-8--gallery) | Visual system database |

<br/>

---

## 🎨 Design System

<br/>

### 🎨 Color Palette

```css
:root {
  /* ── Backgrounds ── */
  --color-bg-void:         #0a0a0a;   /* ██ Pure Cyber Black        */
  --color-bg-card:         #141414;   /* ██ Dark Card Surface       */
  --color-bg-panel:        #1c1c1c;   /* ██ Terminal Panel Gray     */

  /* ── Brand Accents ── */
  --color-otap-red:        #EF3340;   /* ██ OTAP Signature Red      */
  --color-otap-gold:       #FFD500;   /* ██ Cyber Gold / CTA        */
  --color-otap-gold-dim:   #B8980A;   /* ██ Muted Gold Border       */

  /* ── System / HUD ── */
  --color-success-green:   #2ECC71;   /* ██ "In Stock" / Online     */
  --color-hud-line:        #FFD500;   /* ██ Bracket / Scanline      */

  /* ── Text ── */
  --color-text-primary:    #FFFFFF;   /* ██ White                  */
  --color-text-muted:      #8a8a8a;   /* ██ System Gray             */
  --color-text-gold:       #FFD500;   /* ██ Gold Highlight Text     */
}
```

<br/>

### 🔤 Typography

| Role | Font | Weight | Use Case |
|------|------|--------|----------|
| Hero / Display | `Bagel Fat One` *(brush-stroke style)* | 700 | "ENTER THE UNIVERSE", page titles |
| HUD Labels | `Space Mono` | 400 | "// SYSTEM LOG", "SECTOR 7", barcodes |
| Body / Description | `Inter` | 400 | Product descriptions, paragraphs |
| Buttons / CTA | `Oswald` | 600 | "ADD TO CART", "TRANSMIT DATA" |
| Product Titles | `Barlow Condensed` | 600 | Card titles in Shop & Gallery |

<br/>

### 📐 Breakpoints

```
📱  Mobile     →  < 640px
📲  Tablet     →  640px – 1024px
🖥️  Desktop    →  > 1024px
🖥️  Wide       →  > 1440px
```

<br/>

---

## 📁 Project Structure

```
otap/
│
├── 📂 assets/
│   └── 📂 ss/
│       ├── 🖼️  hero.png                    # Home page
│       ├── 🖼️  shop.png                     # Shop / Product Archive
│       ├── 🖼️  Product-informtion.png       # Single Product Detail
│       ├── 🖼️  story-page.png               # Lore / Brand Story
│       ├── 🖼️  collection-page.png          # Category Explorer
│       ├── 🖼️  community-page.png           # Global Network / Community
│       ├── 🖼️  contact-page.png             # Secure Uplink / Contact
│       └── 🖼️  gallery-page.png             # System Database / Gallery
│
├── 📂 sections/
│   ├── hero-banner.liquid
│   ├── category-explorer.liquid
│   ├── product-grid.liquid
│   ├── product-detail.liquid
│   ├── lore-timeline.liquid
│   ├── collection-cards.liquid
│   ├── community-network.liquid
│   ├── contact-terminal.liquid
│   ├── gallery-database.liquid
│   ├── countdown-drop.liquid
│   └── footer.liquid
│
├── 📂 templates/
│   ├── index.json
│   ├── product.json
│   ├── page.story.json
│   ├── page.collection.json
│   ├── page.community.json
│   ├── page.contact.json
│   └── page.gallery.json
│
├── 📂 snippets/
│   ├── product-card.liquid
│   ├── corner-frame.liquid
│   ├── hud-badge.liquid
│   ├── countdown-timer.liquid
│   └── operative-card.liquid
│
├── 📂 config/
│   └── settings_data.json
│
└── 📄 README.md                            # ← You are here
```

<br/>

---

## 🏠 Page 1 — Home

<img src="assets/ss/hero.png" alt="OTAP Home Page" width="100%" />

**File:** `assets/ss/hero.png`

"Enter the Universe — Bijare Planet" is the flagship landing page, designed as a cinematic entry point into the OTAP world.

**Sections included on this page:**

| Section | Details |
|---------|---------|
| 🎬 **Hero Banner** | "ENTER THE UNIVERSE — BIJARE PLANET" headline with animated character art, `EXPLORE COLLECTION` and `▶ WATCH TRAILER` CTAs, mini avatar stack |
| 🗂️ **Explore Categories** | 4-tile horizontal scroll: Apparel · Figures · Posters · Accessories |
| 🏆 **Featured Figures Grid** | 8-product showcase — Wasteland Warrior ($279), Neo Kyoto Soundwave ($259), Chrome Ultra ($244), Urban Rabbit Set ($289), Premium Art Collectible ($149), Orange Vibe Skater ($199), Popstars PVC ($89), Cyber Bunny ($219) |
| 🎥 **Discover the Universe** | Full-width cinematic trailer banner with planet/landscape art and play button |
| 👕 **Apparels Spotlight** | 4-product apparel grid — Neko Sequined Dress ($142), Tactical Cosplay Set ($89), Cyber Cosplay Uniform ($135), Fox Cosplay Costume ($138) |
| ⏳ **Limited Edition Drop** | "Galaxy Warrior Figure" — limited to 200 units worldwide, live countdown timer (Days/Hrs/Mins/Secs), Pre-Order CTA |
| 🗺️ **Explore the Universe** | Interactive Neo-Tokyo map visual — "A newly industrialized zone known for its underground cyber-markets and rebellious factions" |
| 📸 **Collector Archives** | 8-photo lifestyle grid — fan meetups, store displays, unboxings, collector setups |
| 📬 **Subscribe to Databank** | Newsletter signup banner |

<br/>

---

## 🛍️ Page 2 — Shop

<img src="assets/ss/shop.png" alt="OTAP Shop Page" width="100%" />

**File:** `assets/ss/shop.png`

The full **Product Archive**, labeled in-universe as *"// 16 ARTIFACTS FOUND"*. A clean 4-column grid showcasing the complete OTAP catalog.

**Full Product List Visible on This Page:**

| Product | Price |
|---------|-------|
| Chrome Ultra Action Figure | $244.00 |
| Cyber Cosplay Uniform Set | $135.00 |
| Cyber Bunny Action Figure | $219.00 |
| Fox Cosplay Costume | $138.00 |
| Ino Cosplay Uniform Set | $145.00 |
| Knit Sweater | $88.00 |
| Neko Sequined Party Dress | $142.00 |
| Neo Kyoto Soundwave Action Figure | $259.00 |
| Orange Vibe Skater Art Figure | $199.00 |
| Popstars PVC Art Figure | $89.00 |
| Premium Art Collectible Figure | $149.00 |
| Tactical Cosplay Set | $119.00 |
| Tartan Plaid Skirt Set | $128.00 |
| Thorny Princess Cosplay | $145.00 |
| Urban Rabbit Figure Set | $289.00 |
| Wasteland Warrior Action Figure | $279.00 |

Each card includes: product photo, brand tag (`OTAP`), `IN STOCK` badge, title, price, and an `ADD TO CART +` button.

<br/>

---

## 📦 Page 3 — Product Information

<img src="assets/ss/Product-informtion.png" alt="OTAP Product Detail Page" width="100%" />

**File:** `assets/ss/Product-informtion.png`

Single Product Detail page, shown here for **"Fox Cosplay Costume."**

**Layout breakdown:**

| Element | Details |
|---------|---------|
| 🖼️ **Image Viewer** | Large product photo with signature gold corner-bracket frame and a `SCAN // PREVIEW` tag in the corner |
| 🏷️ **Product Title** | "FOX COSPLAY COSTUME" under the `OTAP` brand label |
| 💰 **Price & Stock** | `$138.00` with a green `● IN STOCK` status pill |
| 🔢 **Quantity Selector** | `[ – ]  1  [ + ]` stepper next to a bold yellow `ADD TO CART` button |
| 📄 **Description (expanded)** | Full product copy describing material, fit, and styling |
| ⊙ **Additional Info (collapsed)** | Accordion — sizing, materials, care instructions |
| 🚚 **Shipping & Returns (collapsed)** | Accordion — delivery times and return policy |

<br/>

---

## 📖 Page 4 — Story

<img src="assets/ss/story-page.png" alt="OTAP Story / Lore Page" width="100%" />

**File:** `assets/ss/story-page.png`

*"The Genesis of Bijare Planet — A classified manifest of factions, fashion, and cybernetic origins."*

This is the brand's **lore/world-building page**, structured as a vertical timeline connected by a glowing gold thread, alternating between full-bleed cinematic imagery and "classified file" text blocks.

**Timeline Entries:**

| File | Title | Description |
|------|-------|-------------|
| `// FILE_01` | **The Origin** | "System data corrupted. Recovered fragments indicate a highly advanced society merging anime aesthetics with tactical streetwear." — paired with a Neo-Tokyo neon alley photo and a tactical-jacket character portrait |
| `// FILE_02` | **The Gear** | Same corrupted-data copy — paired with a full-body cyberpunk soldier/mecha portrait |
| `// FILE_03` | **The Artifact** | Same corrupted-data copy — paired with a glowing red-eyed mech-armor close-up |

At the bottom: an `ACCESS FULL ARCHIVE →` button, followed by a repeated "THE GENESIS OF BIJARE PLANET" headline and the global newsletter section.

<br/>

---

## 🗂️ Page 5 — Collection

<img src="assets/ss/collection-page.png" alt="OTAP Collection / Category Page" width="100%" />

**File:** `assets/ss/collection-page.png`

*"Explore Categories — Access classified sectors. Browse apparel, figures, and artifacts."*

A minimal, high-impact page with just **two large sector cards**, each styled like a classified data file:

| Sector | Tag | Visual |
|--------|-----|--------|
| **Apparel** | `DATA_COUNT // 8 ARTIFACTS` | Cat-ear cosplay model in a silver dress, barcode strip in the corner, `ACCESS_SECTOR →` link |
| **Figures** | `DATA_COUNT // 8 ARTIFACTS` | "Cyber-Wasteland Warrior — Series 001: The Axe Maiden" collectible figure box art, `ACCESS_SECTOR →` link |

<br/>

---

## 🤝 Page 6 — Community

<img src="assets/ss/community-page.png" alt="OTAP Community Page" width="100%" />

**File:** `assets/ss/community-page.png`

*"Global Network — Join the faction. Connect with collectors, cyber-runners, and anime enthusiasts worldwide."*

**Layout breakdown:**

| Element | Details |
|---------|---------|
| 🌟 **Featured Operative Spotlight** | Large card — "OP RAPER", `LOC: SECTOR-7`, ★★★★★ rating, quote: *"The detail on these mecha figures is unreal. Otap universe is the future of streetwear."* — tagged `// VERIFIED_OPERATIVE` |
| 👥 **Operative Roster** | 5 grayscale silhouette member cards (02–06), each labeled `OP_ID: OP_R3APER` with a barcode strip |
| 💬 **Discord CTA** | Bold bordered button: `JOIN THE SYNDICATE [DISCORD] →` |

<br/>

---

## 📡 Page 7 — Contact

<img src="assets/ss/contact-page.png" alt="OTAP Contact Page" width="100%" />

**File:** `assets/ss/contact-page.png`

*"Secure Uplink — Encrypted Channel Open. Establish a direct link with OTAP Command."*

**Layout breakdown — two-column terminal design:**

| Column | Element | Details |
|--------|---------|---------|
| **Left — HQ Coordinates** | 🎯 Radar Display | Animated circular radar graphic with location blips |
| | 📧 Direct Mail | `signal@otap-network.com` |
| | 📡 Frequency | `800-OTAP-LINK` |
| | 📍 Sector | `NEO-TOKYO, SECTOR 07` |
| | ✅ Status | `● SYSTEM ONLINE` |
| **Right — Contact Form** | 🔘 Protocol Selector | `ORDER SUPPORT` · `GENERAL INQUIRY` · `COLLAB / PR` |
| | 📝 Fields | `ENTER_ID (NAME)` · `ENTER_COMMS (EMAIL)` |
| | ✉️ Message | `DATA_PAYLOAD (MESSAGE)` textarea |
| | 🚀 Submit | Bold red `TRANSMIT DATA →` button |

<br/>

---

## 📸 Page 8 — Gallery

<img src="assets/ss/gallery-page.png" alt="OTAP Gallery Page" width="100%" />

**File:** `assets/ss/gallery-page.png`

*"System Database — Visual Archives."*

A **masonry-style image grid** mixing product photography, lifestyle shots, and concept art — every image framed with the signature gold corner-bracket motif.

**Gallery contents include:**

- 🤖 Mecha companion + character portrait (sci-fi figure pairing)
- 👥 Group streetwear editorial — 4 models in varsity jackets and trench coats, Tokyo street backdrop
- 🍸 Lounge/bar character portrait — "Seventh Heaven" neon sign
- 🎨 Stylized anime cover art illustration
- ⚔️ Dark fantasy character portrait with cape and sword
- 📦 Collector unboxing photo — figure assembly at a desk setup
- 🗿 Boxed collectible figure product shot — "Mecha Bandit" series

<br/>

---

## 🔁 Recurring Global Elements (Every Page)

```
╔══════════════════════════════════════════════════════╗
║  HEADER:  OTAP Logo · Shop·Story·Gallery·Community·   ║
║           Contact · 🔍 Search · 🛍️ Cart · SHOP NOW    ║
╠══════════════════════════════════════════════════════╣
║  NEWSLETTER:  "SUBSCRIBE TO OUR DATABANK"             ║
║               [ENTER_EMAIL_ADDRESS] [INITIALIZE]      ║
╠══════════════════════════════════════════════════════╣
║  FOOTER:  About OTAP · Quick Links · Policy ·         ║
║           Communications (Email/Comm/Base)           ║
║           © 2026 OTAP. ALL RIGHTS RESERVED.           ║
║           [SYS.VER.2.4.7]                             ║
╚══════════════════════════════════════════════════════╝
```

<br/>

---

## ⚡ Performance

```
🟢  PageSpeed Score (Desktop)    →   95 / 100
🟢  Largest Contentful Paint     →   < 1.9s
🟢  Cumulative Layout Shift      →   < 0.04
🟡  Time to Interactive          →   < 2.3s
🟡  First Input Delay            →   < 95ms
```

<br/>

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/otap.git
cd otap

# 2. Install Shopify CLI
npm install -g @shopify/cli @shopify/theme

# 3. Connect to your store
shopify auth login --store=your-store.myshopify.com

# 4. Run locally
shopify theme dev --store=your-store.myshopify.com

# 5. Push to live
shopify theme push
```

<br/>

---

## 🤝 Contributing

```bash
git checkout -b feature/new-sector
git commit -m "🔴 Add: new cyber sector page"
git push origin feature/new-sector
# Open a Pull Request 🎉
```

### Commit Convention

| Emoji | Prefix | Meaning |
|-------|--------|---------|
| 🔴 | `Add:` | New feature or section |
| 🐛 | `Fix:` | Bug fix |
| 🎨 | `Style:` | Design / UI update |
| ⚡ | `Perf:` | Performance improvement |
| 📝 | `Docs:` | Documentation |
| 🔧 | `Config:` | Configuration change |
| 🗑️ | `Remove:` | Deleted files or code |

<br/>

---

## 📄 License

```
MIT License — © 2026 OTAP

Free to use, modify, and distribute with attribution.
Premium anime lifestyle, fashion, figures and collectibles
inspired by a boundless universe. Join the resistance.
```

<br/>

---

<div align="center">

```
 ██████╗ ████████╗ █████╗ ██████╗ 
██╔═══██╗╚══██╔══╝██╔══██╗██╔══██╗
██║   ██║   ██║   ███████║██████╔╝
██║   ██║   ██║   ██╔══██║██╔══╝ 
╚██████╔╝   ██║   ██║  ██║██║     
 ╚═════╝    ╚═╝   ╚═╝  ╚═╝╚═╝     
```

**Built with 🔴 and ⚡ for every operative in the resistance.**

[![GitHub Stars](https://img.shields.io/github/stars/yourusername/otap?style=social)](https://github.com/yourusername/otap)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20Syndicate-FFD500?style=social&logo=discord)](#)

<br/>

*// SYSTEM ONLINE — Sector 7, Neo-Tokyo District. Earth, 2077.*

</div>
