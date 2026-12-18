# Briser le silence — Vercel-ready static site

A streamlined single-page HTML presentation about school bullying. The repeated static overview of the five axes has been removed; the interactive five-axis explorer remains the main place to read the detailed content. Other activities, navigation, customization, notes, and print features are preserved.

## Deploy with Vercel

1. Extract this folder or upload its contents to a Git repository.
2. In Vercel, choose **Add New → Project** and import the repository (or use the Vercel CLI from this folder).
3. Set **Framework Preset** to **Other**.
4. Leave **Build Command** and **Output Directory** empty. `index.html` is at the project root.
5. Deploy.

The page uses Tailwind CSS from `cdn.tailwindcss.com` and Google Fonts, so those external services must be reachable by visitors.
