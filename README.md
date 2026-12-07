# Hearth: wellness spa & fitness studio for motherhood

A one-page website with a built-in visual CMS and WhatsApp booking. Plain HTML, CSS and JavaScript, with no build step.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The website: hero, about, journey, services, pricing, letter to moms, footer |
| `content.js` | All text, prices, images, contact details and social links |
| `admin.html` | The CMS. Open `your-site.netlify.app/admin.html` |
| `images/` | Photos used on the site |
| `404.html` | Page shown for addresses that don't exist |
| `favicon.svg` | Browser tab icon |
| `netlify.toml` | Netlify settings (no build, keeps the CMS out of Google) |

## Before launch, replace the sample details
In the CMS:
- **Brand & booking**: add the WhatsApp number. Booking stays off until you do.
- **Pricing**: the three memberships and their prices are samples.
- **Footer & contact**: address, opening hours, email and social links are samples.

## Put it online
1. Create a new GitHub repository (for example `hearth`).
2. Upload **everything inside this folder** so `index.html` sits at the top level of the repo.
3. On Netlify: **Add new site → Import an existing project → GitHub →** pick the repo.
   Leave the build command empty and the publish directory as `.`
4. Optional: connect a custom domain in Netlify under **Domain management**.

## Edit the site
Open `/admin.html` on the live site, click **GitHub settings** once and paste a fine-grained
token (GitHub → Settings → Developer settings → Fine-grained tokens → this repo only →
Contents: Read and write). Then **Publish** saves your changes to GitHub and Netlify updates
the site in about a minute.

## Fonts
Fraunces (headings), Manrope (body), Geist Mono (buttons and labels) and Caveat (the letter),
all from Google Fonts.
