# sasidhar.co.in

Personal website and portfolio for Sasidhar Chintapalli — hosted on GitHub Pages.

## Structure

```
├── index.html                        # Home: hero, selected work, experience, writing, advisory, contact
├── advisory.html                     # Advisory and freelance services
├── work/                             # One page per case study
│   ├── semantic-layer.html
│   ├── nl-to-sql-bird.html
│   ├── etl-migration.html
│   └── kooklive.html
├── blog/nl-to-sql-bird-findings.html # Long-form article
├── assets/site.css                   # Shared design system (all pages)
├── Sasidhar_Chintapalli_Resume.docx  # Resume source (edit this)
├── Sasidhar_Chintapalli_Resume.pdf   # Resume the site links to (generated)
├── scripts/build_resume_pdf.py       # Regenerates the PDF from the .docx
├── favicon.svg
└── CNAME                             # Custom domain → sasidhar.co.in
```

## Design

All pages share `assets/site.css`: IBM Plex Sans for the interface, Source Serif 4 for long-form
text, near-black text on a very light blue-grey background (`#f8fafc`) with one accent colour
(`#1f4e79`). No frameworks or build step; every page is static HTML. The header, footer and
mobile-menu script are repeated in each page, so change them everywhere when you edit one.

## Links

- Website: [sasidhar.co.in](https://sasidhar.co.in)
- LinkedIn: [linkedin.com/in/sasich](https://www.linkedin.com/in/sasich)
- GitHub: [github.com/codersasi](https://github.com/codersasi)
- Medium: [medium.com/@sasidharc](https://medium.com/@sasidharc)

## Updating the resume

Edit `Sasidhar_Chintapalli_Resume.docx` in Word, then regenerate the PDF the site serves:

```bash
python3 scripts/build_resume_pdf.py
```

Requires Google Chrome (used headless to print the PDF). Avoid re-saving the .docx from TextEdit — it strips the fonts, section rules and indents.
