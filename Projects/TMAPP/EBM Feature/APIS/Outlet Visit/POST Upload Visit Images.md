---
tags: [ebm, api]
method: POST
path: /survey/upload-form-images
---
# POST Upload Visit Images

`POST /survey/upload-form-images` — multipart.

**Purpose:** attach photos to a visit (completed or missed).

## Body
| Field | | |
|---|---|---|
| files | required | 1–2 images |
| submissionId | required | from [[POST Submit Outlet Visit]] or [[POST Mark Visit Missed]] (plain id or JSON string) |

EBM sends no `data` field.

## Logic
1. No files → 400. More than 2 → 400 `"A maximum of 2 images is allowed per visit"`.
2. Submission must be this user's, this tenant, type `ebm-outlet-survey` or `ebm-outlet-survey-missed` → else 404.
3. Existing + new > 2 → 400.
4. Upload to S3 (all at once), then `$push` into `attachments`.

## Response
`{ "message": "Images uploaded successfully", "attachments": [...] }`

## My notes
- 
