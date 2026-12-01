# ReviewTheBlanket.com

One-page review and media hub for Pure Country Weavers and Photo Weavers. Plain HTML/CSS/JS, no build step.

## Before launch
- Replace everything marked with a red dashed outline / "Placeholder" tag with real content.
- Review wall: either paste real reviews into the sample cards, or delete them and embed your review platform's widget (Judge.me, Okendo, Yotpo).
- Keep the blue ownership banner at the top and the "About this site" footer. The FTC consumer review rule (16 CFR 465.6) bars presenting a company-run site as an independent review site.
- Show reviews of every star rating. Label paid or gifted creator content.

## Hosting on GitHub Pages
1. Repo Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
2. Preview URL: https://gregoryjdriskell-lab.github.io/reviewtheblanket/ (works once Pages is on). When the domain is ready, add a `CNAME` file containing `reviewtheblanket.com`.
3. At your domain registrar, add DNS records for GitHub Pages (A records for the apex domain, CNAME for `www` → `<user>.github.io`).
4. Back in Settings → Pages, tick "Enforce HTTPS" once the certificate is issued.
