# Product Image Pipeline

- Keep lossless masters; never repeatedly re-save lossy files, and never batch-overwrite originals in place. Batches write to a separate output directory.
- One output standard per surface (dimensions, format, quality) applied consistently; deviations are named exceptions.
- Downscale with a quality filter, check at 100% zoom for artifacts, sRGB for web delivery.
- Strip EXIF/GPS before publishing, especially personal photos.
- Every published image gets a descriptive filename and alt text in the page language; decorative images get empty alt deliberately.
- Responsive sizes via srcset where the layout actually varies; do not ship desktop weight to phones.
- Verify the rendered page mobile and desktop; a correct file on disk is not a correct image on the page.
