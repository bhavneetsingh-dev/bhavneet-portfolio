# Project evidence upload guide

The portfolio is public. Upload only material approved for public disclosure. Remove customer and employee records, personal details, order numbers, internal addresses, credentials and other confidential data before upload. Never upload immigration or identity documents. Do not upload source code that belongs to an employer.

## Upload screenshots

1. Export genuine, approved screenshots as PNG files.
2. Name them using the table below. Each project supports six slots (01 through 06).
3. In this directory on GitHub, select Add file → Upload files. Select the PNGs and commit the changes to main.
4. Open the portfolio website, expand the corresponding technical case study and check the Project evidence gallery. Uploaded images are displayed automatically; clicking opens the original image.

| Project | Filename examples |
| --- | --- |
| 01 Production reporting | p01-01.png, p01-02.png |
| 02 Employee leave management | p02-01.png, p02-02.png |
| 03 Work order management | p03-01.png, p03-02.png |
| 04 Warehouse traceability | p04-01.png, p04-02.png |
| 05 Digital quality assurance | p05-01.png, p05-02.png |
| 06 ERP integration | p06-01.png, p06-02.png |
| 07 Printing plate request | p07-01.png, p07-02.png |
| 08 Shipment management | p08-01.png, p08-02.png |
| 09 Mobile LMS internship | p09-01.png, p09-02.png |

## Optional captions

Edit captions.json in this same directory. Add entries using the exact filenames. Example format (illustrative only; describe the actual image):

```json
{
  "p01-01.png": "Operator data-entry interface — approved screenshot with identifying details removed.",
  "p01-02.png": "Production report filtered by a selected date range."
}
```

Without a custom caption, the gallery displays a generic evidence number. Do not use captions that claim a screenshot proves authorship or a specific development date unless independently substantiated.

## Notes

The gallery checks for up to six PNG files for each project when its case study is opened. Missing images are omitted. JPG files must be converted to PNG, not simply renamed. GitHub Pages deployment must be enabled and may take time to reflect changes. Refresh the page after deployment. Verify the final public page before sharing its link.
