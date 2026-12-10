# MailSlot website (support + privacy)

Plain static pages, no build step, no analytics, no cookies, no third-party fonts or scripts. Apple needs a **Privacy
Policy URL** and a **Support URL**; these provide both. English and Spanish pages:
`index.html`/`es.html`, `privacy.html`/`privacidad.html`, `support.html`/`soporte.html`.

**Live at https://jmoser130.github.io/mailslot/** once published (GitHub repo JMoser130/mailslot, **not yet created**).
- Privacy Policy URL: https://jmoser130.github.io/mailslot/privacy.html
- Support URL: https://jmoser130.github.io/mailslot/support.html
- Marketing URL (optional): https://jmoser130.github.io/mailslot/

Support email: support.vvdh@gmail.com.

The privacy pages are converted word for word from `../legal/PRIVACY_POLICY.md` and `../legal/PRIVACY_POLICY.es.md`
(without the drafting-notes comment). When the policy changes, regenerate or edit both pages and update the "Last
updated" date. The "Consumer Health Data Privacy Policy" link in each footer points to the section ids
`privacy.html#consumer-health` and `privacidad.html#datos-salud-consumidor` (required by Washington law; keep the
exact link text).

Before publishing: the policy still contains two `[VERIFY ON DEVICE ...]` notes (section 9, "The free-allowance count
in iCloud"). Resolve them in the md files and both pages first.

## Free hosting with GitHub Pages (~10 min)
1. Create a new **public** repository named `mailslot` under the JMoser130 account.
2. Upload everything in this folder (Add file → Upload files).
3. Repository **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)` → Save.
4. After a minute the site is at `https://jmoser130.github.io/mailslot/`.

Any other host works too (your own domain, Netlify, Cloudflare Pages): just upload the files.

After the app is approved: swap the "Coming soon" note on `index.html` and `es.html` for Apple's official
"Download on the App Store" badge (developer.apple.com/app-store/marketing/guidelines) and add the
`apple-itunes-app` meta tag described in the comment in each page's `<head>`.
