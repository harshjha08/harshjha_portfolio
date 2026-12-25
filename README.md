# Harsh Jha Portfolio

<div align="center">

**Modern, responsive, and accessible portfolio for Harsh Jha — Web Designer & Developer**

[![Live Website](https://img.shields.io/badge/Live%20Website-Visit-brightgreen?style=for-the-badge)](https://harshjhaportfolio-three.vercel.app/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=for-the-badge&logo=vercel)](https://vercel.com/)

[Live Demo](https://harshjhaportfolio-three.vercel.app/) · [GitHub Profile](https://github.com/harshjha08) · [LinkedIn](https://www.linkedin.com/in/harshjha08) · [Contact](mailto:hjha1289@gmail.com)

</div>

---

## Overview

This repository contains the source code for my personal portfolio website. It presents my work as a web designer and developer, including real projects, design concepts, technical credentials, services, education, and community development work.

The portfolio is designed to be fast, responsive, easy to navigate, and search-engine friendly. Its content is organized through reusable React components and central data files, making it straightforward to update projects, certificates, services, and community-impact information.

## Highlights

- Responsive portfolio for desktop, tablet, and mobile devices
- React Router-powered navigation and dedicated project pages
- Reusable project, certificate, service, and community-impact components
- Centralized content in `src/data/`
- Dynamic project and credential detail views
- SEO metadata and person, website, profile, breadcrumb, and FAQ structured data
- Google Search Console verification and sitemap support
- Open Graph and Twitter/X preview metadata
- Downloadable resume/CV
- Community Development Project gallery and documentation
- Accessible skip-navigation link and semantic HTML

## Technology Stack

| Area | Technology |
| --- | --- |
| UI library | React 18 |
| Build tool | Vite 5 |
| Routing | React Router DOM 6 |
| Styling | Custom CSS |
| Language | JavaScript (ES modules) |
| Assets | Local images, SVG, PDF, and static public files |
| Form integration | Formspree-compatible endpoint |
| Hosting | Vercel |
| Search | XML sitemap and robots.txt |

Additional technologies used in individual projects include HTML, CSS, JavaScript, GitHub, Vercel, Google Search Console, and Formspree.

## Features

### Portfolio Pages

- **Home:** Introduction, role, featured work, skills, and primary calls to action
- **About:** Personal profile, education, technical interests, and professional direction
- **Work:** Featured projects and a complete project collection
- **Project details:** Overview, challenge, approach, solution, role, technologies, status, features, and live links
- **Services:** Business websites, landing pages, redesigns, custom experiences, digitization, and SEO-oriented support
- **Credentials:** Technical courses, certifications, workshops, and competitions
- **Community Impact:** Rotary/LPU Community Development Project details, activity timeline, gallery, proof, and certificate
- **Contact:** Contact details and a project inquiry form

### Project Showcase

The project data source supports:

- Featured and concept projects
- Custom visual treatments
- Live project URLs
- Project roles and technology lists
- Structured case-study sections
- Previous/next project navigation

## Featured Projects

| Project | Category | Status | Live Site |
| --- | --- | --- | --- |
| The Concept Warrior | Education / Tutor platform | Live | [Visit](https://theconceptwarrior.vercel.app) |
| Mahil Gaila Dussehra | Cultural event platform | Live | [Visit](https://mahilgailadussehra.vercel.app/) |
| Mahil Gaila Chhath Puja | Cultural event platform | Live | [Visit](https://chathpujamahilgaila.vercel.app) |
| Lumora | Luxury e-commerce concept | Concept | [Visit](https://lumorain.vercel.app) |

Project data is maintained in [`src/data/projects.js`](src/data/projects.js). Additional projects can be added as objects in this array.

## Community Impact

The portfolio includes documentation of a Community Development Project conducted with the Rotary Club of Banga and Lovely Professional University from **27 June to 31 July 2026**.

The initiative includes school engagement, the Annapurna Project, uniform distribution to more than 300 children, plantation activities, memorial/community visits, and geotagged photographic documentation.

Community-impact content and media are organized in:

- [`src/data/Impact.js`](src/data/Impact.js)
- [`src/components/Communityimpact.jsx`](src/components/Communityimpact.jsx)
- [`src/components/Communityimpactpage.jsx`](src/components/Communityimpactpage.jsx)
- [`src/assets/images/community-impact/`](src/assets/images/community-impact/)

## Project Structure

```text
harsh-portfolio/
├── public/
│   ├── cv.pdf
│   ├── favicon.svg
│   ├── og.svg
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── assets/
│   │   └── images/
│   ├── components/
│   │   ├── Communityimpact.jsx
│   │   ├── Footer.jsx
│   │   ├── Navbar.jsx
│   │   ├── ProjectArt.jsx
│   │   ├── Seo.jsx
│   │   └── Sections.jsx
│   ├── data/
│   │   ├── certificates.js
│   │   ├── Impact.js
│   │   ├── projects.js
│   │   ├── services.js
│   │   └── site.js
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── Pages.jsx
│   ├── styles/
│   │   ├── community-impact.css
│   │   └── global.css
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm 9 or newer
- Git

### Installation

```bash
git clone https://github.com/harshjha08/harshjha_portfolio.git
cd harshjha_portfolio
npm install
```

### Run Locally

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### Production Build

```bash
npm run build
npm run preview
```

The production build is generated in `dist/`.

## Environment Variables

The contact form can use a Formspree-compatible endpoint.

Create a `.env.local` file in the project root:

```env
VITE_FORM_ENDPOINT=https://formspree.io/f/your-form-id
```

The endpoint is read in [`src/data/site.js`](src/data/site.js). If `VITE_FORM_ENDPOINT` is not set, the form falls back to the application's configured behavior.

Never commit private credentials or secret tokens to the repository.

## Content Management

| Content | File |
| --- | --- |
| Name, role, contact links, navigation, stack, education | [`src/data/site.js`](src/data/site.js) |
| Projects and case studies | [`src/data/projects.js`](src/data/projects.js) |
| Services | [`src/data/services.js`](src/data/services.js) |
| Certificates and credentials | [`src/data/certificates.js`](src/data/certificates.js) |
| Community impact | [`src/data/Impact.js`](src/data/Impact.js) |
| Global styles | [`src/styles/global.css`](src/styles/global.css) |
| Community-impact styles | [`src/styles/community-impact.css`](src/styles/community-impact.css) |

## Deployment

The project is optimized for deployment on Vercel:

1. Import the GitHub repository into Vercel.
2. Vite is detected automatically.
3. Set `VITE_FORM_ENDPOINT` in the Vercel environment settings if a contact form endpoint is used.
4. Deploy.

For another static host, set the build command to `npm run build`, the output directory to `dist`, and configure SPA fallback routing so routes such as `/about` and `/projects/:slug` are sent to `index.html`.

## Search and Social Sharing

The repository includes:

- Canonical URL metadata
- Open Graph metadata
- Twitter/X card metadata
- Person, website, profile, breadcrumb, and FAQ structured data
- `robots.txt`
- `sitemap.xml`
- Dynamic page titles and descriptions
- A browser fallback for unknown routes

Update domain and canonical URLs consistently when deploying under a new production domain.

## Education

- **Lovely Professional University** — BCA, Computer Applications (2025–2028)
- **Govt. Sen. Sec. School Mahil Gaila** — 12th, Humanities (March–April 2024)
- **Govt. Sen. Sec. School Mahil Gaila** — 10th (March–April 2022)

## Skills

- HTML5
- CSS3
- JavaScript
- React
- Responsive Web Design
- Java
- C
- C++
- Python
- Git and GitHub
- Vite
- Frontend Development
- UI/UX-oriented Web Design
- SEO-oriented Page Structure
- Vercel Deployment

## Development Guidelines

- Keep portfolio content in the relevant `src/data/*.js` file.
- Reuse existing components and styles where possible.
- Preserve responsive behavior for mobile, tablet, and desktop sizes.
- Keep accessible labels and semantic HTML when adding interactive elements.
- Optimize new images before placing them in `src/assets/`.
- Run a production build before opening a pull request.
- Do not commit secrets or environment-specific private values.

## Possible Enhancements

- Add project source-code links
- Add automated tests for routes and major components
- Add a working blog or project journal
- Add CMS-backed content management
- Add analytics and conversion tracking
- Improve and expand automated accessibility checks
- Add image optimization and lazy-loading conventions

## Contributing

This is primarily a personal portfolio repository. Suggestions and well-scoped improvements are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and test your changes.
4. Submit a pull request with a clear description.

## Contact

- **Email:** [hjha1289@gmail.com](mailto:hjha1289@gmail.com)
- **LinkedIn:** [linkedin.com/in/harshjha08](https://www.linkedin.com/in/harshjha08)
- **GitHub:** [github.com/harshjha08](https://github.com/harshjha08)
- **Portfolio:** [harshjhaportfolio-three.vercel.app](https://harshjhaportfolio-three.vercel.app/)
- **Location:** Banga, Punjab, India

---

<div align="center">

Designed and developed by **Harsh Jha**

</div>
