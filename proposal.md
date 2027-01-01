# Dot Bookstore: Website Overhaul Proposal

**Author:** Ahmed Osama · Group 1 · January 1, 2027  
**Live Audited Site:** [https://ahmed19897.github.io/dot-bookstore-page/](https://ahmed19897.github.io/dot-bookstore-page/)

---

## 1. Today's site

Today's live Dot Bookstore page (`index.html` and `style.css` on GitHub Pages) is a minimal static placeholder containing only a hero banner (`<header class="hero">`), an empty `<main>` container, and a footer. It has no searchable book catalogue, no "Notify me" lead-capture form, and no dynamic inventory updates. From our live Mobile Lighthouse audit, three immediate problems stand out:

1. **Missing Meta Description (SEO — `index.html`):** The `<head>` lacks a `<meta name="description">` tag, reducing search snippet quality on Google.
2. **Console 404 Error for Missing Favicon (Best Practices — `/favicon.ico`):** Browsers request `/favicon.ico` on every visit and log a `404 Not Found` error in the console.
3. **Render-Blocking CSS & High Total Blocking Time (Performance — `style.css`):** Loading `style.css` blocks first render and the mobile audit recorded a `490 ms` Total Blocking Time (`Performance: 88`).

---

## 2. Lighthouse audit

The table below summarizes our Mobile Lighthouse 13.6.0 audit of `https://ahmed19897.github.io/dot-bookstore-page/` (run in Chrome Incognito):

| Category | Score | Top Finding | Proposed Fix |
| :--- | :---: | :--- | :--- |
| **Performance** | **88** | Render-blocking `style.css` & Total Blocking Time (`490 ms`) | Inline critical hero CSS, defer non-critical assets, and compress future book cover images (WebP + `loading="lazy"`). |
| **Accessibility** | **100** | Passes on the empty skeleton, but `<main>` has no interactive UI yet | Maintain `100` when adding the catalogue & form by enforcing `alt` text, `<label>` pairs, keyboard focus, and >= 4.5:1 contrast. |
| **Best Practices** | **96** | Browser console error: `404 Not Found` for `/favicon.ico` | Add a lightweight SVG/ICO favicon and link it via `<link rel="icon">` in `index.html`. |
| **SEO** | **90** | Document does not have a `<meta name="description">` tag (`index.html`) | Add a concise, keyword-rich `<meta name="description">` tag and semantic headings in `index.html`. |

![Lighthouse scores](images/lighthouse-before.png)

---

## 3. Goals

1. **Performance 95+ on Mobile:** Keep Largest Contentful Paint (LCP) under `1.5 s` and Total Blocking Time (TBT) under `150 ms` even after adding book cover imagery and the searchable catalogue.
2. **Accessibility 100 & Best Practices 100:** Achieve zero console errors (including fixing `/favicon.ico`), enforce HTTPS everywhere, and pass all WCAG contrast and `alt`-text checks on every new component.
3. **SEO 100 & Functional Lead Capture:** Add complete metadata (`<meta name="description">`, semantic landmarks) and ship a working, mobile-friendly "Notify me" form (`POST /api/leads`) with `99%+` successful lead delivery.

---

## 4. Proposed site

Dot Bookstore's new site should use a **hybrid approach**—combining static pages for unchanging content with a full-stack web application for interactive business workflows:

* **About Page & Store Info (Static):** Served as lightweight HTML/CSS (or statically generated) because store history, Cairo address, and opening hours rarely change and benefit from instant CDN delivery.
* **Searchable Book Catalogue (Full-Stack — Front End + API + Database):** Requires a database of titles, authors, and live stock status exposed via a `GET /api/books` endpoint so customers can search and filter accurately without manual HTML edits.
* **"Notify me" Restock Form (Full-Stack — Front End + API + Database):** Requires a secure `POST /api/leads` endpoint over HTTPS to validate and save customer emails to a database so the sales team can view (`GET`), mark contacted (`PATCH`), and remove unsubscribed users (`DELETE`).

---

## 5. Tools

* **Front End:** Semantic HTML5, mobile-first CSS3 (Flexbox for navbars, CSS Grid for the book catalogue), and JavaScript (`fetch` API for search and form submission).
* **Back End & Database:** Node.js (Express) or ASP.NET Core REST API backed by PostgreSQL to store `books` and `leads` tables cleanly.
* **Hosting & Workflow:** GitHub Pages for static prototypes/docs, a cloud PaaS (such as Railway or Render) with automatic HTTPS for the API + database, and Chrome Lighthouse + Postman for verification.

---

## 6. Plan

* **Phase 1 — Foundation & Mobile UI:** Fix all current Lighthouse issues (`<meta name="description">`, favicon, critical CSS), finalize mobile-first Figma layouts, and ship the responsive homepage and About page.
* **Phase 2 — Database & REST API:** Build the PostgreSQL schema (`books`, `leads`) and REST endpoints (`GET /api/books`, `POST /api/leads`, authenticated `GET`/`PATCH` for sales, and `DELETE` for unsubscribe), verified end-to-end with Postman tests.
* **Phase 3 — Interactive Catalogue & "Notify me" Launch:** Connect the front end to the live API for real-time search and restock sign-ups, run a final Mobile Lighthouse audit confirming all goals, and launch over HTTPS.

---

## 7. How we work

The team uses a **branch-and-pull-request workflow** on GitHub so multiple developers can work in parallel without overwriting each other's code:

* **`main` is protected:** No one pushes directly to `main`; `main` always reflects deployable code.
* **Short-lived feature branches:** Each task starts from an up-to-date `main` on a descriptive branch (e.g., `docs/overhaul-proposal`, `feat/notify-form`).
* **Pull Requests & Peer Reviews:** Developers open a Pull Request, a teammate reviews the diff and leaves line-by-line feedback, and the author pushes fix commits to the same branch.
* **Merge Gate:** Only after review approval and passing checks does the designated reviewer/lead merge the PR into `main`.

---

## 8. Risks

1. **Performance Regression from Book Cover Images:** Adding dozens of high-resolution cover photos could spike LCP on mobile networks. *Mitigation:* Enforce compressed WebP thumbnails, explicit `width`/`height` attributes, `loading="lazy"`, and a Lighthouse Performance check (`90+`) on every PR.
2. **Data Privacy & Duplicate Lead Submissions:** Unencrypted requests or double-clicks on the "Notify me" form could expose emails or flood the sales team with duplicates. *Mitigation:* Enforce HTTPS-only `POST` requests with JSON bodies, Bearer token auth on sales endpoints, client-side button locking, and backend deduplication.

---

## Part A answers

### 1. Static Site vs. Full-Stack Web App
A static site delivers fixed HTML and CSS files that look identical to every visitor, making it fast, cheap, and ideal for content that rarely changes—such as Dot Bookstore's **About page**. By contrast, a full-stack web application pairs a front end with a backend API and database so the site can respond dynamically to user queries and store new data safely. Dot Bookstore's **searchable catalogue** requires a full-stack approach so customers can search and filter up-to-date book inventory without developers editing HTML files by hand. Likewise, the **"Notify me" form** requires a full-stack backend (`POST /api/leads` and a database) because a static page alone cannot securely capture, store, or let the sales team manage customer leads.

### 2. Three Most Important Lighthouse Problems on the Old Site
The first and highest-impact problem is **Performance (score 38, 7.8 s LCP caused by a 2.4 MB hero photo)**, which hurts mobile shoppers on cellular connections who abandon the page before it even loads; I would fix it by resizing and compressing the hero image to WebP (under 150 KB) with explicit dimensions. The second critical problem is **Best Practices (score 75, loading over unencrypted `http://`)**, which hurts every visitor by exposing browsing and form data in plaintext and triggering browser "Not Secure" warnings; I would fix it by enforcing HTTPS with an SSL/TLS certificate and automatic HTTP-to-HTTPS redirects. The third priority is **Accessibility (score 72, light grey text on white and book covers missing `alt` text)**, which hurts visually impaired readers using screen readers as well as mobile users outdoors in bright sunlight; I would fix it by updating the color palette to meet WCAG 4.5:1 contrast ratios and adding descriptive `alt` attributes to every book cover.

### 3. Build Order and Git/GitHub Team Workflow
The team should build the **responsive HTML/CSS foundation and About page first** (fixing mobile layout, contrast, HTTPS, and metadata) so the store immediately has a fast, accessible storefront. **Second**, we should build and test the **database schema and REST API** (`books` and `leads` endpoints) so the data layer is verified in Postman before wiring up UI logic. **Third**, we should connect the **searchable catalogue and "Notify me" form** on the front end and run a final Lighthouse audit before launch, ensuring each layer builds cleanly on a verified foundation. Throughout all three phases, the team keeps `main` protected and works on separate **feature branches** (`git switch -c ...`), opening **Pull Requests** for peer code reviews and fixes before merging so multiple developers can collaborate safely without overwriting each other's work.
