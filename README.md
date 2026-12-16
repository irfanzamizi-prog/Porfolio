# Irfan Muhaimin — Developer Portfolio

Personal portfolio website built as a single-file, zero-dependency static site (`index.html`) using HTML, Tailwind CSS (CDN), and vanilla JavaScript.

## Live Hosting (GitHub Pages)
1. Upload `index.html` and `README.md` to your GitHub repository (e.g., `irfanzamizi-prog.github.io` or `portfolio`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** → `main` → `/ (root)` and click **Save**.
4. Your site will be live at `https://irfanzamizi-prog.github.io/` (or `/<repo-name>/`).

## Updating Links & Contact Form
Open `index.html` and edit `SITE_CONFIG` near the top of the `<script>` tag:
- `publicEmail`: Your public email address (leave `""` to keep hidden)
- `linkedinUrl`: Your LinkedIn profile URL
- `fastworkUrl`: Your Fastwork profile URL
- `resumeUrl`: Link to your CV/Resume PDF
- `web3formsAccessKey`: Paste your free Web3Forms access key to receive contact form messages directly in your email inbox
- `formspreeEndpoint`: Optional Formspree endpoint fallback
