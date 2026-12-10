# Course-AI-Policy-Builder-FINAL02 — File Manifest
Repository: https://github.com/adelei123/course-ai-policy-builder (branch `main`)
Package: `Course-AI-Policy-Builder-FINAL02.zip`. Paths below are relative to the repository root, and the ZIP uses the same paths.

## Replace (file already in the repo; upload the new version over it)
| Path |
| --- |
| `README.md` |
| `index.html` |
| `support.js` |
| `organic-styles.css` |
| `docs/wcag-2.2-audit-checklist.csv` |
| `source/wcag-audit-report.dc.html` |
| `source/audit-r3.json` |

`support.js`, `organic-styles.css`, the CSV, and the two `source/` files have the same content as the copies already in the repo; only the line endings may differ. Replacing them is optional but keeps the repo exactly in step with the package.

## New (upload; not in the repo yet)
| Path |
| --- |
| `policy-builder-offline.html` |
| `docs/question-progression-and-policy-language-reference.html` |
| `docs/question-progression-and-policy-language-reference.docx` |
| `docs/scenario-appendix.html` |
| `docs/scenario-appendix.docx` |
| `source/support.js` |

## Delete (in the repo now; not part of the release)
| Path | Reason |
| --- | --- |
| `question-progression-reference.dc.html` | Superseded progression reference (retired content) |
| `question-progression.doc` | Superseded |
| `source/question-progression-reference.dc.html` | Superseded |
| `docs/question-progression.doc` | Superseded |
| `source/doc-page.js` | Used only by the superseded reference |
| `doc-page.js` | Used only by the superseded reference (root duplicate) |
| `wcag-audit-report.dc.html` | Root duplicate of `source/wcag-audit-report.dc.html` |
| `audit-r3.json` | Root duplicate of `source/audit-r3.json` |
| `wcag-2.2-audit-checklist.csv` | Root duplicate of `docs/wcag-2.2-audit-checklist.csv` |
| `styles.css` | Duplicate stylesheet; not referenced |
| `_ds/organic-ab113aa8-96f5-437d-bb85-a58e97418229/styles.css` | Duplicate stylesheet; not referenced (delete the folder) |
| `organic-ab113aa8-96f5-437d-bb85-a58e97418229/styles.css` | Duplicate stylesheet; not referenced (delete the folder) |

## Retain (keep as is)
Every file that stays in the repo is in the package, so each one is listed under Replace or New. Nothing that is outside the package needs to stay. After uploading, the repository should contain exactly these 13 files:

```
README.md
index.html
organic-styles.css
policy-builder-offline.html
support.js
docs/question-progression-and-policy-language-reference.docx
docs/question-progression-and-policy-language-reference.html
docs/scenario-appendix.docx
docs/scenario-appendix.html
docs/wcag-2.2-audit-checklist.csv
source/audit-r3.json
source/support.js
source/wcag-audit-report.dc.html
```

If the repository has Pages or other settings files that this package doesn’t list (for example `.nojekyll` or a `CNAME`), keep them. None was found when the repo was last read.

## Upload steps on github.com
1. Unzip `Course-AI-Policy-Builder-FINAL02.zip`.
2. In the repository, choose **Add file → Upload files**. Drag in the contents of the unzipped folder (not the folder itself) so the paths match. Commit to a new branch `final02-release`.
3. On that branch, delete each file in the Delete table (open the file → ⋯ → Delete file), committing each deletion to the same branch.
4. Open a pull request from `final02-release` into `main`, review it, and merge using the commit message in `FINAL02 Release Report.md`.
5. Run the post-deployment checks in Section 8 of the release report.
