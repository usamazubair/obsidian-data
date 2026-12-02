---
tags: [retail-audit, api, app-api]
method: POST
path: /survey/upload-form-images
---
# POST Upload Photos

`POST /survey/upload-form-images` — `multipart/form-data`

**Purpose:** attach the 5 photos to the submission, each under its own question.

## Body
| Field | | |
|---|---|---|
| files | required | repeated, one per photo |
| data | required | text JSON `[{questionId, subQuestionId}]`, **same order** as files |
| submissionId | required | from [[POST Submit Audit]] |

## Logic
1. No files → `"files are required"`. `data` count ≠ files → `"Each data entry must have a matching file, in the same order."`
2. Each entry needs `questionId` and `subQuestionId`.
3. `submissionId` must be a retail-audit submission of **this TM** (same tenant + email), else `"This submission belongs to another user"`.
4. Unknown `questionId` → message, skipped.
5. Slot already has a photo → `"Image already stored…"`, skipped.
6. Nothing new → `"No new images uploaded."`
7. Otherwise replies **at once**: `"Images received. Uploading in the background."`
8. Background: upload to S3, **3 tries** (waits 2 s, 4 s). Only after S3 succeeds is each photo added to its question — and only if that slot is still empty. So the cron never sees a photo that isn't stored.

Rules: [[Photo Upload Rules]]. Picked up by [[Claim Submission]].

## My notes
- 
