# Jose Victor Siong | Portfolio

> A personal portfolio for showcasing web, Java, and C projects, technical skills, experience, and education.

**Live website:** [lemon-frog.github.io/portfolio](https://lemon-frog.github.io/portfolio/)

[![Astro](https://img.shields.io/badge/Astro-7.4.14-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=323330)](https://developer.mozilla.org/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Deployed-222222?style=for-the-badge&logo=github&logoColor=white)](https://pages.github.com/)
[![License](https://img.shields.io/badge/License-Unspecified-lightgrey?style=for-the-badge)](#license)

This is my personal developer portfolio, built with Astro and published on GitHub Pages. It presents selected projects, development skills, work experience, education, certifications, extracurricular activities, and a direct contact form.

## Highlights

- Interactive, responsive frog-themed portfolio design
- Project filtering across web, Java, C, and other categories
- Horizontal project cards with detailed project dialogs
- Live and completed project status indicators
- Animated hero illustration with frog and pond interactions
- Experience, education, certification, and activity sections
- Formspree-powered contact form
- Accessible navigation, skip link, focus states, and reduced-motion support
- Structured Person schema metadata for search engines

## Featured Projects

| Project | Category | Status |
| --- | --- | --- |
| [StockTrail](https://github.com/Lemon-frog/StockTrail) | PHP inventory management | Completed |
| [BookIT](https://github.com/Lemon-frog/BookIT) | Java desktop library system | Completed |
| [Mars Outpost](https://github.com/Lemon-frog/Nasa_Trainer) | Browser resource-management game | Live |
| [Digital Courting](https://github.com/Lemon-frog/DIgital-Courting) | Interactive illustrated story | Live |
| [JobQuest](https://github.com/Lemon-frog/JobQuest) | Applicant tracking platform | Completed |
| [Froglabs Inc.](https://github.com/Lemon-frog/Froglabs-Inc.) | PHP e-commerce application | Completed |
| [Bogart Bites](https://github.com/Lemon-frog/Bogart-Bites) | Restaurant ordering system | Completed |
| [Genesis Pod](https://github.com/Lemon-frog/Genesis-Pod) | Medical cradle concept showcase | Live |
| [Kero-Kero](https://github.com/Lemon-frog/Kero-Kero) | Promotional plush landing page | Live |
| [Rock-Paper-Scissors + Fire](https://github.com/Lemon-frog/Rock-Paper-Scissors-Fire.) | Java Swing game | Completed |

## Technology

- Astro 7
- HTML5
- CSS
- Vanilla JavaScript
- TypeScript syntax within Astro pages
- Google Fonts
- Formspree
- GitHub Pages

## Project Structure

```text
.
├── public/
│   ├── *.png, *.jpg          # Project screenshots and certificates
│   ├── favicon.svg
│   └── favicon.ico
├── src/
│   └── pages/
│       └── index.astro       # Portfolio content, layout, and interactions
├── astro.config.mjs          # GitHub Pages base path configuration
├── package.json
├── package-lock.json
└── README.md
```

## Run Locally

### Prerequisites

- Node.js 22.23.4 or newer
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/Lemon-frog/portfolio.git
cd portfolio
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open:

```text
http://localhost:4321/portfolio/
```

## Available Commands

| Command | Action |
| --- | --- |
| `npm run dev` | Start the Astro development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run astro -- --help` | Display Astro CLI options |

## Customization

Portfolio content is stored near the top of `src/pages/index.astro`.

- Update `profile` with your name, role, links, and contact details.
- Edit `about` and `currentlyLearning`.
- Add or remove projects in `allProjects`.
- Update `skills`, `education`, `experience`, `activities`, and `certifications`.
- Replace screenshots in `public/`.
- Configure the Formspree endpoint in `profile.formEndpoint`.
- Update the site URL and metadata in `profile.siteUrl` and the page head.

Project cards display automatically after they are added to `allProjects`. Entries with a summary beginning with `TODO` are hidden from the portfolio.

## Deployment

The Astro configuration uses a `/portfolio` base path for GitHub Pages:

```js
base: '/portfolio'
```

Build the production site:

```bash
npm run build
```

Deploy the contents of `dist/` to the repository's GitHub Pages environment. For a standard GitHub Pages deployment, configure the repository to use GitHub Actions or deploy the generated files to the `gh-pages` branch.

## Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run `npm run build`.
5. Open a pull request with a clear description.

## License

No license has currently been specified. Please contact the repository owner before reusing or redistributing this project.

## Author

Created by [Lemon-frog](https://github.com/Lemon-frog).
