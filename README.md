# Jugal Shroff - Portfolio

**Live Site:** [https://jugal-shroff-portfolio.netlify.app/](https://jugal-shroff-portfolio.netlify.app/)

Static portfolio website highlighting cybersecurity engineering experience, published AI security research papers (with PDFs), BinSight, certifications, and contact details.

## Deploy to Cloudflare Pages (`*.pages.dev`)

Cloudflare Pages works with **private** GitHub repositories and provides a `*.pages.dev` URL that previews cleanly on LinkedIn and GitHub.

### Option 1: Connect to Git (Recommended - Auto-deploys on push)
1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** (or **Create an application**).
2. Connect GitHub and select **`Jugs123/jugal-shroff-portfolio`** (works even if the repo is private).
3. On the **Set up your application** screen:
   - **Project name**: e.g., `jugal-shroff-portfolio`
   - **Build command**: *(leave blank)*
   - **Deploy command**: *(leave default / blank for static assets)*
   - **Enable Preview builds**: Optional (keep on if you want branch previews)
   - **Protect with Cloudflare Access**: Leave **OFF** (so your portfolio is public)
   - **Advanced settings → Root directory / Assets directory**: `/` *(or `.`)*
4. Click **Save and Deploy**.

### Option 2: Direct Upload (No Git required)
1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Name your project and upload the `jugal-shroff-portfolio` folder.
3. Click **Deploy site**.
