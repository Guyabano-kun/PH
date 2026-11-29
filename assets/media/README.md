# Media Assets

Repository storage for media used by the PH website.

## Directory structure

- `images/` — photographs and static graphics (JPG, PNG, WebP, SVG).
- `videos/` — video assets (MP4, WebM).
- `gifs/` — animated GIF assets.

## Publishing rules

- Keep media files in the appropriate directory; reference them from site pages using paths relative to the page or absolute site paths.
- Use descriptive, lowercase, hyphen-separated filenames.
- Prefer WebP/AVIF for web images when practical; retain source files when an optimized derivative is created.
- Optimize video before committing. Large video files should use external object/video storage rather than Git history.
- Do not commit temporary exports, duplicate variants, or unverified files.
- Before publishing a media asset, verify its file signature, MIME type, dimensions/duration, and final public URL.
- A media file is not considered published until the GitHub Pages URL has been checked successfully.
