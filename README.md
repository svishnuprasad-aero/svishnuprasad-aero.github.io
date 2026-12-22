# S. Vishnu Prasad — Portfolio

Plain HTML and CSS. No installs, no build step, no packages. GitHub Pages serves the files as they are.

## Put it online (all in the browser)

1. Sign in at github.com and create a new **public** repository named exactly `<your-username>.github.io`.
2. In the new repository, click **Add file → Upload files**.
3. Drag in **everything inside this folder**, including the `assets` and `projects` folders and the `.nojekyll` file. Click **Commit changes**.
   - If your file browser hides `.nojekyll`, the site still works without it.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io`.

## Adding your images, video and certificates

Every dashed box on the site is waiting for a file with a fixed name. Upload a file with that exact name into `assets/img/` (or `assets/video/`) and it appears automatically, with no code changes. Until then, the labelled placeholder stays.

| File name | Where it shows |
| --- | --- |
| `assets/video/hero.mp4` | Behind the hero headline (keep it short, muted-friendly, under ~8 MB). After uploading, open `index.html`, find the "Hero video slot" comment and change `data-src` to `src` on the line below it. |
| `assets/img/recovery-canopy.jpg` | Recovery card on the home page + recovery case study |
| `assets/img/recovery-prototype.jpg` | Recovery case study |
| `assets/img/gyro-rig.jpg` | Gyroscope card + case study |
| `assets/img/gyro-plot.jpg` | Gyroscope case study (predicted vs actual) |
| `assets/img/cert-degree.jpg` | Certifications: B.E. degree |
| `assets/img/cert-inspace.jpg` | Certifications: IN-SPACe Grand Finale |
| `assets/img/cert-connectnext.jpg` | Certifications: Dassault ConnectNext |
| `assets/img/cert-gdt.jpg` | Certifications: Udemy GD&T |
| `assets/img/cert-drdo.jpg` | Certifications: DRDO |
| `assets/img/cert-internships.jpg` | Certifications: internship certificates |

Tips: export photos as JPG around 1600 px wide and under 400 KB each, so the site stays fast. Names are case-sensitive: `Gyro-Rig.JPG` will not match `gyro-rig.jpg`.

To upload: open the `assets/img` folder on github.com → **Add file → Upload files** → drag the images → **Commit changes**.

## Editing text

Open the page on github.com (for example `index.html`), click the pencil icon, use Ctrl+F to find the sentence, edit it, then **Commit changes**. The site updates within a minute or two.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Recovery system | `projects/recovery-system.html` |
| Coaxial spring | `projects/coaxial-spring.html` |
| Gyroscope + ML | `projects/gyroscope-ml.html` |
| DFM & RFQ practice | `practice.html` |
| All colours, fonts, motion | `assets/site.css` |
| "Page not found" page | `404.html` |

## Adding later

- **Resume button:** in `index.html`, find `Explore my work →` and add next to it: `<a href="assets/resume.pdf" class="arrow">Download resume ↓</a>`, then upload `assets/resume.pdf`.
- **GitHub link:** in `index.html`, find the Instagram link in the Contact section and add a line below it in the same style.
- **A new project:** copy one of the files in `projects/`, rename it, edit the text, and copy one project card block in `index.html` (search for `<article class="card"`) to link to it.

## CAD & mechanical design

- `cad.html` is the CAD page: pump (`#pump`), motor mount (`#motor-mount`), drill jig (`#drill-jig`) and flight-controller case (`#fc-case`). The home page links to it from the "Built in CAD" section (`#cad`), four cards.
- Each project's files are in `assets/cad/<project>/`: web images (`.webp`), the 3D model for the viewer (`model.glb`), drawing PDFs and a download zip of STEP files.
- To add a project: copy one `<section class="cad-sec">` block in `cad.html`, put its files in a new `assets/cad/<name>/` folder, and add a card in the `#cad` section of `index.html`.
- The 3D viewer is Google's model-viewer, loaded from jsDelivr. It reads `.glb` files.

## Sharing and search

- `assets/og-image.png` is the preview card shown when the site is shared on LinkedIn, WhatsApp, Slack and similar. Every page points to it. To change it, replace the file with another 1200 × 630 image of the same name.
- `sitemap.xml` and `robots.txt` help search engines find every page. When you add a new page, add a `<url>` line for it in `sitemap.xml`, and copy the block of `og:` tags and the `canonical` link from an existing page, changing the address to the new page.
- Each case study ends with a **Next** link, in a loop: recovery → coaxial spring → gyroscope → DFM & RFQ → recovery. A new case study needs to be slotted into that loop.

## Notes

- The certifications section is hidden in `index.html` (search for `CERTIFICATIONS HIDDEN`), and the UAV wing case study is unpublished; its images are still in `assets/img/`.

- Motion: the hardware drifts, hovers and flies on every modern browser. The scroll-linked layers (parallax, stacking cards dimming, the timeline drawing itself) use CSS scroll-driven animations, which run in Chrome, Edge and other browsers that support them. Browsers that don't yet show the same page without those scroll effects. Anyone with "reduce motion" switched on gets a still page.
- Confidential work (Imaginarium, DRDO–DEBEL, Fictiv customer data) is described at process level only, as agreed.
