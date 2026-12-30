# Atuar Engenharia

Institutional landing page for Atuar Engenharia, a civil engineering company based in Natal, RN. The site presents the company's services, differentials, Instagram feed, and location, with a direct WhatsApp quote request integration.

Built as a freelance project with plain HTML, CSS and JavaScript, with no framework or build tool.

**[See it live](https://lucsemanoel.github.io/atuar-engenharia/)**

> This project is finished and no longer under active development. The page is in Brazilian Portuguese.

---

## Features

| Feature | Description |
|---|---|
| Video Hero | Background video with loading spinner on the homepage |
| Services Grid | 6 service cards: façade maintenance, structural recovery, waterproofing, building painting, AC unit installation, and building inspection |
| Scroll Animations | AOS (Animate On Scroll) library for entrance animations throughout the page |
| Responsive Menu | Hamburger menu for mobile with smooth open/close toggle |
| Instagram Feed | Embedded feed via Elfsight |
| WhatsApp Button | Floating button with pre-filled quote request message |
| Location Section | Static map image with address details |
| Single-page layout | Navigation links point to sections of the same page |

---

## Screenshots

| Home | Services |
| --- | --- |
| ![Home](docs/screenshots/inicio.jpg) | ![Services](docs/screenshots/servicos.jpg) |

<p align="center">
  <img src="docs/screenshots/celular.jpg" alt="Home on a phone" width="260">
</p>

---

## Project Structure

```
├── index.html                 # Main landing page
├── assets/
│   ├── styles/
│   │   └── style.css          # Main stylesheet
│   ├── img/                   # Images and icons
│   ├── video/
│   │   └── video_edificio.mp4 # Hero background video
│   └── main.js                # Animations, menu, and smooth scroll
└── docs/
    └── screenshots/           # Project screenshots
```

---

## Technologies

- HTML5
- CSS3 (responsive, no framework)
- JavaScript (vanilla)
- [AOS](https://michalsnik.github.io/aos/) 2.3.4 — scroll animations
- [Elfsight](https://elfsight.com/) — Instagram feed embed

---

## How to Run

No installation required:

```bash
git clone https://github.com/lucsemanoel/atuar-engenharia.git
cd atuar-engenharia
```

Open `index.html` in the browser, or use the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension in VS Code to reload the page on every change.

The Instagram feed and the animations load from the internet, so they need a connection.

---

## Author

Developed by [Lucas Emanoel da Silva Freitas](https://www.linkedin.com/in/lucas-emanoel-38a440238/)

---

[Leia em Português](README.pt-br.md)
