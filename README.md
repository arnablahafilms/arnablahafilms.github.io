# Arnab Laha — website

Live at **https://arnablahafilms.github.io**

A plain static site hosted free on GitHub Pages:
`index.html` (design), `content/site.json` (all text and image choices), `img/` (pictures).

---

## Change images (no coding)

1. Go to **https://app.pagescms.org** and sign in with GitHub (account `arnablahafilms`).
2. The first time, allow the Pages CMS app on the repository `arnablahafilms.github.io`.
3. Open the repository → **Website**.
4. Find the picture, e.g. *Films → Searching for the Grandpa → Main frame*.
   Tap the image → **Upload** your file → **Save**.
5. Wait 1–2 minutes and refresh the website.

What each slot is:

| In the editor | Where it shows | Best size |
|---|---|---|
| Opening frames | Top of the home page, fading slideshow | widescreen, 2400–3000 px wide |
| Films → Main frame | Home page "Six films" and the top of that film's page | widescreen, 2400–3000 px wide |
| Films → Stills | The "Frames" grid on that film's page | widescreen, 2000–2600 px wide |
| Films → Poster | That film's page | upright 2:3, 1400–2000 px tall |
| Portrait | About section | upright 4:5, 1600–2000 px tall |
| Busan / Moscow photographs | Fellowships section | upright 4:5 |
| Commercial photographs | Tetris Studios section | upright 4:5 |
| Frames gallery | The contact sheet in "Frames" | widescreen |
| On set and at festivals | Below the contact sheet | upright 4:5 |

Save pictures as **JPG, quality 85–90** (usually 0.4–1.5 MB). Pictures are cropped to fit
their frame, so keep the important part near the centre.

The same editor also changes text: film descriptions, laurels, honours, press, journey and emails.

## Search engines (optional, once)
1. Go to https://search.google.com/search-console and add the property
   `https://arnablahafilms.github.io/` (choose "URL prefix").
2. Verify with the **HTML tag** method: copy the `<meta name="google-site-verification" …>` tag
   and ask Claude to add it, or add it yourself to `index.html` just after `<title>`.
3. In Search Console → **Sitemaps**, submit `sitemap.xml`.

## A custom domain later (optional)
If you buy `arnablaha.com`, add it in the repository's **Settings → Pages → Custom domain**,
add the DNS records GitHub shows at your domain seller, and tick **Enforce HTTPS**.
Then the address in `index.html` (canonical and og tags), `robots.txt` and `sitemap.xml`
should be changed to the new domain.

## Files
- `.pages.yml` — what the editor can change.
- `content/site.json` — the content itself.
- `404.html` — not-found page. `robots.txt`, `sitemap.xml` — for search engines.
- `img/og.jpg` — the picture shown when the link is shared on WhatsApp, LinkedIn, etc.
- `email-signature.html` — an email signature in the site’s style.
