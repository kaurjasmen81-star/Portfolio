# Jasmine Kaur — Portfolio

> Physics. Computing. Research.

My personal portfolio website — a dark, space-and-physics themed single page built with plain HTML, CSS, and JavaScript. No frameworks, no build step, just a canvas-based particle background, an orbiting-electron hero animation, and scroll-triggered reveals.

**Live site:** _add your live link here once deployed (see Deployment below)_

---

## About

I'm a B.Sc. (Programme) Physical Sciences with Computer Science student at SGTB Khalsa College, University of Delhi, with a growing interest in the intersection of physics, computing, and research. This site is where I introduce myself, my projects, and what I'm curious about.

## Features

- 🌌 **Interactive particle background** — a constellation of particles that drift and connect, reacting to your cursor
- ⚛️ **Orbiting electron hero animation** — built with SVG and CSS keyframes
- 🖱️ **Tilt-on-hover project cards** — subtle 3D tilt effect that follows the mouse
- 📜 **Scroll-reveal animations** — sections fade and rise into view as you scroll, using `IntersectionObserver`
- 🧭 **Orbit-style side navigation** — tracks your scroll position and highlights the active section
- 📱 **Fully responsive** — adapts down to mobile screens

## Tech Stack

`HTML5` · `CSS3` · `JavaScript (Vanilla)` · `Canvas API` · `SVG`

No frameworks, no dependencies, no build tools — just open it in a browser.

## Project Structure

```
portfolio/
├── index.html          # everything lives here — markup, styles, and scripts
├── assets/
│   ├── hero-jasmine.jpg
│   ├── about-jasmine.jpg
│   └── quote-jasmine.jpg
└── README.md
```

## Running It Locally

Since there's no build step, you have two options:

1. **Just open it.** Double-click `index.html` and it opens in your default browser.
2. **Use a local server** (recommended, avoids some browser file-access quirks):
   ```bash
   git clone https://github.com/jasminekaur/portfolio.git
   cd portfolio
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser.

## Deployment

This site is a static page, so **GitHub Pages** is the easiest way to host it for free:

1. Push this repository to GitHub.
2. Go to your repo's **Settings → Pages**.
3. Under "Branch," select `main` and `/ (root)`, then **Save**.
4. Wait a minute or two — GitHub will give you a live URL like `https://jasminekaur.github.io/portfolio/`.

## Customization

If you're forking or reusing this template:

- Update the contact links (email, GitHub, LinkedIn) in the **Contact** section of `index.html`.
- Swap the images in `assets/` for your own — keep the same filenames or update the `<img src="">` paths.
- Colors and fonts are defined as CSS variables near the top of the `<style>` block in `index.html`, under `:root`.

## License

This project is open to reuse under the [MIT License](LICENSE) — feel free to fork it for your own portfolio, just don't reuse my personal content and photos as your own.

## Contact

- **Email:** jasmine.kaur@example.com
- **GitHub:** [@jasminekaur](https://github.com/jasminekaur)
- **LinkedIn:** [linkedin.com/in/jasminekaur](https://linkedin.com/in/jasminekaur)

---

<sub>Built with curiosity, one commit at a time.</sub>
