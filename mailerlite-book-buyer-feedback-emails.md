# Book Buyer Feedback Sequence — content pushed to MailerLite

Automation: **Book Buyer Feedback Sequence** (`automation_id 198257595162560326`),
account `2339466` / InsightStream. com (Deb's). Trigger: `subscriber_joins_group`
on `Opt-in: Book Buyer` (`198256909974767173`), which Podia populates natively
per-product (see README "New: book buyer feedback flow" below) — no Zapier
involved in this one.

Product: **"Hello, Future Me"** (Podia download product — a guided
journal/collage experience, not a physical/ebook book).

Content below has been pushed into MailerLite via `update_automation_email`
(subject) and `update_automation_email_content` (HTML) for all three steps.
Built **disabled**, same convention as the other four automations — leave it
off until Deb/Mitchell confirm the content looks right in the dashboard,
then activate.

**Email 3 was changed from a review ask to a paid-Substack upsell.** Podia
has no native review/rating collection (confirmed — only a manual,
creator-typed Testimonials page block), so rather than bolt on a third-party
review widget, Deb wants engaged buyers routed to her paid Substack
(https://substack.com/@lifelikesme) instead.

| Email | Step ID | Delay before it |
|---|---|---|
| 1. Thank you | `198257596197504373` | immediate (on group join) |
| 2. Check-in | `198257598444602694` | 7 days after Email 1 |
| 3. Substack upsell | `198257599767905821` | 4 days after Email 2 (11 days total) |

---

## Email 1 — "Thanks for grabbing your copy!" (immediate)

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>Yay &mdash; <em>Hello, Future Me</em> is officially yours! I&rsquo;m so glad you&rsquo;re here.</p>
<p>There&rsquo;s no right way to move through it. Skip around, write by hand or use the fillable digital version, ignore anything that doesn&rsquo;t call to you. Just notice what sticks.</p>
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
<p>You&rsquo;ve had <em>Hello, Future Me</em> for about a week now, so I wanted to check in.</p>
<p>How&rsquo;s it landing? Any prompts that stopped you in your tracks, a postcard you&rsquo;ve written to future you, a moment that made you laugh (or wince a little)?</p>
<p>No pressure to have finished it &mdash; there&rsquo;s no test at the end. I&rsquo;m just genuinely curious what&rsquo;s showing up for you.</p>
<p>Hit reply and let me know &mdash; I read every one.</p>
<p>Much love,<br>Deb</p>
</div>
```

---

## Email 3 — "If this stirred something in you..." (4 days after Email 2)

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>By now you&rsquo;ve spent some time with <em>Hello, Future Me</em> &mdash; and I hope it stirred something. A memory, a question, a version of you that&rsquo;s been waiting to be heard.</p>
<p>If it did, I want to invite you somewhere that conversation keeps going.</p>
<p style="text-align: center; margin: 28px 0;">
<a href="https://substack.com/@lifelikesme" style="background:#c0392b; color:#fff; padding:14px 22px; border-radius:4px; text-decoration:none; font-weight:bold; display:inline-block;">
Join the conversation on Substack
</a>
</p>
<p>It&rsquo;s where I go deeper than I do anywhere else &mdash; the ideas <em>Hello, Future Me</em> only had room to gesture at, more of the questions I&rsquo;m sitting with, and more of you and future you than I could fit into one small guided experience.</p>
<p>No pressure, no urgency. Just an open door, whenever you&rsquo;re ready to keep going.</p>
<p>Much love,<br>Deb</p>
<p style="font-size: 14px; color: #666;">P.S. Whatever you decide, thank you for spending this time with <em>Hello, Future Me</em>. That alone means something.</p>
</div>
```
