<div align="center">

# 🚀 Sakil Ahmed — Personal Portfolio

### *Full Stack Developer · Problem Solver · Open Source Enthusiast*

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)](https://fontawesome.com)

[![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222?style=flat-square&logo=github)](https://sakil78.github.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Sakil78/Sakil78.github.io?style=flat-square&color=blue)](https://github.com/Sakil78/Sakil78.github.io/commits)

<br/>

> **A pixel-perfect, zero-dependency personal portfolio** built with pure HTML, CSS, and vanilla JavaScript.  
> No frameworks. No build steps. Just clean, handcrafted code.

<br/>

[**🌐 View Live**](https://sakil78.github.io) &nbsp;·&nbsp; [**🐛 Report Bug**](https://github.com/Sakil78/Sakil78.github.io/issues) &nbsp;·&nbsp; [**💡 Request Feature**](https://github.com/Sakil78/Sakil78.github.io/issues)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Preview](#-preview)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Page Architecture](#-page-architecture)
- [Color Palette](#-color-palette)
- [Getting Started](#-getting-started)
- [Customization](#-customization)
- [Connect](#-connect)
- [License](#-license)

---

## 👨‍💻 About

Hi, I'm **Sakil Ahmed** — a full stack developer passionate about building scalable backend architectures, robust REST APIs, and distributed systems. I love clean, maintainable code and I'm currently deep-diving into cloud-native development and system design.

This portfolio is a reflection of my journey: crafted entirely by hand with no framework overhead, showing that strong fundamentals beat black-box abstractions every time.

- 🔧 Backend architecture, REST APIs, microservices
- 🧠 Clean code, design patterns, system design
- 🚀 Cloud-native, frontend frameworks, continuous learning

---

## ✨ Features

| Feature | Details |
|:---|:---|
| 🌗 **Light / Dark Mode** | CSS-only toggle using `color-scheme` + `:has()` — zero JavaScript |
| 🖱️ **Mouse Scroll Indicator** | Animated bouncing dot inside a mouse outline, anchored to the hero section bottom |
| 🖼️ **Full-Viewport Hero** | 100vh hero section with bio, profile photo, and social links |
| 🎨 **CSS Houdini Contact** | Generative art background on the contact section via the CSS Paint API |
| 📜 **Scrolling Email Banner** | Infinite marquee CTA tilted at −5° with your email, powered by CSS animation |
| 🎯 **Custom Scrollbar** | Styled scrollbar matching the brand palette (WebKit + Firefox supported) |
| 📱 **Fully Responsive** | Mobile-first design with breakpoints at `750px` and `850px` |
| 🧱 **CSS Grid & Flexbox** | Two-column hero, three-column project grid, responsive footer columns |
| ⚡ **Zero Dependencies** | No npm, no bundlers, no frameworks — opens straight in any browser |
| ♿ **Accessible** | Semantic HTML5, proper heading hierarchy, `alt` text, keyboard-accessible toggle |

---

## 📸 Preview

<table>
  <tr>
    <td align="center"><strong>🌞 Light Mode — Hero</strong></td>
    <td align="center"><strong>🌙 Dark Mode — Hero</strong></td>
  </tr>
  <tr>
    <td>Clean light gray background with blue accents, profile photo, animated mouse scroll indicator</td>
    <td>Deep charcoal background with sky-blue highlights, same layout — zero flicker</td>
  </tr>
  <tr>
    <td align="center"><strong>📁 Projects Section</strong></td>
    <td align="center"><strong>📬 Contact Section</strong></td>
  </tr>
  <tr>
    <td>Responsive card grid with project screenshots, descriptions, and tech-stack badges</td>
    <td>Full-width red/coral section with Houdini generative art, scrolling email banner, social icons</td>
  </tr>
</table>

---

## 🛠️ Tech Stack

| Category | Technology |
|:---|:---|
| **Markup** | HTML5 — semantic sections, inline SVGs, accessible fieldsets |
| **Styling** | Vanilla CSS3 — Custom Properties, Grid, Flexbox, `light-dark()`, `color-scheme`, `:has()` |
| **Animations** | CSS `@keyframes` — `wheelAnimation` (mouse dot), `scrollBanner` (marquee) |
| **Paint API** | [CSS Houdini](https://developer.mozilla.org/en-US/docs/Web/API/CSS/paintWorklet_static) — [`parallelowow`](https://unpkg.com/parallelowow@0.1.5/parallelowow.js) generative worklet |
| **Typography** | [Inter](https://fonts.google.com/specimen/Inter) variable font (Google Fonts, wght 100–900) |
| **Icons** | Inline SVG paths (Font Awesome v6.7.2) + Font Awesome 6.4 CDN for contact footer |
| **JavaScript** | Vanilla JS — banner text injection + Houdini worklet loader (feature-guarded) |
| **Hosting** | GitHub Pages |

---

## 📁 Project Structure

```
myPortfolio/
│
├── index.html          # Main entry point — all semantic sections
├── styles.css          # Full design system: variables, layout, animations, breakpoints
├── scrollbar.css       # Cross-browser custom scrollbar (WebKit + Firefox)
├── me.png              # Profile photograph
└── README.md           # This file
```

---

## 🏗️ Page Architecture

```
┌──────────────────────────────────────────────────────┐
│  .wrapper  (max-width: 1200px, centered, padded)     │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │  #home  (min-height: 100vh, position: relative)│  │
│  │  ├── <header>  Light / Dark radio toggle       │  │
│  │  ├── <article class="main-article">            │  │
│  │  │   ├── .text  (h2 role + h1 name + bio + 🔗)│  │
│  │  │   └── <img>  Profile photo                  │  │
│  │  └── .mouse  Animated scroll indicator         │  │
│  ├────────────────────────────────────────────────┤  │
│  │  <main>  Projects section                      │  │
│  │  └── .projects  → 3× .project cards            │  │
│  ├────────────────────────────────────────────────┤  │
│  │  .other-projects  (3-column responsive grid)   │  │
│  │  ├── Blogging links                            │  │
│  │  ├── Open Source contributions                 │  │
│  │  └── Other Courses                             │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│  #contact  (100% viewport width — OUTSIDE .wrapper)  │
│  ├── .contact-container  (height: 100vh)             │
│  │   ├── .section-title  "Contact" heading           │
│  │   └── .banner  Scrolling email marquee (−5° tilt) │
│  └── <footer>                                        │
│      ├── .social-media-icons  (SVG icon row)         │
│      └── <small>  © copyright                       │
└──────────────────────────────────────────────────────┘
```

---

## 🎨 Color Palette

| CSS Variable | Hex Value | Usage |
|:---|:---:|:---|
| `--white` | `#f9faff` | Card backgrounds, text in dark mode |
| `--platinum` | `#e3e4e8` | Light mode page background |
| `--windsurfing` | `#32779b` | Primary blue accent (light mode) |
| `--marina` | `#5a91c7` | Links, badges, hover states |
| `--gray` | `#9a9a9a` | Muted text |
| `--onyx` | `#3c3d44` | Dark text, borders |
| `--charcoal` | `#343c47` | Dark mode page background |

> Colors automatically switch between light and dark mode using the native CSS `light-dark()` function — no JavaScript, no class toggling.

---

## 🚀 Getting Started

### Option A — Open directly (simplest)

```bash
# Clone the repo
git clone https://github.com/Sakil78/Sakil78.github.io.git
cd Sakil78.github.io

# Open index.html in your browser
start index.html   # Windows
open index.html    # macOS
```

### Option B — Live Server (recommended for development)

1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**
3. Visit `http://127.0.0.1:5500`

### Option C — Node static server

```bash
npx serve .
# → http://localhost:3000
```

> [!NOTE]
> The CSS Houdini Paint API (`paint(parallelowow)`) requires a **Chromium-based browser** (Chrome / Edge) to render the animated contact section background. In Firefox, the section falls back to solid `#FF5566`.

---

## ⚙️ Customization

### 🙋 Update personal info

| What to change | Where |
|:---|:---|
| Name & role | `index.html` — `<h1>` and `<h2>` inside `.main-article` |
| Bio paragraph | `index.html` — `<p>` inside `.text` |
| Profile photo | Replace `me.png` |
| Social links | `index.html` — `href` attributes in `.icons` lists |
| Contact email | Search & replace `ahmedsakil2014@hotmail.com` |
| Banner message | `index.html` — `messageHTML` string in the `<script>` |
| Copyright year | `index.html` — `&copy; 2026` in `<footer>` |
| Project cards | `index.html` — `.project` articles in `<main>` |

### 🎨 Update the color scheme

Edit the CSS custom properties at the top of `styles.css`:

```css
:root {
  --windsurfing: #32779b;  /* Change primary accent */
  --marina:      #5a91c7;  /* Change secondary accent / links */
  --platinum:    #e3e4e8;  /* Change light background */
  --charcoal:    #343c47;  /* Change dark background */
}
```

### 🟥 Change the contact section color

```css
/* In styles.css */
#contact {
  --parallelowow-base-color: #FF5566; /* Main background color */
}
.banner {
  background-color: #7d0e0e;          /* Banner strip color */
}
```

---

## 📬 Connect

<div align="center">

| Platform | Link |
|:---:|:---:|
| 💼 LinkedIn | [sakil-ahmed-9417189b](https://www.linkedin.com/in/sakil-ahmed-9417189b/) |
| 🐙 GitHub | [Sakil78](https://github.com/Sakil78) |
| 🐦 Twitter / X | [@sakilahmeddev](https://x.com/sakilahmeddev) |
| 📧 Email | [ahmedsakil2014@hotmail.com](mailto:ahmedsakil2014@hotmail.com) |

</div>

---

## 📄 License

This project is open source and available under the **MIT License**.  
Feel free to fork, adapt, and build your own version!

```
MIT License — Copyright (c) 2026 Sakil Ahmed
```

---

<div align="center">

**⭐ If you found this helpful, consider starring the repo!**

<sub>Handcrafted with ❤️ by <strong><a href="https://github.com/Sakil78">Sakil Ahmed</a></strong></sub>

</div>