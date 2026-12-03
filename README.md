# PDF Express 4.0 — private PDF workspace

A static, self-hosted toolkit for GitHub Pages. No server-side PDF processing, uploads, accounts, analytics, API keys or runtime CDN. The build copies all browser libraries, OCR models and fonts from pinned npm dependencies into the published folder. The website is public on normal GitHub Pages; your local PDFs are not part of the website.

## Deploy to GitHub Pages

1. Create an empty GitHub repository named `pdf-express` (public for free GitHub Pages on GitHub Free).
2. Extract this archive. Upload or commit the **contents** of the `pdf-express-v4` folder to the repository root, including `.github/workflows/pages.yml`. GitHub Desktop is easiest for hidden folders. Do not commit documents, `node_modules`, or `dist`.
3. In Settings → Pages → Build and deployment, choose **GitHub Actions**.
4. Open Actions → Deploy PDF Express. The workflow installs dependencies, runs utility tests, builds static assets and deploys to Pages. Check the workflow log if it fails.
5. Open `https://YOUR-USERNAME.github.io/pdf-express/`. Wait for “Offline cache ready” before disconnecting. If the browser evicts caches, revisit online to restore them.

### Local development

Install Node.js 22+ and run from this folder:

```sh
npm install --ignore-scripts
npm test
npm run build
npm run serve
```

Open http://127.0.0.1:8080/ in Chrome or Edge. Do not double-click the source HTML: browser ES modules and service workers require localhost or HTTPS. If Brave's native file dialog has the problem previously observed, use drag-and-drop or another browser. The file input is a standard native control with no restrictive accept filter. After installation, commit the generated `package-lock.json` to pin transitive versions; the workflow will use `npm ci` when it exists. For security, regularly review and update dependencies; exact direct versions are pinned here for reproducibility, not a guarantee of the newest security fixes.

## Tools

Every tool shows a limitation warning before the upload area. All are implemented in source, but runtime testing is still required. No unsupported tool is presented as an active feature.

| Tool | Main limitation |
|---|---|
| Compress PDF (batch, target, grayscale, structural) | Raster modes lose text and forms; target not guaranteed. |
| Grayscale | Image-only output. |
| Merge | Document-level bookmarks/forms may be lost. |
| Split / reorder / extract / delete | Enter a page sequence; omitted pages are removed. |
| Rotate | Rewriting invalidates certificate signatures. |
| Crop | Visible crop only; hidden content remains. Unrotated pages only. |
| Resize | Raster output; fits standard paper sizes. |
| Remove blank pages | Heuristic; faint content may be missed. |
| PDF to Word | Editable text lines or image-only appearance mode. Not layout-perfect. |
| PDF to Excel | Approximate text columns, no exact table recognition. |
| PDF to PowerPoint | One page image per slide. |
| PDF to JPG/PNG | Rendered pages, not embedded original images. |
| PDF to text | Approximate reading order; no text from scans without OCR. |
| Images / scans to PDF | JPG, PNG, WebP; no perspective correction. |
| Word to PDF | DOCX text only, flattened into page images. |
| Excel / CSV to PDF | XLSX/CSV values as reflowed text, not faithful print layout. |
| Text to PDF | Text is rendered into page images. |
| PDF editor / sign | Text, images, highlight, drawing, rectangles, undo/redo; flattened export. Existing text cannot be directly edited. |
| Fill PDF forms | Standard AcroForms only; unsupported fields stay unchanged. |
| Watermark / page numbers | Standard font, unrotated pages. |
| PDF reader | Zoom, page navigation, selectable-text search; original download. |
| Compare PDFs | Page-level side-by-side visual comparison and approximate pixel difference. |
| OCR / searchable PDF | English only; approximate invisible text layer. Proofread. |
| Raster redaction | Rebuilds visible pages from pixels, without the original text layer; check all pages and extraction before sharing. |
| Password-protected PDF to copy | Requires known password; output is rasterized and unprotected. |
| Remove common metadata | Best effort; not secure sanitization. |
| Flatten PDF | Standard fields only or image-only rasterization. |
| Inspect PDF | Metadata, page dimensions, fields; not security analysis. |

Also included: file queue ordering, batch ZIP downloads, first-page output previews, search tools, light/dark appearance, offline cache and PWA manifest (installation UI depends on browser), clear session, cancel between pages/operations.

## Not implemented

Password encryption, certificate-based signatures, changing existing text in place, exact Office layout conversions, embedded-image extraction, automatic OCR redaction detection, automatic phone camera scan cleanup, and robust security sanitization. The editor does not yet support selecting/moving/resizing existing marks; undo and redraw instead. Page buttons (up to 200) are numbers, not thumbnails. Very large documents can exhaust browser memory. OCR only supports English. No guarantee of accessibility preservation or PDF/A compliance.

## Privacy and security

- File bytes are read locally into memory. No document upload endpoint or document database is included. Downloads and operating-system/browser temporary storage are outside the app's control.
- The Content Security Policy restricts scripts, workers and network connections to same-origin resources (with WebAssembly compilation and local blob workers permitted). Same-origin restrictions do not by themselves prove an app is safe; audit the source and build dependencies. No network calls intentionally transmit document contents. GitHub may log page/asset requests.
- No OCR language model is fetched from a third-party CDN at runtime. Tesseract caching is disabled; the application service worker caches deployed assets for offline operation.
- Clear session releases app references; it is not secure memory erasure. Downloaded copies and cached app assets remain.
- Keep backups. Do not use this app as a certified redaction, signature, compliance or forensic tool without independent validation. For redaction, visually review each output page and test text extraction. Do not assume black rectangles added in a general PDF editor securely remove hidden text.
- For extra assurance: after the offline cache is ready, disconnect from the internet and process documents offline, or run locally using the development instructions. Be aware browser extensions and malware can still access data.

## Validation status

`node --check` passed for application, engine and build scripts. Six Node utility tests passed (range validation, ordering, XML escaping, catalog completeness, filenames). Network access to the npm registry was unavailable in the authoring environment, so the real library install, complete production build, OCR, PDF/Office conversion and end-to-end processing could not be tested there. GitHub Actions builds the project with real dependencies. Run the manual acceptance checklist below before using confidential documents.

### Manual acceptance checklist (use non-sensitive test files)

1. Upload by native picker and drag/drop. Verify the selected file queue, remove/reorder controls, and each tool warning.
2. Compress a text PDF and scan. Confirm output opens, page count is correct, original is never larger, and target warning appears when necessary.
3. Merge, reorder and split numbered test pages; compare order and rotation. Test crop and blank removal.
4. Open editable and image-based DOCX in Word, XLSX in Excel, and PPTX in PowerPoint. Confirm page contents and inspect formatting.
5. Draw text and marks on several pages, undo/redo, add a signature, export; verify image PDF. Test rotated pages. Use a simple AcroForm for form filling.
6. Run English OCR on a clean scan. Verify recognized text and that the searchable PDF has a selectable text layer.
7. Redact unique test text and verify the blacked-out output visually and using an independent text extractor. Never test only with sensitive data.
8. Test a known-password PDF, metadata, and reader. Check source/output comparison.
9. Open DevTools → Network and verify requests are only same-origin app assets. Enable Offline after cache is ready, reload and process a test document. Clear session and confirm the queue, previews and results are gone.

## Project structure

- `index.html`, `style.css`, `catalog.js`: responsive interface, tool descriptions and warnings.
- `app.js`, `engine.js`: file handling, workspaces, processing, conversions and output.
- `build.mjs`: stages self-hosted dependencies, notices, OCR assets and offline worker.
- `manifest.webmanifest`, `icon.svg`: installable app metadata.
- `privacy.html`: privacy/limitations page.
- `tests.mjs`, `serve.mjs`: tests and local development server.
- `.github/workflows/pages.yml`: deployment workflow.

Core libraries: PDF.js, pdf-lib, JSZip, ExcelJS, PptxGenJS, Tesseract.js (English data). License files found in direct dependency packages are copied into `dist/vendor/licenses`. Review transitive dependency licenses before redistribution.
