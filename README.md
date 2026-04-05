

Assignment 2 submission: A fully responsive, viewport-fitted **Hero Section** for a Laundry Services web application.



## 📁 Project Structure

```
├── index.html      ← Main HTML file (entry point for Netlify)
├── style.css       ← All styling (no external CSS frameworks used)
└── README.md       ← This file
```

---

## ✅ Features Implemented

### Navbar
- **Logo** on the left (`◈ FreshWave`)
- Navigation links: **Home · Services · About Us · Contact Us**
- **Username badge** on the right with avatar initials
- Active link underline animation on hover

### Hero Section
- **Two-column layout** using Flexbox
- **Left div**: Heading, description paragraph, `Book a Service Today` button + trust badge
- **Right div**: 3D laundry machine image with floating info cards
- Everything fits within **100vh** — zero scroll needed
- Uses **`clamp()`** + **viewport units** for responsive sizing

### Design Extras
- Floating background blobs with smooth animation
- Image float animation
- Floating cards: "Same Day Delivery" & "12,400+ Orders Done"
- Google Fonts: **Syne** (display) + **DM Sans** (body)
- CSS custom properties (variables) for easy theming
- Button hover effects with shadow & arrow animation

---

## 🚀 How to Deploy on Netlify

1. Make sure your main file is named **`index.html`** ✅
2. Go to [netlify.com](https://netlify.com) → **Sign up / Log in**
3. Click **"Add new site"** → **"Deploy manually"**
4. **Drag and drop** the entire project folder onto the Netlify dashboard
5. Wait a few seconds → Your live URL is ready! 🎉

> **Video guide**: https://youtu.be/Ii2Y4i4_i-o

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure & semantics |
| CSS3 | Styling, animations, layout |
| Google Fonts | Syne + DM Sans typography |
| CSS Variables | Consistent theming |
| Flexbox | Navbar & Hero layout |
| Viewport Units (vh/vw) | No-scroll full-screen fit |
| CSS Animations | Float, fade-in, blob effects |

---

## 🎨 Color Palette

| Name | Hex |
|---|---|
| Background | `#f0f4ff` |
| Primary Blue | `#1a73e8` |
| Accent Teal | `#00c2a8` |
| Heading Dark | `#0d1b2a` |
| Body Text | `#4a5568` |

---

## 📸 Sample Screenshot

> Matches the sample output provided in the assignment — Navbar at top, Hero section fills the remaining viewport height with left text content and right image.

---

*Built for Assignment 2 — Web Development Course*
