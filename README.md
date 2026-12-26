# crypticwho.site

My personal portfolio website, live at **[crypticwho.site](https://crypticwho.site)**.

A single-page site built from scratch that introduces who I am: skills, work experience, projects, education, achievements and contact details. It opens with a scroll-driven chart that turns scattered data points into a trend line, and includes a downloadable CV and a contact card you can save as a vCard.

## Tech stack

- HTML, CSS and vanilla JavaScript in a single `index.html`
- [GSAP](https://gsap.com/) with ScrollTrigger for scroll animations
- Canvas and SVG for the charts, skill rings and diagrams
- The [GitHub API](https://docs.github.com/en/rest) for the live repository list
- Hosted on GitHub Pages with a custom domain

## Run locally

No build step is needed. Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/CrypticWHO/WEBsite1.0.git
cd WEBsite1.0
python3 -m http.server 8000
```

Then visit http://localhost:8000.
