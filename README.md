<div align="center">

# Self-Hosted Synology Package Repository

Host a small Synology DSM package repository with GitHub Pages.

</div>

This project turns a GitHub repository into a package source for Synology Package Centre. It also provides a simple webpage that lists available packages and lets visitors download them.

## What it does

- Builds the package index from `.spk` files in `packages/`.
- Shows only the newest version of each package in the website gallery.
- Extracts each package icon into `thumbnails/<package>-<version>/thumbnail.png`.
- Updates the package gallery and download links on `index.html`.
- Builds the self-hosting download as a ZIP in the visitor’s browser when they click the button; no ZIP archive is stored in the repository.
- Runs automatically when a package is added or updated. You can also run **Actions → generate-thumbnails → Run workflow** manually.

## Get started

1. Fork this repository or download the hosting files from the demo site.
2. Add your `.spk` packages to the `packages/` directory.
3. In the workflow, set `SITE_BASE_URL` to your GitHub Pages address.
4. In GitHub, enable Pages for the branch you want to publish.
5. Run the **generate-thumbnails** action, then add the published site URL as a package source in DSM Package Centre.

The workflow reads package details and icons from each `.spk`, then updates the JSON manifest at the top of `index.html`. Keep `packages/` in the repository; the generated thumbnails and index are committed by the action. When someone requests the self-hosting download, the website builds a sample `example.spk` in the browser. Its package payload contains only `example.file`; it demonstrates the repository layout and is not intended for installation as a DSM app. The download leaves out `demo.file`.
