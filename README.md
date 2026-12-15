# EST Internship Hub + Survival Guide

One password-protected website with two sides: the **Internship Hub** (companies and the program) and the **Survival Guide** (first-internship help). Use the switch at the top right to move between them.

The design follows the *EST High School – Internship Booklet* (navy, green, orange and blue; leaf, circle and square shapes).

Files:
- `index.html` is the website (design and password lock). The page content is encrypted inside it.
- `content.json` is the written content of the **Survival Guide**.
- `companies.json` is the **Internship Hub** data:
  - `settings`: internship dates and attendance numbers.
  - `companies`: one block per company (name, field, quota, filled, address, url, mentor, notes, roles). `url` is the company webpage; leave it as an empty "" if there is none yet, and the link is hidden. `mentor` holds the mentor's `name`, `position` and `emails` (a list, so a mentor can have more than one email: `["a@x.com", "b@x.com"]`). These show on the card and on the company page, with a button that copies them. The icon on each card is chosen automatically from the `field`.
  - To show a company as **COMING SOON** (greyed out, cannot be opened), add `"comingSoon": true,` to its block. When its details are ready, delete that line and add its `mentor` and `roles`.
  - `program`: the text on the **About the Program** page (what the program is, notes, the 6-step flow, students' and company's roles, benefits, SHIELDTECH steps, how to apply). `flowByCompany` lists the step numbers marked "Facilitated by the internship company".
  - `contact`: the email, phone and address shown in the footer.
  - `pastPartners`: the "Companies that have supported our program" list, grouped by field.
- `.nojekyll` is an empty helper file for GitHub Pages. Keep it.

## Put it online with GitHub Pages (free)

1. Create a new **public** repository on GitHub, for example `est-hub`.
2. Upload all five files and click **Commit changes**.
3. Open **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After 1–2 minutes the site is at `https://YOUR-USERNAME.github.io/est-hub/`.

If you already have the site online, just upload the new `index.html`, `companies.json` and `content.json` over the old ones.

## Edit

Open `content.json` or `companies.json` on GitHub, click the pencil icon, change the text between the quotation marks, then **Commit changes**. To add a company, copy a whole `{ ... }` block (comma between blocks) and give it a new unique `id`. "Places left" is quota minus filled.
A missing comma or quotation mark breaks the file; if the site shows old text after you edit, check the JSON in an online validator. If a JSON file is broken or missing, the site uses the built-in copy.

## Password

The site asks for a password before opening. `index.html` is encrypted, so the text inside it cannot be read from the page source. After 3 wrong attempts the page locks until the next day (midnight, on that device's clock). This lock is stored in the visitor's own browser, so it slows down guessing but cannot stop someone who clears their browser data, uses another browser or device, or a private window. A new password needs a rebuilt `index.html`.
Important: `content.json` and `companies.json` are ordinary files in a public repository, so anyone who knows their address can read them. Do not put private information in them.
