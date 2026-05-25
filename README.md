# MainStreet Prototype

Static HTML prototype for a small-business social network concept. The app is built as separate HTML mockup screens connected through `index.html`, so it can be opened locally or published with GitHub Pages.

## Screens

- `index.html` - Main prototype shell
- `walk_mainstreet.html` - Walk Down MainStreet storefront browsing
- `mainstreet_feed.html` - Feed
- `mainstreet_circle.html` - Local Circle and My Circle
- `Mainstreet_Recomendation.html` - Growth Partners page
- `Mainstreet_messaging Page.html` - Messages page
- `mainstreet_signup.HTML` - Signup flow
- `profile.html` - Member and personal profile mockups

Some filenames include spaces or uppercase letters because the mockup began as separate standalone files. Keep the linked filenames exactly as-is when uploading to GitHub.

## Run Locally

Open `index.html` directly in a browser.

If you prefer a local server, run one from this folder:

```powershell
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Publish On GitHub Pages

1. Create a new GitHub repository.
2. Upload every file in this folder to the repository root.
3. Go to `Settings` -> `Pages`.
4. Under `Build and deployment`, set source to `Deploy from a branch`.
5. Select the `main` branch and `/root`.
6. Save. GitHub will publish the site from `index.html`.

See `GITHUB_UPLOAD_CHECKLIST.md` for the exact file list to upload.

## Notes

- This is a static prototype. There is no backend or build step.
- Signup data is stored in browser `localStorage` for demo purposes.
- External fonts are loaded from Google Fonts.
- Icons use Tabler icon class names in the markup; if icons do not appear in a browser, add the Tabler Icons stylesheet or replace them with inline text/icons.
