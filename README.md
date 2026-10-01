# RecipeFlow

A polished recipe discovery app built with vanilla HTML, CSS, and JavaScript.

## Features
- Search recipes by ingredient, cuisine, or dish
- Quick category browsing
- Ingredient pantry tool
- Recipe details modal with ingredients and instructions
- Favorites management
- Weekly meal planning
- Shopping list tracking
- Dark mode and profile settings
- Static hosting compatible with GitHub Pages

## Tech Stack
- HTML5
- CSS3
- JavaScript
- MealDB API
- Font Awesome icons

## Local Run
Open `index.html` directly in a browser, or serve the folder locally with any static file server.

Example:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## GitHub Pages Deployment
This project is set up for GitHub Pages deployment via GitHub Actions.

1. Push this repository to GitHub.
2. Go to GitHub repository settings.
3. Open `Pages`.
4. Set the source to `GitHub Actions`.
5. The workflow in `.github/workflows/deploy-pages.yml` will publish the site automatically.

## Project Structure
```text
.
├── index.html
├── README.md
├── .github/
│   └── workflows/
│       └── deploy-pages.yml
├── .gitignore
├── .nojekyll
└── assets/ (optional future additions)
```

## Portfolio Notes
RecipeFlow demonstrates a clean single-page app experience, responsive UI design, API integration, and static deployment readiness for a portfolio.
