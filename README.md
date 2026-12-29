
# Rakshitha P — Portfolio Website

A personal, single-page portfolio website built with HTML, CSS, and JavaScript. It presents an introduction, education and skills information, project highlights, and contact/social links.

**Live portfolio:** https://my-portfolio-website-opal-five.vercel.app/

## Current implementation

The repository is a static frontend website, not a React application.

- Single-page layout with section navigation for Home, About, Resume, Projects, and Contact.
- Responsive layout and styling based on Bootstrap and custom CSS.
- Scroll, animation, carousel, popup, and visual effects powered by bundled JavaScript libraries.
- A typing-animation effect in the hero section.
- Portfolio and contact links embedded in the page.

## Technology

| Area | Technologies |
|---|---|
| Markup | HTML5 |
| Styling | CSS3, Bootstrap |
| Browser scripting | Vanilla JavaScript, jQuery |
| UI and animation libraries | Owl Carousel, AOS, Magnific Popup, Waypoints and related bundled plugins |
| Hosting | Vercel (live URL linked above) |

## Project structure

```text
.
├── index.html
├── css/       # Main stylesheet and bundled CSS libraries
├── js/        # Page interactions and bundled JavaScript libraries
├── fonts/     # Icon fonts and font assets
├── images/    # Portfolio images
└── lib/       # Supporting frontend libraries
```

## Run locally

No build step is required for the static page.

1. Clone the repository:

   ```bash
   git clone https://github.com/Rakshitha-P286/My-portfolio-website.git
   cd My-portfolio-website
   ```

2. Open `index.html` in a browser, or start a local static server:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

Some assets and fonts are loaded from external providers, so an internet connection may be needed for the full visual experience.

## Customization

- Update the text and section content in `index.html`.
- Update page styling in `css/style.css` and the inline style block in `index.html`.
- Replace portfolio images in `images/` and update their references in the HTML.
- Review all skill levels, project descriptions, and contact links before publishing changes.

## Maintenance notes

- The repository currently contains bundled third-party frontend libraries and nested practice-project files. The README describes the website's top-level static implementation; it does not claim the nested practice code is part of the deployed portfolio.
- Avoid committing operating-system metadata such as `.DS_Store` or generated dependency folders such as `node_modules` in future cleanup work.
- Confirm that any bundled third-party assets are retained in accordance with their respective licenses.

## License

No license file was present in the repository when this README was updated. Unless a license is added, standard copyright applies and reuse permissions are not explicitly granted.
=======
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

