# OCT Engineering – company website

Static website for **OCT Engineering Limited**, a New Zealand structural engineering consultancy offering machine learning, structural engineering integration, harness development and full design-cycle delivery from brief to IFC drawings and construction.

It uses the same design system as the OCT Scan site: a graphite and grey palette with orange highlights, Space Grotesk and Inter fonts, and the Grid logo mark.

## Pages

| File | Content |
|---|---|
| `index.html` | Home: positioning, three core capabilities, design-cycle summary, client types |
| `services.html` | Machine learning, structural integration, harness development, design delivery |
| `design-cycle.html` | Seven-stage timeline from brief to IFC and construction, plus quality assurance |
| `projects.html` | Project experience (template cards: replace with real projects) |
| `team.html` | Staff profiles (placeholders: replace with real people) and memberships |
| `contact.html` | Enquiry form and contact details |
| `assets/style.css` | Shared styles |
| `assets/logo-mark.svg` | Logo mark |

There's no build step. It's plain HTML and CSS.

## Before going live

- [ ] Replace every `[placeholder]`: names, phone, address, NZBN, GST and project clients.
- [ ] Add real staff and project photos (with permission).
- [ ] Set up a Formspree (or Netlify Forms) endpoint and replace `YOUR_FORM_ID` in `contact.html`.
- [ ] Register the domain (e.g. `octengineering.co.nz`) and set up email.
- [ ] Only list qualifications, memberships and software you actually hold or use.

## Hosting

- **GitHub Pages** (the repo must be public on a free plan): Settings → Pages → deploy from `main`, root folder.
- **Netlify / Cloudflare Pages** (works with private repos): import the repo, leave the build command empty, and set the publish directory to the repo root.
