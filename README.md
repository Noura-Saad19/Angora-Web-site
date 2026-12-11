# Angora-Web-site

**Live:** https://noura-saad19.github.io/Angora-Web-site/

A one-page responsive portfolio site built from the Angora parallax template.

**Stack:** HTML5, CSS3, Bootstrap 5.0.2, Font Awesome (4.7 for the older icon set and 5.15.3 for the newer one), a little vanilla JavaScript for the carousels.

**What is on the page:**
- `#home` hero with a three-slide carousel and the menu.
- `#About` about us, with a photo and a mission block.
- `#team` four team members with photos and social links.
- `#services` nine services with icons.
- `#clients` seven client reviews in a carousel.
- `#intouch` address, phone and email, plus a contact form layout, visual only, it sends nothing.
- `#footers` footer with the site links.

**Files:**

```
index.html                 the whole page
CSS/bootstrap.css          Bootstrap 5
CSS/all.min.css            Font Awesome 5
CSS/font-awesome.min.css   Font Awesome 4.7, for the older icons
CSS/style.css              the site's own styles
javascript/bootstrap.min.js, javascript/popper.min.js   Bootstrap
images/                    photos and logos
fonts/, webfonts/          the icon font files the two Font Awesome stylesheets point at
```

**Run it locally:**
1. `git clone https://github.com/Noura-Saad19/Angora-Web-site.git`
2. `cd Angora-Web-site`
3. Start a static server: `python3 -m http.server 8000` (on Windows use `py -m http.server 8000`).
4. Open http://localhost:8000 in the browser.
5. Stop the server with Ctrl+C when you are done.

The case is mixed on purpose: the stylesheets sit in `CSS` and the scripts in `javascript`, and the page asks for each with exactly that spelling. Double-clicking `index.html` opens the page too; use the server if the icons come up as empty boxes, because some browsers refuse to load font files from a `file://` page.
