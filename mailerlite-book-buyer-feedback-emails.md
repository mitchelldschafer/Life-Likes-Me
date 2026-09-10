# Book Buyer Feedback Sequence — drafted content

Automation: **Book Buyer Feedback Sequence** (`automation_id 198257595162560326`),
account `2339466` / InsightStream. com (Deb's). Trigger: `subscriber_joins_group`
on `Opt-in: Book Buyer` (`198256909974767173`), which Podia populates natively
per-product (see README "New: book buyer feedback flow" below) — no Zapier
involved in this one.

Built **disabled**, same as the other four automations — leave it off until
content below is confirmed and the placeholders are filled in, then activate.

⚠️ **Two placeholders need Deb's input before this can go live:**
1. `[BOOK TITLE]` — the actual book title, used in all three emails.
2. `[REPLACE WITH REVIEW LINK]` in Email 3 — wherever she wants reviews sent
   (Amazon listing, a Podia review page, a Google Form, etc.).

Once both are filled in here, push via `update_automation_email_content`
using the step IDs below, then activate in the dashboard.

| Email | Step ID | Delay before it |
|---|---|---|
| 1. Thank you | `198257596197504373` | immediate (on group join) |
| 2. Check-in | `198257598444602694` | 7 days after Email 1 |
| 3. Feedback ask | `198257599767905821` | 4 days after Email 2 (11 days total) |

---

## Email 1 — "Thanks for grabbing your copy!" (immediate)

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>Yay &mdash; <em>[BOOK TITLE]</em> is officially yours! I&rsquo;m so glad you&rsquo;re here.</p>
<p>There&rsquo;s no right way to read it. Skip around, dog-ear the pages that speak to you, ignore anything that doesn&rsquo;t. Just notice what sticks.</p>
<p>I&rsquo;ll check back in a little while to see how it&rsquo;s landing for you.</p>
<p>Much love,<br>Deb</p>
<p style="font-size: 14px; color: #666;">P.S. I promise not to overflow your inbox &mdash; I&rsquo;ll only pop in every so often.</p>
</div>
```

---

## Email 2 — "How's the book going so far?" (7 days later)

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>You&rsquo;ve had <em>[BOOK TITLE]</em> for about a week now, so I wanted to check in.</p>
<p>How&rsquo;s it landing? Any pages you&rsquo;ve dog-eared, ideas that made you pause, moments that made you laugh (or wince a little)?</p>
<p>No pressure to have finished it &mdash; there&rsquo;s no test at the end. I&rsquo;m just genuinely curious what&rsquo;s showing up for you.</p>
<p>Hit reply and let me know &mdash; I read every one.</p>
<p>Much love,<br>Deb</p>
</div>
```

---

## Email 3 — "Got 2 minutes? We'd love your feedback" (4 days after Email 2)

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>I have a small favor to ask.</p>
<p>If <em>[BOOK TITLE]</em> has given you even one moment of &ldquo;oh, that&rsquo;s exactly it&rdquo; &mdash; would you take two minutes to leave a quick review?</p>
<p style="text-align: center; margin: 28px 0;">
<a href="[REPLACE WITH REVIEW LINK]" style="background:#c0392b; color:#fff; padding:14px 22px; border-radius:4px; text-decoration:none; font-weight:bold; display:inline-block;">
&#9888;&#65039; REPLACE THIS LINK &mdash; Leave a Review &#9888;&#65039;
</a>
</p>
<p>Reviews might seem like a small thing, but they&rsquo;re actually how other people find their way to a book like this one. Your words could be exactly what someone else needs to see.</p>
<p>However you&rsquo;re feeling about it, I&rsquo;d genuinely love to hear &mdash; good, in-progress, or &ldquo;here&rsquo;s what I&rsquo;d change.&rdquo; Just hit reply.</p>
<p>Thank you for being here and for giving <em>[BOOK TITLE]</em> a chance.</p>
<p>Much love,<br>Deb</p>
<p style="font-size: 14px; color: #666;">P.S. If you haven&rsquo;t finished yet, no rush at all &mdash; just save this email and come back to it whenever feels right.</p>
</div>
```
