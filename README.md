# YesPost website

A black, scroll-driven 3D website for an AI social media manager: a reel and a post every day, approved with one yes a week or a month. YesPost is a working name.

## Open it

The site is one page, `index.html`, with its pictures and reels in `assets/week/`. There is nothing to install or build.

Run it from a small local server, because browsers limit 3D pictures on pages opened straight from a folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. It needs an internet connection for the fonts and for three.js.

## Put it online

Any host for static files works. With GitHub Pages: Settings, Pages, "Deploy from a branch", `main`, `/ (root)`. The website is public there, and on GitHub's free plan the repository has to be public too.

## Change these before launch

In `index.html`:

- **WhatsApp number:** search for `CONTACT` and set `whatsapp`, with the country code and digits only.
- **Prices:** search for `const PRICE` (used by the planner), then for `₹` (the plan cards).
- **Name:** search for `YesPost`.

## The sample café

Aunty Gravity is an invented café. Its posts and reels are samples that show the style of work; it is not a client.
