# Scheduling how-to

How posts get from Google Drive to Instagram, Facebook, TikTok and YouTube, and what to do when something goes wrong.

## The pieces

| Piece | What it is |
|---|---|
| **n8n Cloud** (`datatodecisions.app.n8n.cloud`) | Runs four workflows: DtD Reels, DtD Carousels, Iconic Freeze Reels, Iconic Freeze Carousels. Backups are in [n8n-workflows/](n8n-workflows/). |
| **Calendar sheets** (Google Sheets) | One per brand: "Data to Decisions" (tab *Untitled*) and "Iconic Freeze" (tab *Calendar*). Each row is one post. |
| **"1 - Drop here" folders** (Google Drive) | One per brand. Finished videos (with a matching `.jpg` cover) and carousel folders go here. |
| **Posted / Needs attention folders** | After posting, files are moved to the Posted folder (by month). Failed posts go to Needs attention, with a notes file. |
| **Gemini** | Writes the caption when the Custom caption column is empty. |

## When it runs

Every day at **7:05, 10:05, 13:05, 16:05, 19:05 and 22:05** (Lagos time). Each run posts **at most one** due item per workflow. You don't need to start it by hand.

## Calendar columns

| Column | Meaning |
|---|---|
| A **File name** | Must match the video file name (with `.mp4`) or the carousel folder name exactly. |
| B **Publish at** | Date, e.g. `2026-12-14`. Empty = post as soon as possible. |
| C **Time** | e.g. `7:00 PM`. The post goes out at the first run at or after this time (so 7:00 PM → about 7:05–7:15 PM). |
| D–G **Instagram / Facebook / TikTok / YouTube** | `yes` or `no`. Carousels can only go to Instagram and Facebook. |
| H **Custom caption** | If filled, used on Instagram and Facebook instead of Gemini's caption. **Recommended for every post.** |
| I **Status** | `Draft` = not scheduled. `Scheduled` = post when due. The workflow sets `Posting`, then `Posted` or an error. |
| J–M **Links** | Filled in by the workflow after posting. TikTok shows "Draft sent to inbox". |
| N **Notes** / O **Posted at** | Filled in by the workflow. |

## How to schedule a post

1. Make sure the video and its `.jpg` cover (same name) are in the brand's **"1 - Drop here"** folder. New files are added to the calendar automatically as `Draft` within a few hours.
2. In the calendar row, set **Publish at** (date) and **Time**.
3. Check the platform columns (`yes`/`no`).
4. Paste the Instagram/Facebook caption into **Custom caption**. Templates are in [caption-playbook.md](caption-playbook.md).
5. Set **Status** to `Scheduled`.
6. After it posts, you get a result email. Post **LinkedIn and X by hand** (they aren't automated).
7. For TikTok, open the draft in the TikTok app inbox, paste the TikTok caption and post it.

## Things to know

- **Don't put test files in the "1 - Drop here" folders.** Anything there can be posted automatically.
- **Posting by hand:** if you post something yourself, set its calendar row to anything other than `Scheduled` (e.g. `Posted manually`). Otherwise the workflow may post it again.
- **Reposting:** a row marked `Posted` is never posted again. To repost, delete the old post, move the files back from the Posted folder to "1 - Drop here", and set the row back to `Scheduled`.
- **A row with a problem** (bad date, missing file, no platform) is flagged in the Notes column, and you get an email.

## When a caption goes out wrong

If **Gemini is down** at posting time, the workflow retries 3 times (5 seconds apart). If it still fails, it posts with a bare fallback caption: just the title and one hashtag. This happened on 3 Dec 2026.

- **Prevention:** always fill in the Custom caption column. Then Gemini isn't needed.
- **Fix after the fact:** Instagram doesn't let automations change a caption. Open the post in the app, tap ⋯ → Edit, and paste the right caption. Do the same on Facebook.

## Instagram / Facebook / TikTok accounts

- The Meta page tokens and the TikTok keys live in each workflow's **Settings** node in n8n (they are removed from the backups in this repo).
- If posting to Meta or TikTok starts failing with an authorisation error, the token has expired. Generate a new one and paste it into the Settings node.
