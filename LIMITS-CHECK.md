# Monthly limits check: January 2027

Run on 1 Jan 2027, from main at 872cc49.

**No December check happened.** The routine fired on 1 Dec 2026, but the notification did not reach this session until 1 Jan 2027, together with the January fire. This one run covers both months.

**Result:**
- **Changed:** the WhatsApp page. WhatsApp's help page can now be read, and it clearly contradicts two statements on the site. See "Changes made" below.
- **Not changed:** the "checked" date stays at 29 Sep 2026, for two reasons:
  - Microsoft's own pages still disagree about Outlook.com (20 MB vs 25 MB).
  - The site's "16 MB is where WhatsApp stops re-compressing" is neither stated nor ruled out by WhatsApp's page.

Delete this file (and SETUP-CHECK.md, which is already on main) before merging, or merge only the change to src/video/compress-video-for-whatsapp.njk.

PR #13 (November) is still open. It has no site changes, so it can be closed.

## Results

| Limit on the site | Where it appears | Status |
|---|---|---|
| Discord free upload limit 20MB (raised from 10MB in August 2026) | video/compress-video-for-discord, video/compress-video-to-8mb, index, about | Confirmed from search result (page behind a bot check) |
| Gmail attachments 25MB | video/compress-video-for-email, video/compress-video-to-25mb, index | Confirmed |
| Outlook.com attachments 20MB | video/compress-video-for-email, video/compress-video-to-25mb, index | Could not be checked (official sources disagree) |
| Exchange work accounts often default to 10MB | video/compress-video-for-email | Confirmed |
| GitHub refuses files over 100MB in a repository | video/compress-video-to-100mb | Confirmed |
| WhatsApp gallery/video button up to 2GB, re-encoded; documents have a smaller cap | video/compress-video-for-whatsapp (first fact) | **Changed**: the official page says documents go up to 2 GB, and videos have a default limit of 100MB (720p) or 64MB (480p) |
| WhatsApp re-encodes to "roughly 720p with settings tuned for slow connections" | video/compress-video-for-whatsapp (second fact) | **Changed**: the official page says 720p on a faster connection, 480p on a slower one |
| WhatsApp: 16MB is where it stops re-compressing (limit.big, caption, target) | video/compress-video-for-whatsapp | Could not be checked (the official page neither states nor rules it out) |

## Details

### Discord: 20MB free upload limit
- URL: https://support.discord.com/hc/en-us/articles/25444343291031-File-Attachments-FAQ
- The page itself returns HTTP 403 (a "Just a moment..." bot check).
- Text from that same page, as the web search tool returned it: "as of August 2026, the free upload limit is 20MB (up from 10MB)". It adds that Discord "is experimenting with limits, and select users may have the ability to upload larger file sizes."
- Note: the search tool returns a summary rather than the raw snippet, so this wording may be slightly paraphrased. The number and the date match the site.
- Side note, not a figure the site uses: an older Discord article, "Discord Account Caps, Server Caps, and More" (https://support.discord.com/hc/en-us/articles/33694251638295), still lists the free tier at 10MB. It predates the August 2026 change.
- Status: **confirmed from search result (page behind a bot check)**.

### Gmail: 25MB attachments
- URL: https://support.google.com/mail/answer/6584?hl=en&co=GENIE.Platform%3DDesktop
- Wording: "For personal Gmail accounts, the limit is 25 MB."
- Status: **confirmed**.

### Outlook.com: 20MB attachments
- URL 1: https://support.microsoft.com/en-us/office/reduce-attachment-size-to-send-large-files-with-outlook-8c698842-b462-4a4c-8d53-5c5dd04f77ef
  - Wording: "For internet email accounts such as Outlook.com or Gmail, the email size limit is 20 megabytes (MB)."
- URL 2: https://support.microsoft.com/en-us/outlook/sending-limits-in-outlook-com
  - Wording, under "What's the file attachment size limit in Outlook.com?": "The attachment size limit for files is 25 MB."
- URL 3: https://support.microsoft.com/en-US/Support/known-issues/unable-to-attach-files-in-outlook-com
  - Wording: "The size limit for an email in Outlook.com is 25 MB." (The page says it was last updated 6 November 2023.)
- Unchanged since October: the two pages that are specifically about Outlook.com say 25 MB. The page about the Outlook app says 20 MB, and it also gives Gmail 20 MB, while Google's own page says 25 MB.
- Status: **could not be checked (contradictory official sources)**. No change made.
- For Tom: the pages that are specifically about Outlook.com point to 25MB. If you agree, these would change:
  - On the email page: the description, intro, limit.big ("20 MB"), the limit caption and the first fact.
  - On the 25MB page: the first fact.
  - On the index page: the fact "20MB for Outlook".
  - The suggested 15MB target on the email page stays safe either way.

### Exchange work accounts: often 10MB by default
- URL: https://support.microsoft.com/en-us/office/reduce-attachment-size-to-send-large-files-with-outlook-8c698842-b462-4a4c-8d53-5c5dd04f77ef
- Wording: "For Exchange accounts (business email), the default email size limit is 10 MB."
- Status: **confirmed**.

### GitHub: refuses files over 100MB
- URL: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
- Wording: "GitHub blocks files larger than 100 MiB."
- Note: 100 MiB is 104.9 MB, so a file just under 100MB is accepted, as the site says.
- Status: **confirmed**.

### WhatsApp
- URL: https://faq.whatsapp.com/453914586839706/?cms_platform=web ("How to send media, contacts, or location"). It loaded in full this month. https://faq.whatsapp.com/164676891531296/?locale=en_US returned the same article.
- Wording, under "Send photos, videos, documents, PDFs, stickers or contacts":
  - "The maximum allowed document size is 2 GB."
  - "For users with a faster internet connection, the default video size limit is 100MB and 720p resolution."
  - "For users with a slower internet connection, the default video size limit is 64MB and 480p resolution."
  - "For documents, the maximum file size allowed is 2 GB."
- What the site said:
  - "Sent from the gallery or video button it allows up to 2GB but re-encodes it. Sent with the paperclip as a document it keeps the original quality, with a smaller cap."
  - "WhatsApp squeezes video down to roughly 720p with settings tuned for slow connections".
- The official page clearly shows different numbers. The 2 GB cap belongs to documents, not videos, and videos sent as media have a default limit of 100MB at 720p, or 64MB at 480p on a slower connection. Status: **changed** (see below).
- The site's "16 MB" figure (limit.big, the caption "The size WhatsApp stops re-compressing your video", target 16) is not mentioned on the official page, either way. Status: **could not be checked**. No change made. For Tom: the chips already offer 64 and 100. You may want to rethink the caption, since the official page gives 100MB and 64MB as the default video limits.

## Changes made
- src/video/compress-video-for-whatsapp.njk, first fact:
  - Before: "WhatsApp's limits are confusing because the app treats the same file three ways. Sent from the gallery or video button it allows up to 2GB but re-encodes it. Sent with the paperclip as a document it keeps the original quality, with a smaller cap. Older guides saying a flat 16MB are out of date."
  - After: "WhatsApp's limits are confusing because the app treats the same file two ways. Sent as a video it is re-encoded, with a default limit of 100MB at 720p on a fast connection and 64MB at 480p on a slow one. Sent with the paperclip as a document it keeps the original quality, up to 2GB. Older guides saying a flat 16MB are out of date."
- src/video/compress-video-for-whatsapp.njk, second fact:
  - Before: "WhatsApp squeezes video down to roughly 720p with settings tuned for slow connections, so a clip..."
  - After: "WhatsApp squeezes video down to 720p, or 480p on a slow connection, so a clip..."
- `checked` in src/_data/site.json stays at "29 Sep 2026".
- Build: `npm install` and `npx @11ty/eleventy` ran cleanly on this branch ("Copied 19 Wrote 32 files", Eleventy v3.1.6), and the built WhatsApp page shows the new text.
