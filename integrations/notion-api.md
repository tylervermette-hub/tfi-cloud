# Using the TFI Cloud Notion integration (v1.1, 2026-12-01)
The integration can **read** and **insert** only (QA F2). It can't edit, trash or archive anything. Every record is therefore append-only: a change is a new line or a new page, never an edit.

The environment's proxy adds the `Authorization` header for `api.notion.com`. Never send, print, read or log an Authorization header or a key. A 401 means `ACCESS_BLOCKED (auth)`: stop the Notion part of the run.

Headers on every call, and only these: `-H "Notion-Version: 2022-06-28" -H "Content-Type: application/json"`.

Base URL: `https://api.notion.com/v1`.

| Need | Call |
|---|---|
| List a page's child pages | `GET /blocks/<page id>/children?page_size=100`, following `next_cursor`. A child page has `type: child_page`, with the title in `child_page.title`. Its creation time is `created_time` |
| Read a page's lines | `GET /blocks/<page id>/children?page_size=100` |
| Create a page | `POST /pages` with `parent.page_id`, a `title` property, and up to 100 `children` blocks |
| Add lines | `PATCH /blocks/<page id>/children` with `children`. Add `"after": "<block id>"` to place them after a given line |

**Limits:** rich text under 2,000 characters per element; 100 blocks per request; on 429 or 5xx, retry up to 5 times with increasing waits.

**Never:** `PATCH /pages`, `PATCH /blocks/<block id>`, `DELETE`, or `/comments`. The only exceptions are probes N2 and N6, which must fail.
