# Biodiversity Reporting Fellowship

This is a static website built with HTML, CSS, and JavaScript. It has no build step or runtime dependencies.

## Deploy with Vercel

### Deploy directly from this folder

This method does not require Git or a GitHub repository.

1. Install Node.js (LTS) on your computer.
2. Open a terminal in this project folder.
3. Run `npx vercel` and follow the prompts to sign in and create/link a Vercel project. This creates a preview deployment.
4. When you are ready to publish it, run `npx vercel --prod`.

For future updates, edit the files, preview them locally, and run `npx vercel --prod` again.

### Deploy from Git

1. Put this project in a Git repository and push it to GitHub, GitLab, or Bitbucket.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Keep the project root as the **Root Directory** and choose **Other** as the **Framework Preset** if prompted.
4. Leave the **Build Command** and **Output Directory** unset; the site files are served directly from the project root.
5. Select **Deploy**. Future pushes to the connected branch deploy automatically.

Vercel will serve `index.html` at the site root. The `vercel.json` configuration enables clean URLs and disables trailing slashes.
The `.vercelignore` and `.gitignore` files keep backups and reference PDFs out of deployments and Git. Original HEIC photos are also excluded from deployment; browser-compatible JPEG copies are used in the gallery.
