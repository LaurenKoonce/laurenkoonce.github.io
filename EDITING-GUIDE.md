# Editing your portfolio

You can absolutely update this website yourself. It is a static website made from ordinary HTML and CSS.

## Change the wording
Open the relevant `.html` file in a text editor:
- `index.html` — homepage wording
- `about.html` — about and education
- `projects.html` — project listing
- `projects/*.html` — individual project case studies
- `beyond.html` — mountaineering and running
- `resume.html` — resume page
- `contact.html` — contact page

Find the sentence you want to change and replace only that text. You do not need to change the surrounding HTML tags.

## Add your own photos
1. Put your image files in the `assets` folder.
2. Use simple filenames, for example `homepage-photo.jpg` and `mountaineering.jpg`.
3. In the HTML, replace the placeholder `<div class="photo-placeholder">...</div>` with:
   `<img src="assets/homepage-photo.jpg" alt="Describe the photograph">`
4. For the large mountaineering photo on the homepage, use `assets/mountaineering.jpg`.
5. For the large photo on `beyond.html`, use `../assets/mountaineering.jpg` only if the HTML page is inside the `projects` folder; `beyond.html` is in the root, so use `assets/mountaineering.jpg`.

For project pages, add approved maps, charts, or field photographs to `assets/` and use a relative path such as `../assets/your-project-map.png` inside files in the `projects/` folder.

## Change colors
Open `styles.css`. The main colors are at the top under `:root`. The background is now white, with sage, olive, clay, and warm gray accents.

## Preview
Open `index.html` in a browser, or run `python3 -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Important
Before publishing, review every project description and remove confidential information. Confirm that you have permission to share any university, employer, client, or utility project materials.
