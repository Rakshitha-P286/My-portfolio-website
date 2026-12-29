# Rakshitha P — Portfolio

A responsive, static portfolio website built with HTML, CSS, and vanilla JavaScript.

**Live portfolio:** https://my-portfolio-website-opal-five.vercel.app/  
**GitHub:** https://github.com/Rakshitha-P286  
**LinkedIn:** https://www.linkedin.com/in/rakshitha-p-reddy-b350b6333/

## About

This site presents Rakshitha P's computer science education, selected software projects, technical interests, and current learning priorities. It intentionally distinguishes project prototypes and learning experience from production claims.

## Built with

- Semantic HTML
- CSS (custom responsive layout, grid, and accessible motion preferences)
- Vanilla JavaScript (mobile navigation and current-year footer)
- Google Fonts (Manrope and DM Mono)

No frontend framework or build step is required.

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Rakshitha-P286/My-portfolio-website.git
   cd My-portfolio-website
   ```
2. Open `index.html` in a browser, or serve the folder with a local static server:
   ```bash
   python -m http.server 8000
   ```
3. Visit http://localhost:8000.

## Project structure

```text
.
├── index.html
├── css/
│   ├── portfolio.css
│   └── existing vendor stylesheets and assets
├── js/
│   └── portfolio.js
└── images/
    └── portfolio imagery
```

The page uses a portrait image already present in `images/`. The existing vendor assets remain in the repository for backward compatibility; the redesigned page uses the custom `css/portfolio.css` stylesheet.

## Sections

- Introduction and profile
- About and education
- Selected projects with repository links
- Technologies used and current learning focus
- Learning journey
- Contact and social links

## Deployment

The repository is connected to Vercel. Pushes to the configured production branch can affect the live site; feature branches should be reviewed through preview deployments before merging.

## Accuracy and maintenance

- Keep education dates and descriptions current.
- Only list technologies that have actually been used.
- Describe prototypes honestly and avoid presenting them as validated or production-ready systems.
- Replace project links only after confirming the target repository and its public visibility.
- Add a résumé link only when a current, publicly accessible résumé is available.

## Accessibility and responsive behavior

The page includes semantic landmarks, a skip link, descriptive image alternative text, an accessible mobile navigation toggle, and a reduced-motion media query. Check keyboard navigation and mobile layouts when making changes.

## License

Unless a separate license is added, the repository contents remain under the repository owner's copyright.
