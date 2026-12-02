# 📄 FILE: APIs/API Upload Photos.md

---
tags: [retail-audit, api, app]
method: POST
path: /survey/upload-form-images
---
# API Upload Photos

`POST /survey/upload-form-images` (multipart)

Used by [[S7 Photo Upload]].

## Body
| Field | | |
|---|---|---|
| files | required | repeated, one per photo |
| data | required | text JSON `[{questionId, subQuestionId}]`, same order as files |
| submissionId | required | from [[API Submit]] |

## Logic
- Only the TM who submitted can upload.
- Slot already filled → skipped.
- Photos go to S3 in the background and are added to the question's `attachments`.

## My notes
- 