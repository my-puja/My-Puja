# My Puja – Multi-Tab Devotional Web Application

## Project Overview
**My Puja** (`सर्वे भवन्तु सुखिनः`) is a single-file, multi-tab devotional web application designed to bring authentic temple pujas, sacred offerings (*chadhawa*), spiritual samagri, virtual darshan, and daily Hindu Panchang together in one responsive interface.

Built as a self-contained HTML application (`index4-1.html`), it requires no backend server, build step, or external JavaScript frameworks to run.

---

## Key Features
- **Multi-Tab Navigation (7 Dedicated Sections):**
  - **Home:** Overview, featured rituals, and an interactive vertical video story rail.
  - **All Pujas:** Catalog of online temple pujas with filters by **Category**, **Moolank** (birth numbers 1–9), and **Rashi** (all 12 Rashis) to find the right *Sankalp seva*, complete with a booking modal.
  - **Chadhawa:** Curated temple offerings across sacred shrines.
  - **E-Shop:** Devotional samagri store (incense sticks, dhoop cones, havan cups, puja kits, idols & yantras, aura sprays) with price formatting.
  - **Darshan:** Interactive Virtual Sanctum featuring a bell sound toggle and virtual *seva* offerings (*Pushpa*, *Aarti*, *Bhog*, *Chadhawa*, *Vastra*, *Shankh*) that reward **Punya Mudra** loyalty points.
  - **Temples:** Sacred Temple Directory filterable by Indian state, with direct custom *Sankalp* booking.
  - **Panchang:** Daily Panchang details, weekday mantras, and expandable **Puja Vidhi** guides.
- **Global Search:** Instant search across pujas, chadhawas, samagri items, and temples.
- **Punya Mudra Loyalty Balance:** Live points counter updated through virtual darshan offerings.
- **Shopping Cart:** Interactive cart drawer with live item counter for samagri and bookings.
- **Mobile-Responsive UI:** Includes a dedicated mobile bottom navigation bar for smaller screens.

---

## Technologies Used
- **HTML5:** Semantic structure and single-file application architecture.
- **CSS3:** Embedded stylesheets with custom CSS variables (saffron, gold, and cream devotional palette) and responsive layouts.
- **Vanilla JavaScript:** Client-side state management, dynamic tab switching, search indexing, filtering, cart logic, and interactive modals with zero external JS dependencies.
- **Google Fonts:** `Playfair Display` and `Plus Jakarta Sans`.

---

## File Structure
```text
My-Puja/
├── index4-1.html   # Complete single-file devotional web application (HTML, CSS, and JS)
└── README.md       # Project documentation
```

---

## How to View or Run It
Because **My Puja** is a self-contained static HTML file with no build dependencies, you can run it directly in any modern web browser:

1. **Clone or download the repository:**
   - Click **Code → Download ZIP** on the repository page and extract it, or clone using GitHub CLI:
     ```bash
     gh repo clone jitughosh10-sys/My-Puja
     cd My-Puja
     ```
2. **Open in your browser:**
   - Double-click `index4-1.html` to open it directly in Chrome, Edge, Firefox, or Safari.
   - Or serve it locally with any static file server (e.g., `npx serve .` or `python -m http.server`).
