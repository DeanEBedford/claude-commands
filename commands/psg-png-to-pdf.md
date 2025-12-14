---
description: Convert PNG files to PDF format for invoice processing
---

# PSG PNG to PDF Converter

Convert all PNG files in the current directory to PDF format for invoice processing.

## Instructions

1. List all PNG files in the current directory (not subdirectories)
2. For each PNG file found:
   - Convert it to PDF format using ImageMagick
   - Preserve the original filename (only change extension from .png to .pdf)
   - Use the `magick` command (or `convert` if magick is unavailable)
3. After conversion, list all newly created PDF files to confirm success

## Technical Details

- Use ImageMagick for conversion: `magick "filename.png" "filename.pdf"`
- If ImageMagick is not installed, install it via Homebrew: `brew install imagemagick`
- Handle filenames with spaces by using proper quoting
- Only process PNG files, not other image formats

## Example

Input files:
- `001.png`
- `002.png`
- `Invoice-2025.png`

Output files:
- `001.pdf`
- `002.pdf`
- `Invoice-2025.pdf`

## Notes

- Original PNG files are NOT deleted after conversion
- PDF files are created in the same directory as the source PNG files
- The command will show file sizes and creation times for verification
