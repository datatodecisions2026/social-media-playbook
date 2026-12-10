# n8n workflow backups

Exports of the four live posting workflows, taken on 10 Dec 2026.

| File | Workflow in n8n | What it posts |
|---|---|---|
| `dtd-reels.json` | Social Reels Publisher (IG + FB + TikTok) | DtD videos → Instagram, Facebook, TikTok (draft), YouTube Shorts |
| `dtd-carousels.json` | Carousel Publisher | DtD carousels → Instagram, Facebook |
| `iconic-freeze-reels.json` | Iconic Freeze - Reels | IF videos → Instagram, Facebook |
| `iconic-freeze-carousels.json` | Iconic Freeze - Carousels | IF carousels → Instagram, Facebook |

## Secrets were removed

The real tokens are **not** in these files. In each workflow's **Settings** node, these values were replaced with placeholders like `<PASTE_PAGE_TOKEN_HERE>`:

- `PAGE_TOKEN` and `FB_PAGE_TOKEN`: Meta (Instagram/Facebook) page access tokens
- `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`, `TIKTOK_REFRESH_TOKEN` (reels workflows only)

The other logins (Gmail, Google Drive, Google Sheets, Gemini, LinkedIn, YouTube) are stored as **n8n credentials**. The files only reference them by name.

## Restoring a workflow

1. In n8n, choose **Create workflow → ⋯ → Import from file** and pick the JSON file.
2. Open the **Settings** node and paste the real tokens over the placeholders.
3. Open each node that shows a credential warning and select the matching credential (create it first if it doesn't exist).
4. Check the folder and sheet IDs in Settings still point at the right Drive folders and calendar.
5. Turn the workflow **on** (Active).

Only restore if the live workflow is broken or deleted. Importing creates a second copy, so turn off or delete the old one first, or posts will go out twice.
