# Economist Portfolio Website

A personal academic portfolio website for GitHub Pages.

## Project Structure

- `index.html` — Main webpage
- `styles.css` — Styling
- `script.js` — Navigation and scroll animations
- `.github/workflows/deploy.yml` — GitHub Actions workflow for automatic deployment

## Getting Started

1. **Clone the Repository**
   ```bash
   git clone https://github.com/DongboShi/personal_webpage.git
   cd personal_webpage
   ```

2. **Customize Content**
   - Edit `index.html` to update your personal information, research, teaching, and CV sections.
   - Edit `styles.css` to adjust the visual design.

3. **Preview Locally**
   Open `index.html` directly in a browser, or use a local server:
   ```bash
   python3 -m http.server 8080
   ```
   Then visit `http://localhost:8080` in your browser.

## Deploying to GitHub Pages

This repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that automatically deploys to GitHub Pages on every push to the `main` branch.

### Setup Steps

1. Push your changes to the `main` branch:
   ```bash
   git add .
   git commit -m "Update portfolio content"
   git push origin main
   ```

2. In your GitHub repository, go to **Settings** → **Pages**:
   - Under **Source**, select **GitHub Actions**.

3. The workflow will run automatically and deploy your site to:
   ```
   https://DongboShi.github.io/personal_webpage
   ```

## Additional Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)