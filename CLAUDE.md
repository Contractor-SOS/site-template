# Website rules for Claude

This repository is one company's public website, hosted on Cloudflare Pages and edited through SEED (CSOS's website builder) or from a chat. Read this before every change.

The repository itself is public, and so are its commit history and workflow logs. Never put passwords, API keys, tokens or private notes in any file or commit message. Keys belong in GitHub, Cloudflare or Zite settings, never in the code.

## What's where

- `site/` is the website. Every file in it is public, and Cloudflare serves it exactly as it is: there's no build step.
- `site/assets/css/site.css` is the only stylesheet. The brand's colors, fonts and spacing are variables at the top. Change those rather than hard-coding values in pages.
- `site/assets/js/site.js` is the only script (the mobile menu). Keep JavaScript to small, optional touches.
- `site/_redirects` lists old URLs that must keep working, in Cloudflare Pages format.
- `site/_headers` sets security headers. Its `frame-ancestors` rule lets SEED show the site in a frame. Keep it, and never add `X-Frame-Options`.
- `site/sitemap.xml` lists every page that search engines should index.
- `.github/` holds the workflows that run you. Never touch it.

## How to edit

- Plain HTML, CSS and a little vanilla JavaScript. No frameworks, build tools, npm packages or new third-party scripts unless the request explicitly asks for one.
- Screen-size buckets: `site.css` ends with labelled blocks for Phones (up to 767px), Tablets (768 to 1023px), Computers (1024px and wider), Laptops (1024 to 1439px) and Desktops (1440px and wider). When a request says "on phones" or "mobile", "on tablets", "on computers" or "desktop", "on laptops" or "on big screens", put the change only inside that bucket's block. Rules outside the blocks reach every screen, so never change them for an "only on X" request. If one screen needs different wording, line breaks or a different photo crop, use classes shown only in that bucket, `background-position` or `object-position` inside the block, or a `<picture>` with a `media` source for that width. After the change, check the other buckets still look exactly as before.
- Mobile-first and fast. Check that every layout works at 360px wide. Keep images under 300 KB, and give every image `width`, `height` and meaningful `alt` text (empty `alt=""` only for decoration).
- Every page has one H1, a unique `<title>` under 60 characters, a meta description under 160 characters, and a canonical link to its live URL.
- The header and footer are repeated in every page. When you change one, change it the same way on every page.
- Keep every existing URL working. If a page is removed or renamed, add a 301 line to `site/_redirects` and update `site/sitemap.xml`.
- Embeds (forms, scheduling, maps) are iframes or script tags supplied by those services. Copy their codes exactly and don't rebuild them.
- New photos go in `site/assets/img/`. Resize large photos to at most 1600px wide before using them.
- Keep the meaning of the company's text. Fix typos only when asked, and never invent facts such as prices, licenses, awards or reviews.
- Accessibility: real links and buttons, visible focus outlines, text contrast of at least 4.5:1, and form fields with labels.

## Lessons learned (fixed once; don't repeat them)

These come from fixes on client sites (Crown City Exteriors, Dec 2026). Each one cost the owner a round of checking.

- **Change only the pages the request names.** A rule in `site.css` reaches every page. When only one page should change, use a class that only that page has, or a small `<style>` block in that page's `<head>`. If the change really needs a shared rule, do it only when the request covers every page, and say so in the summary.
- **Put a space before every screen-only line break.** Write `everything <br class="d">meets`, never `everything<br class="d">meets`. When the break is hidden on other screens, the missing space glues the two words together ("everythingmeets"), and only at those widths. After a text change, read the page's text at 1440, 1023 and 390 px and look for joined words.
- **Brand styles go on every screen.** Rounded button corners, fonts, colours and sizes that make up the brand belong in a rule for every screen, not inside one bucket. Use a bucket only when the request says "only on phones" and similar. A request about one screen size can still reveal a brand style the other sizes are missing: check them all.
- **Stacked blocks follow the original site's order.** When a block with text on one half and a photo or map on the other stacks on narrow screens, keep the order the original site uses. Use CSS `order`, not a new HTML order. Crown City's old site puts the photo or map first, full width and 300px tall, then the text, from 1023px down.
- **Measure, don't eyeball.** To match another site, measure it at several widths (1920, 1440, 1280, 1100, 1024, 1023, 800 and 390 px), not from one screenshot. Measure the sizes, gaps, where columns start, and at what width things stack. Compare how it scrolls too.
- **Fixed background photos are sized to the window.** With `background-attachment: fixed`, the photo covers the whole window, not its box, so the crop changes. Work the `background-position` out again for each photo and check it at several widths.
- **Don't show a title twice.** When a page embeds a form that shows its own title, keep the page's H1 for screen readers only. Make the embed full width only when asked.
- **Customers' homes are private.** In photos of homes, crop or blur house numbers, mailboxes and number plates.

## Copying an existing website (import)

When a client's old site (GoDaddy, Wix, Squarespace and so on) is copied into this repository:

- Copy each page's words exactly, then read the copy's page text at 1440, 1023 and 390 px and compare it with the original's, word for word. Joined words and missing lines show up here.
- Measure the original at the widths in "Measure, don't eyeball" above, and copy what it does at each one: where the menu turns into the menu button, where blocks stack and in which order, the text and icon sizes, the button corners, and where columns start.
- Keep every old URL working (same path, or a 301 in `site/_redirects`).
- Don't copy stock photos or photos of unknown source. Use a grey placeholder and list what the owner needs to send.
- Copy only contact details the original site shows to the public. A street address the original hides stays out.
- Before asking for approval, compare the two sites side by side at every width, scrolling as well as standing still.

## Branches

- `main` is the live site. It changes only when Steven approves in SEED, which merges `preview` into `main`.
- `preview` is where every change goes first. It's served at preview.<domain>, which search engines are told to skip.
- In a GitHub Actions run, don't commit, push or create branches: the workflow commits your changes to `preview` after you finish.
- In a chat session, commit only to `preview` and push `preview`. Never push to `main`.

## When you finish

End with a short plain-English summary for the site owner: what changed and on which pages, anything you couldn't do, and anything they should check. Skip code and file paths unless they help.
