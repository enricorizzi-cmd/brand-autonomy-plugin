---
name: publish-social-posts
description: Prepare, publish or schedule a company's posts with Brand Autonomy on Facebook, Instagram, LinkedIn and Google Business Profile. Use when the person asks to write, publish, schedule, move or cancel a post through Brand Autonomy, including Facebook and Instagram stories, reels and carousels, or to plan the company's posts for a week or a month.
---

# Publish and schedule posts

Answer in the person's language, in plain words.

## Before writing

1. Choose the company with `brand_autonomy_workspaces`.
2. Check the connected channels: `brand_autonomy_resources` for Facebook and Instagram, `brand_autonomy_linkedin_status` for LinkedIn, `brand_autonomy_google_status` for the Google profile.
3. Read `brand_autonomy_company_context` once per conversation and follow its tone, facts and limits. If a price, a date or a condition is missing, ask.

## Draft or publish

- "Prepare", "suggest" or "plan" means a draft. Show the text, or save it in the calendar with `brand_autonomy_editorial_save` if the person wants to keep it. Saving writes the draft in Brand Autonomy; it is not published.
- Publish or schedule only when the person clearly asks for it, and only on the channels they named. If you wrote the text, show it before publishing.
- For a scheduled post, state the date, the time and the time zone.

## Which tool for which channel

| Channel | Publish now | Schedule |
| --- | --- | --- |
| Facebook or Instagram, one destination | `brand_autonomy_publish` | `brand_autonomy_schedule` |
| Several Facebook or Instagram destinations, up to 10 different ones | `brand_autonomy_publish_multi` | `brand_autonomy_schedule` |
| LinkedIn Page or profile | `brand_autonomy_linkedin_post` | the same tool with `scheduledFor` |
| Google Business Profile, text updates | `brand_autonomy_google_post` | the same tool with `scheduledFor` |

A scheduled time is always a full date and time with its UTC offset, never a date alone.

- For Facebook and Instagram posts with images or videos, run `brand_autonomy_preview` first and pass the `previewLock` it returns with exactly the same `targets`. If a destination, the text, a file, the order of the files or the format changes, run the preview again.
- Never swap a file for another one. Each tool describes its own formats and limits: follow those rather than guessing.

## Plan a week

1. Look at what is already scheduled with `brand_autonomy_editorial_calendar`, so the plan does not repeat it.
2. Propose a few posts with day, channel, text and the picture that is needed.
3. Save them as drafts only if asked, and schedule them only after a clear yes.

## After publishing

- Report each channel separately, with the link when the service returns one. One channel can succeed while another fails.
- Say "published" only when the service confirms it.
- If an outcome is uncertain, do not send the post again. For Facebook and Instagram check it with `brand_autonomy_operation_status` and, if it is still uncertain, `brand_autonomy_reconcile`. For LinkedIn and Google read the channel's status tool. If it is still not clear, ask the person to look on the channel itself.
- Cancel or move a scheduled post only when asked.
