# Francis E. Reyes — E-Portfolio

A single-page portfolio website for **Francis E. Reyes** — Technology for Teaching and Learning 1 (TTL 1), 1st Semester 2026.

## How to open

Just double-click **`index.html`** — it opens in any modern browser. No internet connection or server needed (the only online bits are the Google Fonts and the Advocacy video link).

## Tabs

| Tab | Contents |
| --- | --- |
| **Home** | Hero intro "Francis E. Reyes E-Portfolio", profile photo, quick links to each section |
| **Course Subject** | TTL 1 course info — code, instructor, semester, topics covered |
| **Activities** | All 13 activities with descriptions, full photo galleries, certificate PDF, PPTX download, advocacy video link |
| **Reflection** | Full overall reflection text + key takeaways |
| **About the Author** | Bio, hobbies, facts, and author photos |

## Theme

Masculine / strong look: dark slate background, electric-blue + amber accents, bold condensed display type, sharp industrial corners.

## Project structure

```
e-portfolio/
├── index.html          <- the whole site (open this)
└── assets/
    ├── img/
    │   ├── profile.jpg            Home hero photo
    │   ├── author/                About the Author photos
    │   └── activities/            Activity screenshots by folder
    └── files/
        ├── certificate.pdf        Arden University certificate (embedded + downloadable)
        └── Build-It-Diagnose-It-Make-It-Boot.pptx  Gamma PowerPoint (downloadable)
```

## Note

`build_assets.py` copies the images from the original source folders into `assets/`. Run it again with Python if you add/update source photos:

```
py build_assets.py
```
