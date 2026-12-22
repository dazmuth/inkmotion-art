# Portfolio page: inkmotion.art/aaron

Status (12/22/2026): version 1 is uploaded to the repo. Draft 2 is approved with edits and delivered as `inkmotion_aaron_page_v2.zip`; not yet confirmed as uploaded. The `/founder` redirect is in the same zip. Preview: https://claude.ai/artifact/H2q9icEmMf7KyNrnoGroHh

## Draft 2 changes (AJ's request)
- Header shows only email and LinkedIn.
- "Aaron Johnson" intro in the blue band, then "Excerpts from Portfolio". AJ supplied both texts; use them word for word.
- Video sits to the right of the "Excerpts from Portfolio" text (below it on phones).
- Approved wording: "delivered on any budget" and "(PMP), and ScrumMaster (CSM)".
- Button: "Click here to request project artifacts for my work with F5 and Nordstrom".
- Clicking a document picture opens the full document as an image, with an X to close.
- One image per document in `aaron/images/ECA_*.png`. It serves as both the card picture and the full view.
- The F5 and Nordstrom block is one button that opens an email.

## Where things live (repo `dazmuth/inkmotion-art`, branch `main`)
- `aaron/index.html`, `aaron/images/`, `aaron/fonts/`
- `founder/index.html` redirects to `/aaron/`; `404.html` catches other `/founder...` links

## How to change things
- Document: AJ sends the updated Word file and gets back an image with the same name to upload to `aaron/images/`.
- Video: replace the ID `d4-ggbGcFRA` in `aaron/index.html` (two places). The video is vertical (about 9:16).

## Decisions
- No PDFs or downloads. Resume and cover letter are not posted.
- Contact: aaron@inkmotion.art
- No line about when the documents were written.
- Remaining differences between the ECA documents are left as they are on purpose. Don't raise them again.
