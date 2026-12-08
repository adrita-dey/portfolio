# Adrita Dey — Editable Portfolio

This is a standard, editable HTML/CSS/JavaScript website. It is not locked to a website builder.

## Preview locally
1. Extract this folder.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Click a project card to open its case study and original exported image gallery.

## Edit the site
- `index.html`: homepage text, navigation, section structure.
- `styles.css`: typography, colours, spacing, responsive layout, and animations.
- `data.js`: project names, categories, summaries, image mapping.
- `data/project-content.js` and `data/project-content.json`: extracted case-study content.
- `app.js`: project-card rendering, illustrated SVG covers, gallery and click interactions.
- `assets/`: original images exported from the supplied Google Sites Takeout ZIP.

## Publish with Netlify
1. Go to https://app.netlify.com/drop
2. Extract the ZIP on your computer.
3. Drag the `adrita_portfolio_editable` folder (the folder containing `index.html`) into Netlify Drop.
4. Netlify will publish it and provide a public `netlify.app` address.
5. To update the live site later, edit the files and drag the updated folder into the site's Deploys page.

For ongoing automatic publishing, create a GitHub repository from this folder and connect it to Netlify.

## Notes
- The About section is intentionally omitted.
- The hero wording is “I research. I design. I prototype.”
- The supporting line is “Looking for an internship where I can do all three.”
- “Designer + Architect” appears directly below it.
- The project covers are original inline SVG illustrations, not stock imagery.
- Original project images are grouped by source project and displayed in each case-study gallery.
- MoneyBridge has only the information present in the supplied export and links to its available dashboard.
- Fonts use DM Sans for the dark-grey display text; the rest of the interface uses Arial.
