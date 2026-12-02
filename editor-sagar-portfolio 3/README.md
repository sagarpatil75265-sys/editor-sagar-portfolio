# Editor Sagar: Portfolio Website

Static site (HTML, CSS, vanilla JS). No backend, no build step.

## Folder structure

```
index.html            Page content (hero, about, services, contact)
css/style.css         All styling and motion
js/script.js          Project list + video player logic
assets/images/        Thumbnails, hero and about photos
assets/videos/        Your edited video files
```

## 1. Add your real work

1. Copy your video into `assets/videos/`, for example `project-01.mp4`.
2. Copy a 16:9 poster image into `assets/images/`, for example `thumb-01.jpg` (1600 × 900 works well).
3. Open `js/script.js` and edit the `PROJECTS` list. Change `title`, `category`, `year`, `description`, `thumbnail` and `video`.
4. To add more projects, copy one block inside the list and change its values. The site supports 4 to 8 projects comfortably.

Until a file exists, the card shows a dashed "Add thumbnail" placeholder. Nothing breaks.

## 2. Other images

- `assets/images/hero.jpg`: hero background (landscape, 1920 × 1080 or larger). If missing, a dark background shows.
- `assets/images/about.jpg`: portrait photo, 4:5 ratio, for the About section.

No photos or videos were supplied with this build, so these are all placeholders. Do not assume they exist until you add them.

## 3. Update contact details

Open `index.html` and find the `#contact` section. Replace:
- `910000000000` in the WhatsApp link with your number (country code first, no `+` or spaces)
- `yourhandle` in the Instagram link with your handle
- `hello@example.com` with your email

## 4. Preview locally in VS Code

Install the **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.

## 5. Publish on GitHub Pages

1. Create a new repository on GitHub, for example `editor-sagar-portfolio`.
2. Upload every file and folder, keeping the same structure.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. Your site opens at `https://<your-username>.github.io/editor-sagar-portfolio/` after a minute or two.

All paths are relative, so the site works inside a repository subfolder.

## Video file size

GitHub rejects single files over 100 MB. Before uploading:
- Export as H.264 MP4, 1080p, and compress it (for example with HandBrake) to keep each file small.
- For longer or heavier films, host the video on YouTube (unlisted) or Vimeo, or use Git LFS. Ask for help and the player can be switched to an embed.

## Not included in this version

- Custom player controls: the browser's native controls are used, so they stay accessible.
- Inquiry form: it needs a backend, so the WhatsApp, Instagram and email links are used instead.
