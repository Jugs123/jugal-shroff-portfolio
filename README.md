# Jugal Shroff — Portfolio

Static portfolio website highlighting cybersecurity engineering experience, published AI security research papers (with PDFs), BinSight, certifications, and contact details.

## Deploy to Cloudflare Pages (`*.pages.dev`)

Cloudflare Pages works with **private** GitHub repositories and provides a `*.pages.dev` URL that previews cleanly on LinkedIn and GitHub.

### Option 1: Connect to Git (Recommended — Auto-deploys on push)
1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create**.
2. Select the **Pages** tab → **Connect to Git**.
3. Authorize GitHub and select **`Jugs123/jugal-shroff-portfolio`** (works even if the repo is private).
4. Configure build settings:
   - **Production branch**: `main`
   - **Framework preset**: `None`
   - **Build command**: *(leave blank)*
   - **Build output directory**: `/` *(or `.`)*
5. Click **Save and Deploy**. Your site will be live at `https://<project-name>.pages.dev`.

### Option 2: Direct Upload (No Git required)
1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Name your project and upload the `jugal-shroff-portfolio` folder.
3. Click **Deploy site**.
