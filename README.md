# Inavolu Manasvi — Personal Portfolio

A responsive dark-purple personal developer portfolio showcasing skills, education, internship experience, certifications, featured projects, and social links.

**Repository:** [https://github.com/Manasvireddy-hub/manasvireddyportfolio](https://github.com/Manasvireddy-hub/manasvireddyportfolio)

---

## Local Development & Localhost Links

This is a static HTML/CSS portfolio (no build step or backend required). Run any of the following from the project root folder:

### 1. VS Code Live Server (Port `5501`)
Configured in `.vscode/settings.json` (`"liveServer.settings.port": 5501`).  
Open `index.html` in VS Code and click **Go Live**, then open:
- **Live Server URL:** [http://127.0.0.1:5501/index.html](http://127.0.0.1:5501/index.html)
- **Localhost URL:** [http://localhost:5501/](http://localhost:5501/)

### 2. Python HTTP Server
```bash
python -m http.server 5501
```
Open in browser: [http://localhost:5501/](http://localhost:5501/)

### 3. Node.js (`npx serve`)
```bash
npx serve . -l 5501
```
Open in browser: [http://localhost:5501/](http://localhost:5501/)

---

## Tech Stack
- **HTML5** (`index.html`) — Semantic single-page layout and inline SVG icons
- **CSS3** (`style.css`) — CSS custom properties (`:root`), CSS Grid, Flexbox, and responsive breakpoints (`1024px`, `768px`, `600px`)
- **Typography & Icons** — Google Fonts (`Poppins`) and Font Awesome `6.5.0`
- **Assets** — Local SVG project UI previews (`images/*.svg`) and PDF certificates (`certificates/*.pdf`)

---

## Folder Structure

```text
.
├── .vscode/
│   └── settings.json
├── certificates/
│   ├── FullStack_cert.pdf
│   ├── infosys cert.pdf
│   ├── INTERNSHIP_COMPLETION_CERTIFICATE.pdf
│   ├── Manasvi__Resume.pdf
│   ├── Novitech_dataanalytics.pdf
│   └── Python_cert.pdf
├── images/
│   ├── lms-celebrity-preview.svg
│   ├── photo.jpeg
│   ├── portfolio-website-preview.svg
│   └── resume-improver-preview.svg
├── .gitignore
├── index.html
├── README.md
└── style.css
```

---

## Sections
- **Hero & About** — Introduction and full-stack developer overview
- **Skills** — Frontend Technologies, Backend Technologies, Programming Languages, Database, and Tools & Version Control
- **Education** — Academic background (MCA, B.Sc. Computer Science, 12th)
- **Internships** — Web Development Intern timeline
- **Certifications** — Credential cards linking to downloadable PDF certificates
- **Projects** — Resume Improver, Portfolio Website, and LMS Celebrity Learning Platform
- **Contact** — Direct links to [LinkedIn](https://www.linkedin.com/in/inavolu-manasvi-1aa5142a1) and [GitHub](https://github.com/Manasvireddy-hub)
