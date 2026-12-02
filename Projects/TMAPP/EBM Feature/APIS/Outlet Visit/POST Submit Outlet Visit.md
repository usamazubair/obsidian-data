---
tags: [ebm, api]
method: POST
path: /survey/form-submit
---
# POST Submit Outlet Visit

`POST /survey/form-submit` — JSON.

**Purpose:** save a completed visit checklist.

## Body
```json
{
  "city": "lahore", "category": "all",
  "routeCode": "R123", "shopCode": "S456",
  "conductedAt": "2026-12-02T10:30:00Z", "startedAt": "2026-12-02T10:20:00Z",
  "responses": [
    { "questionId": "1764660000001", "question": "CHOCO — Stockout", "answer": "Follow-up required",
      "followUp": [
        { "questionId": "1764660000001", "question": "What needs to happen next?", "answer": "Deliver 2 cartons" },
        { "questionId": "1764660000001", "question": "", "answer": "Due: next visit" },
        { "questionId": "1764660000001", "question": "", "answer": "2026-12-05" } ] }
  ],
  "feedback": { "subject": "Display", "message": "Shelf broken" }
}
```
| Field | | |
|---|---|---|
| city, routeCode, shopCode | required | |
| conductedAt | required | |
| responses | required | non-empty |
| category | optional | default `all` |
| startedAt, feedback | optional | |

## Logic
1. Validate the required fields (400 otherwise).
2. Insert into `tmg-shop-submission` with `type: "ebm-outlet-survey"`, `submittedBy`, `userEmail`, `userName`, `attachments: []`, `formData: {}`.
3. Any response with a non-empty `followUp` → `formData.type = "follow-up"`, `dueDate` = the answer that parses as a date, `dueType` = `due-next-visit` / `due-next-call`. [[Follow-up Lifecycle]]
4. `feedback` with subject or message → saved, `formData.formAvailable = true`.
5. Return today's visited count (same block as home). [[Daily Shop Lock]]

## Response
`{ "message": "Survey Submitted Successfully", "submissionId": "...", "visited": {count, total, allDone, title, description} }`

Next: [[POST Upload Visit Images]].

## My notes
- 
