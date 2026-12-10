# Social media playbook

Everything needed to run social media for **Data to Decisions** and **Iconic Freeze** without the original chat.

| File | Use it to |
|---|---|
| [scheduling-how-to.md](scheduling-how-to.md) | Schedule posts in the calendar, understand the automation, fix a post that went out wrong |
| [caption-playbook.md](caption-playbook.md) | Write captions in the house style (rules and copy-paste templates for each platform) |
| [captions/calendar-captions.md](captions/calendar-captions.md) | See the Instagram/Facebook captions used in the calendar |
| [captions/caption-history.md](captions/caption-history.md) | See every caption written so far, including LinkedIn and X |
| [n8n-workflows/](n8n-workflows/) | Restore the posting workflows if n8n breaks (secrets removed) |

## Quick start: schedule the next post

1. Open the brand's calendar sheet and find the next row with Status `Draft`.
2. Set **Publish at** and **Time** (e.g. `7:00 PM`).
3. Write the Instagram/Facebook caption using [caption-playbook.md](caption-playbook.md) and paste it into **Custom caption**.
4. Set **Status** to `Scheduled`.
5. After it posts, post the LinkedIn and X versions by hand.

## Where things live

- **Calendars:** Google Sheets "Data to Decisions" content calendar and "Iconic Freeze" calendar.
- **Drop folders:** each brand's "1 - Drop here" folder in Google Drive.
- **Raw content:** the team's source folders ("DtD REELS - MICHAEL", "ICONIC FREEZE").
- **Automation:** n8n Cloud, `datatodecisions.app.n8n.cloud`.
