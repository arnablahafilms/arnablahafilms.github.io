# Arnab Laha — website

Live at **https://arnablahafilms.github.io**

A plain static site hosted free on GitHub Pages:
`index.html` (design), `content/site.json` (all text and image choices), `img/` (pictures).

---

## Change a photo (easiest way)

Bookmark **https://arnablahafilms.github.io/edit/** on your phone.

**First time on a phone (about 2 minutes):** the page shows three steps. Tap **Open GitHub**, choose
*Only select repositories* → `arnablahafilms.github.io`, tap **Generate token**, copy the key
(it starts with `github_pat_`) and paste it into the page. The key stays on that phone only; don't share it.

**Every time:** open the page → tap a section → tap the photo → **Choose new photo** → **Save to website**.
The page shrinks the photo to the right size by itself, and the website updates in about a minute.
If a photo is used in several places, you choose *Everywhere* or *Only here*.

---

## Change texts (and add or remove items)

Bookmark **https://app.pagescms.org** on your phone or laptop.

**First time only**
1. Open app.pagescms.org → **Sign in with GitHub** (account `arnablahafilms`).
2. When asked, **install / allow** Pages CMS for the repository `arnablahafilms.github.io`.
3. Open that repository. Tap **Website**.

**Every time**
1. Open app.pagescms.org → your repository → **Website**.
2. Sections are numbered in the same order as the website:
   1 Main texts and headings · 2 Opening frames · 3 Laurels · 4 Selected films · 5 Manchester ·
   6 Films · 7 Fellowships · 8 Honours · 9 Festivals · 10 About · 11 Commercial ·
   12 Frames gallery · 13 On set · 14 Journey · 15 Press · 16 Contact details.
3. **To replace a picture:** use the photo page above instead; it is simpler and sizes the photo for you.
4. **To change text:** tap in the box and type.
5. **To add something** (a film, a press article, a photo): use the **+ Add** button under that list.
   **To remove:** use the item's menu (⋯) → Remove. **To reorder:** drag the item.
6. Tap **Save** at the top. Wait 1–2 minutes, then refresh the website.

**Small formatting in longer texts**
- Italic film title: `*The Horse from Heaven*`
- Bold: `**word**`
- Link: `[Saranghae](#saranghae)` or `[Instagram](https://instagram.com/_filmguy_)`
- New paragraph: leave an empty line.

If something looks wrong after saving, open **History** in Pages CMS and restore the previous version.

### Picture sizes for sharp results

| In the editor | Where it shows | Best size |
|---|---|---|
| Opening frames | Top of the home page slideshow | widescreen, 2400–3000 px wide |
| Films → Main frame | Home page "Six films" and the top of the film's page | widescreen, 2400–3000 px wide |
| Films → Stills | The frames grid on the film's page | widescreen, 2000–2600 px wide |
| Films → Poster | The film's page | upright 2:3, 1400–2000 px tall |
| About → Portrait | About section | upright 4:5, 1600–2000 px tall |
| Fellowships → Photographs, Commercial → Photographs, On set | Photo rows | upright 4:5 |
| Frames gallery | Contact sheet | widescreen |

Save pictures as **JPG, quality 85–90** (usually 0.4–1.5 MB). Pictures are cropped to fit
their frame, so keep the important part near the centre.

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
