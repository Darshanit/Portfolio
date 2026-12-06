# Darshan Sivakumar · Portfolio

A single-page portfolio: `index.html` holds all the HTML, CSS and JavaScript. There is no build step.
Fonts load from Google Fonts.

## Run locally
Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000   # then visit http://localhost:8000

## Deploy on Render (static site, free)

### Option A: Blueprint (uses render.yaml)
1. Create a new GitHub repository and push these three files to it (`index.html`, `render.yaml`, `README.md`).
2. In the Render dashboard choose **New > Blueprint**, connect the repository and confirm.
3. Render reads `render.yaml`, creates the static site `darshan-portfolio` and gives you a URL ending in `.onrender.com`.

### Option B: Static Site form
1. Push the files to a GitHub repository.
2. In Render choose **New > Static Site** and pick the repository.
3. Set **Build Command** to `echo "No build step"` and **Publish Directory** to `.`
4. Click **Create Static Site**.

Every push to the main branch redeploys automatically.
To use your own domain, open the site in Render, go to **Settings > Custom Domains**, and follow the DNS steps.
