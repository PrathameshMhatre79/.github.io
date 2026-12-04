GITHUB PAGES QUICK START — SNEHA BIRTHDAY WEBSITE

EASIEST SETUP (no base-path changes needed):
1. Sign in to GitHub.
2. Create a NEW PUBLIC repository named exactly: YOUR-GITHUB-USERNAME.github.io
   Replace YOUR-GITHUB-USERNAME with your actual GitHub username.
3. Extract this ZIP on a computer.
4. Upload the CONTENTS of the Sneha_Birthday_Unlock_Website folder to the repository root (not the outer folder itself).
   Make sure app/, public/, package.json, next.config.ts and .github/ are at the root.
5. Commit the files to the main branch.
6. Open repository Settings > Pages.
7. Under Build and deployment > Source, select GitHub Actions.
8. Open Actions and wait for “Deploy Sneha Birthday Website to GitHub Pages” to finish successfully.
9. Your site URL will be https://YOUR-GITHUB-USERNAME.github.io/

The included workflow installs dependencies, runs the Next.js static export build, and deploys the generated out/ folder.

IMPORTANT:
- The repository must be PUBLIC for GitHub Free Pages.
- The website and photo assets will be publicly accessible. Do not upload private photos you do not want public.
- Add licensed music to public/audio/romantic-instrumental.mp3 if desired.
- Test the countdown and unlock before sharing.
- This is a static client-side date lock, not a security lock; the images are public files once deployed.
