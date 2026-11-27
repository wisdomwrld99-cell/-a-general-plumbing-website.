# A-General Plumbing & Sewer Service Website

A responsive static website redesign for A-General Plumbing & Sewer Service.

## Preview
The website is built as a single self-contained `index.html` file. CSS and JavaScript are embedded in the page.

## Publish with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow in `.github/workflows/pages.yml` will publish the site after it runs.
4. Open the Pages URL shown in repository settings when deployment completes.

## Before launch
- The enquiry form currently opens the visitor's email app and does not submit to a server.
- Add the company's verified enquiry email to the `CONTACT_EMAIL` constant in `index.html` before launch.
- Images are representative stock images, not verified photos of A-General projects.
