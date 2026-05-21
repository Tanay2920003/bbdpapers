# BBD PAPERS

BBD PAPERS — Previous-year question papers and notes sharing site, plus
an Android app to browse and download papers on the go.

Website: https://www.bbdcollegepapers.in/

Android app: https://play.google.com/store/apps/details?id=com.echoonetango.apps&hl=en_IN

## About

This project collects previous-year question papers, notes, and related
resources for students. It provides a searchable website and a
lightweight Android app to access materials from mobile devices.

## Key Features

- Browse papers by year, subject, and course.
- Download PDFs and view summaries/notes.
- Contribute new papers or corrections via web upload.
- Mobile-friendly UI and offline access through the Android app.

## Sequence / User Flow (analysis)

This sequence describes the typical path a student takes and why it is
ordered this way:

1. Landing / Search — Users arrive at the homepage and search by subject
   or year (low friction; reduces time-to-result).
2. List & Filters — Results are presented with filters (year, subject,
   exam type) so users can quickly narrow to relevant papers.
3. Paper Detail — Click a paper to see metadata, preview, and notes.
4. Download / View — User downloads the PDF or opens it in-browser; the
   app provides the same action on mobile.
5. Contribute / Report — If a paper is missing or incorrect, users can
   upload files or report issues (keeps library accurate).

Analysis: the flow minimizes clicks to access a PDF while keeping a
clear path for contributions. Search-first reduces cognitive load for
users who already know what they need; filtering and detail pages add
confidence before download.

## How to Showcase

- Link the website and Play Store pages prominently at the top.
- Add screenshots or a short GIF showing: search → list → detail →
  download. Place these in `assets/` and reference them here.
- Mention the app package ID `com.echoonetango.apps` so readers can find
  it directly on Google Play.

## Screenshots

Below are placeholder screenshots that map to the sequence described
above. Replace these files in the `images/` folder with real screenshots
when ready.

- **Landing / Search:**

   ![Landing Search](images/01_landing.png)

- **Results & Filters:**

   ![Results Filters](images/02_list_filters.png)

- **Paper Detail:**

   ![Paper Detail](images/03_paper_detail.png)

- **Download / View:**

   ![Download View](images/04_download_view.png)

- **Contribute / Report:**

   ![Contribute Report](images/05_contribute.png)

- **Android App (Google Play Store):**

   ![Play Store](images/06_playstore.png)

## Contents (recommended)

- `papers/` — PDFs and bibliographic metadata
- `notes/` — Markdown summaries and contributor notes
- `app/` — optional: Android app source or release notes

## Contributing

Please open issues or PRs. For content contributions, include source
metadata (year, subject, exam) when uploading papers.

## License

Add a `LICENSE` file to clarify reuse terms. If you want permissive
reuse, consider the MIT or CC-BY license.
