# linkupsoftware.net

The Link Up Software website: plain static HTML and CSS, no build step.

| URL | File | Used for |
|-----|------|----------|
| https://linkupsoftware.net/ | `index.html` | Company home page (Apple's organization enrollment wants one) |
| https://linkupsoftware.net/oakstrong | `oakstrong.html` | Oakstrong page and **Support URL** in App Store Connect |
| https://linkupsoftware.net/oakstrong/privacy | `oakstrong/privacy.html` | **Privacy Policy URL** in App Store Connect, and the app's in-app link |
| https://linkupsoftware.net/iron-squire/ and `/iron-squire/privacy/` | `iron-squire/…/index.html` | Redirects: the app was called Iron Squire until December 2026. Keep them for old links. |

GitHub Pages serves `name.html` at `/name`, so page addresses don't need a trailing slash. Link to them without one (`/oakstrong`, not `/oakstrong/`).

Preview locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000. The local server needs the `.html` on the end (http://localhost:8000/oakstrong.html); GitHub Pages doesn't.

## Hosting (GitHub Pages)

1. Push this folder to a **public** GitHub repo (free GitHub Pages needs a public repo; the site is public anyway).
2. Repo › Settings › Pages: deploy from the `main` branch, root folder. The `CNAME` file sets the custom domain to `linkupsoftware.net`.
3. At the domain's DNS provider, add:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` for `www` → `linkupsoftware.github.io`
   
   Leave the Proton Mail records (`MX`, the `TXT` verification/SPF/DMARC records and the DKIM `CNAME`s) as they are: the website records don't touch them.
4. Once GitHub shows the domain as verified, tick **Enforce HTTPS**.
5. Optional but recommended: verify the domain in your GitHub account settings (Settings › Pages › Add a domain) so nobody else can point a Pages site at it.
