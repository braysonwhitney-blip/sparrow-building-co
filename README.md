# Sparrow Building Co. website

Static site: `index.html` + `style.css`. No build step. Hosted on GitHub Pages.

## Things to swap in
- **Phone / email:** phone placeholder `(801) 555-0123` (email is set to sparrowbuildingco@gmail.com) in `index.html` (search and replace).
- **Photos:** put images in an `images/` folder. Replace each `<div class="ph">` in the Gallery with `<img src="images/name.jpg" alt="...">`. For the About photo, put `<img src="images/owner.jpg" alt="Owner">` inside `.about-photo`.
- **License:** once DOPL issues it, change the footer line "Utah contractor license pending" to your license number and "Licensed & Insured". Then change "Get on the list" to "Request a bid".
- **Bid form (later):** make a free Formspree form and replace the "Email us" box with a form that posts to it.

## Publish on GitHub Pages
1. Create a repo (e.g. `sparrow-building-co`) and upload these files to the main branch.
2. Repo Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Site goes live at `https://<username>.github.io/sparrow-building-co/` in a minute or two.
4. Custom domain later: buy sparrowbuildingco.com, enter it under Settings > Pages > Custom domain, and add the DNS records GitHub shows.
