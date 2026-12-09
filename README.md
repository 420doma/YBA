# YBA Skins Database & Interactive Tier List

A sleek, single-file web application designed as an interactive database and value tier list for **Your Bizarre Adventure (YBA)** skins, item skins, and cosmetics. Built with pure HTML, CSS, and JavaScript, it features an embedded JSON dataset and a modern dark-mode interface for fast browsing and filtering.

## ✨ Features

* **Dual View Modes:**
  * **Tier List View:** Automatically groups and displays skins by their trading value tiers (`S+`, `S`, `A`, `B`, `C`, `D`, `F`) with custom color-coded gradients and point values.
  * **Grid View:** Organizes items into collapsible sections by category (e.g., *Part 1–9 Stand Skins*, *Item Skins*, *Cosmetics*, *Spec Skins*).
* **Real-Time Search & Filtering:**
  * Instant search bar (accessible via the `/` keyboard shortcut) to look up specific skins, stands, or descriptions.
  * Filter by rarity and event tags (`Common`, `Uncommon`, `Epic`, `Legendary`, `Limited`, `Evolved`, `Halloween`, `Christmas`, `Thanksgiving`, `Unobtainable`, etc.).
* **Customization & Sorting:**
  * Adjustable grid density (`Large`, `Medium`, `Small`) to fit your screen preference.
  * Multiple sorting options and a **Random** button to discover random skins.
  * **Favorites System:** Bookmark your favorite or most-wanted skins for quick access.
* **Detailed Item Modal:**
  * Clicking any card opens a high-resolution preview modal displaying its full description, obtainment method, evolution transfer details, special effects/voices, point value, and tier rank, complete with next/previous navigation.
* **Zero Dependencies & Offline-Ready:**
  * Everything—styles, logic, and the JSON database—is self-contained in a single `.html` file, requiring no external frameworks, build tools, or backend server (aside from loading external image thumbnails).

## 🚀 Getting Started

1. Download or clone the `yba-skins_2.html` file to your local machine.
2. Double-click the `.html` file to open it directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Use the top toolbar to switch between the **Tier List** and **Grid** views, filter by tags, or press `/` to start searching immediately.

## 🛠️ Project Structure

* **CSS (`<style>`):** Custom dark-theme styling utilizing CSS variables, responsive CSS Grid layouts, glassmorphism (`backdrop-filter`) on the sticky header, and smooth hover transitions.
* **UI Layout (`<header>`, `<section>`, `<main>`, `<dialog>`):** Semantic HTML5 structure featuring a sticky filter bar, dynamic tier list container, categorized grid container, and native `<dialog>` element for item details.
* **Embedded Database (`<script id="data" type="application/json">`):** A structured JSON dataset containing `lists` (categories) and `cards` (individual skins/cosmetics with metadata such as `name`, `labels`, `desc`, `thumb`, `img`, `pts`, and `tier`).

## 📝 Note on Current File State

*Please ensure the embedded `<script id="data">` JSON block and the closing `<script>` logic at the bottom of the HTML file are complete before deploying, as truncated JSON data will prevent the page from rendering the cards.*