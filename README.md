# InAmigos-NGo-webpage

A modern, high-performance, responsive landing page built for the **InAmigos Foundation**, a Section 8 registered non-profit organization dedicated to child education, animal welfare, food distribution, and women empowerment across India.

This website serves as a digital hub to showcase the organization's official credentials, track social impact statistics, detail active project divisions, and streamline volunteer or corporate onboarding.

---

## 🚀 Features

* **Premium Visual Experience:** Features a dynamic, auto-zooming hero section overlay with custom CSS fade-in-up animations.
* **Fully Responsive & Accessible:** Tailored with mobile-first break-points targeting layouts down to **480px** devices, featuring an independent JavaScript mobile hamburger menu transition.
* **Optimized Performance:** Built entirely with clean semantic HTML5, CSS custom variables (`:root`), and lightweight vanilla JavaScript to maximize Lighthouse metrics.
* **Interactive UI Components:**
* Dynamic sticky navigation area with integrated CSS `backdrop-filter: blur()`.
* Automated conditional state-matching for active navigation link highlights during scrolling.
* Dynamic **Back-to-Top** accessibility anchor triggered by window layout position.
* Fully stylized contact form ready for programmatic API integrations.


* **Iconography & Typography:** Integrated with Google Fonts (`Outfit` and `Inter`) and vectorized scalable Font Awesome v6 icons.

---

## 🎨 Design System

The visual design system is structured entirely on CSS custom custom variables located inside `styles.css` for instant global theme modification:

| Variable | HEX Code | Target/Usage |
| --- | --- | --- |
| `--primary` | `#00CC83` | InAmigos Emerald Green (CTAs, Accents, Highlights) |
| `--secondary` | `#222740` | InAmigos Slate Navy (Headings, Dark Sections) |
| `--dark` | `#1E1F26` | Deep Carbon Background (Footer, Modals) |
| `--light` | `#F8FAFD` | Soft Light Gray Background (Alternating Sections) |
| `--white` | `#FFFFFF` | Standard White Canvas |

---

## 📂 Project Structure

```bash
├── index.html   # Main entry point; contains semantic HTML structure & inline core script
└── styles.css   # Main stylesheet containing variables, animations, layouts, and queries

```

### Architecture Highlights:

* **`index.html`**: Structured cleanly using semantic wrappers such as `<header>`, `<main>`, `<section>`, and `<footer>` alongside explicit layout helper wrappers (`.container`).
* **`styles.css`**: Divided logically into design blocks:
1. Reset & Base Layouts
2. Typography & Custom Button Modules
3. Individual Structural Layout Sections
4. Fine-Tuned Keyframe Animations (`@keyframes`)
5. Mobile/Tablet Responsive Configurations (`@media`)



---

## 🛠️ Installation & Local Development

Because this project relies entirely on production-grade standard frontend languages, it does not require a build step or bulky dependency trees.

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/inamigos-foundation.git

```


2. **Navigate into the workspace:**
```bash
cd inamigos-foundation

```


3. **Launch the application:**
* Double-click `index.html` to load it natively in any modern web browser.
* Alternatively, if utilizing **VS Code**, right-click `index.html` and select **Open with Live Server** for real-time style hot-reloading.



---

## 🔒 Production API Integration Notes

The front-facing contact module includes built-in styling, accessibility markers (`required`), and a default layout event interceptor:

```javascript
onsubmit="event.preventDefault(); alert('...'); this.reset();"

```

To route message inputs directly to your backend or communication servers (such as EmailJS, Formspree, or an Express API node), swap out the `onsubmit` interceptor attribute on the `<form>` element inside `index.html` for a programmatic AJAX fetch call:

```javascript
document.getElementById('contact-form').addEventListener('submit', async (e) => {
    e.preventDefault();
    const formData = new FormData(e.target);
    // Execute async POST requests to production API endpoints here
});

```

---

## 📄 License

This digital layout template is maintained for the **InAmigos Foundation**. All rights reserved © 2026.
