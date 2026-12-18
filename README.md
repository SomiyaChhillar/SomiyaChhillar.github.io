# Personal Website

A simple, professional personal site for GitHub Pages. Plain HTML + CSS, no build step.

## Customize

1. **Photo** — replace `profile.svg` with your picture (e.g. `profile.jpg`), then update the
   `<img src="profile.svg" ...>` line in `index.html` to match the new filename.
   A square photo looks best.
2. **Bio, talks, awards, papers** — every placeholder in `index.html` is marked with
   `[square brackets]`. Replace them with your own content.
3. **Links** — update the email, GitHub, Google Scholar, and LinkedIn links in the sidebar.
   Add a `cv.pdf` file next to `index.html` if you want the CV link to work.

## Publish on GitHub Pages

1. Create a new GitHub repository named `YOURUSERNAME.github.io`
   (replace `YOURUSERNAME` with your actual GitHub username).
2. Push these files to the `main` branch of that repository:

   ```bash
   git init
   git add .
   git commit -m "Add personal website"
   git branch -M main
   git remote add origin https://github.com/YOURUSERNAME/YOURUSERNAME.github.io.git
   git push -u origin main
   ```

3. In the repository settings, go to **Pages** and confirm the source is the `main` branch.
4. Your site will be live at `https://YOURUSERNAME.github.io` within a couple of minutes.
