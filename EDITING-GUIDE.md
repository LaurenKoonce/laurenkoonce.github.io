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
2. Update the relevant `<img src>` in `index.html`, `beyond.html`, or a project page in `projects/`.
3. Pages in the site root use paths such as `assets/your-photo.jpg`; project pages use `../assets/your-photo.jpg`.
4. Existing image frames control how photos fit and crop. Replace the image source without changing the frame styles unless you also intend to change the page layout.

For project pages, add approved maps, charts, or field photographs to `assets/` and use a relative path such as `../assets/your-project-map.png` inside files in the `projects/` folder.

## Change colors
Open `styles.css`. The main colors are at the top under `:root`. The background is now white, with sage, olive, clay, and warm gray accents.

## Preview
Open `index.html` in a browser, or run `python3 -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Important
Before publishing, review every project description and remove confidential information. Confirm that you have permission to share any university, employer, client, or utility project materials.
