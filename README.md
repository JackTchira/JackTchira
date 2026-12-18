# Jack Tchira — Portfolio

A standalone, static portfolio website. There is no backend, package installation, build step, ChatGPT dependency, or external font service.

## Preview locally

Unzip the archive. Double-click `index.html` to open Home in a browser. Projects, the precomputed optimization dashboard, and the local résumé/report PDFs use relative links and work directly from the folder. The published research paper and LinkedIn require internet access.

## Publish free with GitHub Pages

1. Sign in at github.com. Create a public repository. For your GitHub account's main site, name it exactly `YOUR-USERNAME.github.io` using your actual GitHub username.
2. Upload all contents of this folder to the repository root (not the folder itself). Keep the `assets/` directory and file names intact.
3. Open the repository's **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, and save.
4. Once published, your user website will be at `https://YOUR-USERNAME.github.io/`. For a normal project repository, the address will include the repository name.
5. Edit the HTML or replace files in the repository to update the website. GitHub Pages deploys the changes.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Edit

- `index.html`: homepage
- `projects.html`: project gallery, papers and project details
- `style.css`: typography, colors and layout
- `assets/`: pictures, figures, résumé and research report

The résumé is the public-safe version with personal email and phone removed; the LinkedIn URL remains. JPT Productions is represented by its supplied company logo and a short description. The solar research links directly to the journal-hosted PDF. The optimization dashboard displays 210 precomputed offline scenarios; it is not a live Python solver. The two university reports retain their original university contact information.
