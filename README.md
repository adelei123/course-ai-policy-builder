# Course AI Policy Builder

A guided activity that helps University of Oregon instructors make course-level decisions about generative AI (GenAI) and turn them into student-facing policy language. Answers are saved only in the instructor's browser; nothing is sent anywhere.

**Release:** FINAL02 (December 2026). It includes the formative feedback revisions and the FINAL01 policy language review.

## Live tool
`index.html` is the tool. To publish it with GitHub Pages:
1. Go to **Settings → Pages**, set Source to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
2. The tool is live at `https://adelei123.github.io/course-ai-policy-builder/`.

Committed changes to `index.html` usually go live within about a minute. A hard refresh may be needed to see them.

## What the tool produces
Depending on the instructor's answers, the activity shows 9–14 screens and ends with:
- **One Syllabus-Ready AI Policy** when the complete policy is 300 words or fewer, or
- **A Syllabus-Ready AI Policy plus a Course AI Policy and Resources page** when it is longer. The syllabus version is a shortened synthesis with a preferred target of 350 words or fewer.

Each output can be edited, copied, downloaded as .txt or Word (.docx), and the complete policy can be printed or saved as PDF.

## Contents
| Path | What it is |
| --- | --- |
| `index.html` | The tool: screens, branching logic and policy language |
| `support.js`, `organic-styles.css` | Runtime and stylesheet `index.html` needs. Keep them next to it. |
| `policy-builder-offline.html` | Self-contained copy that works offline or opened from disk. It does not update when `index.html` changes; rebuild it with each release. |
| `docs/question-progression-and-policy-language-reference.html` / `.docx` | Every screen, option and piece of faculty guidance, with the exact policy language each option generates |
| `docs/scenario-appendix.html` / `.docx` | Complete generated outputs for all 25 built-in scenarios plus 12 more configurations |
| `docs/wcag-2.2-audit-checklist.csv` | WCAG 2.2 audit checklist (Round 3), one row per criterion |
| `source/wcag-audit-report.dc.html` | WCAG 2.2 audit report (Round 3, September 2026). It reads `source/audit-r3.json` and needs `source/support.js`. |

The PDF versions of the two reference documents are made from the `docs/*.html` files (open the file, then Print → Save as PDF).

`index.html` and `source/` pages must be served over http(s), for example GitHub Pages or VS Code's Live Server. If you open them by double-clicking, the browser blocks the files they load. Use `policy-builder-offline.html` for offline use.

## Editing
Open `index.html` in a text editor, or click the pencil icon on github.com.
- **Questions, options and on-screen wording:** the HTML in the top half of the file.
- **Generated policy language:** the JavaScript in the lower half. Shortened syllabus sentences are in constants whose names start with `SYL_`.
- **Branching:** the logic near `STEPS` and `visible(`.

Change only the text inside quotes. Keep quote marks, commas and the double-curly-brace placeholders intact. After an edit, rebuild `policy-builder-offline.html` and the two reference documents so they stay in step.

Designer Mode (built-in test scenarios and the Policy Logic Reference) is switched off in the published files.

## Accessibility status
The Round 3 audit (September 2026) found all WCAG 2.2 Level A and AA web criteria supported, except 4.1.3 Status Messages, which still needs a hands-on screen-reader test (NVDA or VoiceOver). That audit predates the current "Extending your AI policy to individual assignments" screen, which replaced the former assignment-level statement step. The new screen has been checked in code and in the browser but not yet with a screen reader. Accessibility of the Word and PDF output has not been verified.

## Generative AI disclosure
This tool was built with help from Claude, an AI assistant. All content, interactions and design decisions were reviewed, revised and finalized by the project author.
