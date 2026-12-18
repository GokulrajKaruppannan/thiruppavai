# Thiruppavai — திருப்பாவை

A responsive, static bilingual devotional website for the 30 pasurams of Sri Andal's Thiruppavai.

## Features
- All 30 Tamil pasurams in a searchable collection
- English interpretive summaries for each verse
- 30 individual AI-generated devotional illustrations, cropped from an original generated artwork sheet
- Tamil / English interface toggle
- Previous / next navigation and local reading progress
- Responsive layout for phones, tablets and desktops
- No backend, database, API key or paid hosting required

## Run locally
1. Extract this folder.
2. Open it in VS Code.
3. Use the Live Server extension, or run `python -m http.server 8000` in this folder.
4. Visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a public GitHub repository named `thiruppavai`.
2. Upload the contents of this folder (not the parent folder) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. After GitHub finishes publishing, your site will be available at `https://YOUR-USERNAME.github.io/thiruppavai/`.

## Content and review note
The Tamil verse text was transcribed and normalized for display using the Thiruppavai.org 18-page pasuram PDF as a reference: https://thiruppavai.org/downloads/thiruppavai.pdf . Traditional printed editions may have minor orthographic or sandhi variants. Please compare the Tamil text with the edition followed by your family or temple before public devotional use. English paragraphs are original interpretive summaries, not scholarly word-for-word translations or traditional commentaries.

## Artwork
The 30 individual illustrations were generated with AI in a traditional South Indian devotional painting style and cropped into separate WebP files. They are artistic interpretations, not historical depictions or canonical iconographic references.

## Project files
- `index.html` — site structure
- `assets/css/style.css` — visual design
- `assets/js/pasurams.js` — verse text and English summaries
- `assets/js/app.js` — navigation, search, language toggle and reading progress
- `assets/images/` — hero and 30 pasuram illustrations

## License
The site code is provided for personal learning and devotional sharing. Check the source and any third-party assets before reusing them in commercial projects.


## Artwork update

The 30 pasuram illustrations and Andal hero artwork have been refreshed in a classical Indian mythological oil-painting direction: painterly brushwork, warm gold illumination, traditional garments and temple settings. The artwork is AI-generated and each pasuram has its own image file under `assets/images/`. Please review devotional scene-to-verse alignment before public release.
