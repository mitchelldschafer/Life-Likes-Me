# MailerLite welcome-email content — pushed live 2026-08-25

All five emails below (subject, plain text, and HTML) have been
successfully written into MailerLite via `mcp__MailerLite__update_automation_email`
and `mcp__MailerLite__update_automation_email_content`. This file is now a
record of that content, kept for reference if it ever needs to be
re-pushed or edited.

**History, for context:** every push attempt before 2026-08-25 failed with
`Sender email must be authenticated before you can send from this address.`
Root cause: the account's *default sender identity* (`GET api/account` →
`sender_email`) was `deb@debpurdy.com`, and every automation email step
inherited that at creation — `lifelikesme.com` showing Authenticated in
Domains settings didn't retarget it. That field isn't editable via the API
(`PUT api/account` → "You are not authorized to update this field"), so it
required Mitchell to fix it in the dashboard: **Settings → Sender Details**
(distinct from Company/Address Details, which doesn't affect sending) →
change the default sender to `deb@lifelikesme.com`. Once that was saved,
the retry succeeded on the first attempt for all five emails.

**Still open:** the Spark Experiments "Day One" email's download button
still has `#REPLACE-WITH-HOSTED-PDF-LINK` as its href. The PDF is uploaded
to MailerLite's File Manager, but that feature has no public API endpoint
to read back the hosted URL — see "Still needed" below.

Source letters: `d11d6f4f-General_Optin_letter.docx`,
`8c7c77bb-Joy_Lab_Opt_in_Letter_1.docx`,
`ccb69931-Shame_Department_Optin_Letter.docx`,
`bdc954f6-Spark_Experiments_Opt_In.docx`, all provided by Deb. Content below
is transcribed verbatim from those files.

## Automation IDs (account 2339466 / InsightStream. com)

| Automation | automation_id | Email step(s) |
|---|---|---|
| Welcome: Joy Lab | `196801653964277318` | step_index 0 |
| Welcome: Shame Department | `196801657905874418` | step_index 0 |
| Welcome: General Opt-in | `196801661584278802` | step_index 0 |
| Welcome: Spark Experiments | `196801665637024904` | step_index 0 (Day One), 4-day delay, step_index 1 (Day Five) |

Each automation triggers on `subscriber_joins_group` for its matching group
(see README for group IDs). All four were created **disabled** — leave them
that way until content is confirmed in the dashboard, then activate.

Do **not** add a "move to group: Newsletter" step inside these automations —
MailerLite's automation API has no action-step type for it (dashboard-only
feature). Instead each Zap already assigns the subscriber to both their
specific opt-in group AND `Newsletter — Life Likes Me` in the same action, so
the automations only need email + delay steps.

---

## Welcome: Joy Lab (automation_id 196801653964277318, step_index 0)

Subject: `You're on the Joy Lab list!`

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>I&rsquo;m so glad you&rsquo;re interested in Joy Lab! You&rsquo;ll be the first to hear about upcoming gatherings and experiences.</p>
<p>This is a place to get curious about what happens when you make more room for fun, connection, creativity and the things that fill you up.</p>
<p>But mostly, it&rsquo;s a chance to get together with other interesting women, have conversations we don&rsquo;t always make time for and play with some ideas.</p>
<p>No homework. No self-improvement project. Just self-discovery, conversation and fun experiments.</p>
<p>You&rsquo;ll hear from me when there&rsquo;s a new Joy Lab experience to tell you about. And, from time to time, I&rsquo;ll also share some of what I&rsquo;m exploring through Life Likes Me.</p>
<p>I&rsquo;m so happy you found your way here.</p>
<p>Much love,<br>Deb</p>
<p style="font-size: 14px; color: #666;">P.S. I&rsquo;ll pop into your inbox occasionally, but I promise not to wear out my welcome. I don&rsquo;t like an overflowing inbox either!</p>
</div>
```

---

## Welcome: Shame Department (automation_id 196801657905874418, step_index 0)

Subject: `You're on the list!`

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi there,</p>
<p>I&rsquo;ll let you know when the next Visitors Day at the Shame Department is scheduled, so you can come and meet the people working behind the scenes.</p>
<p>Your perfectionist. Your people pleaser. Your overthinker. The part of you still maintaining a surprisingly detailed &ldquo;times when I dropped the ball&rdquo; file. They&rsquo;ve been busy.</p>
<p>Visitors Day is a chance to meet these characters with curiosity, creativity and a sense of humor, and maybe discover that the parts of ourselves we&rsquo;ve spent years judging aren&rsquo;t as terrible as we thought.</p>
<p>There will be magazines. There will be scissors. There will be glue sticks. There will almost certainly be some questionable personnel decisions.</p>
<p>I&rsquo;ll be in touch when the next workshop is scheduled. From time to time, I&rsquo;ll also share some of what I&rsquo;m exploring and creating through Life Likes Me.</p>
<p>I&rsquo;m so happy you are here.</p>
<p>Much love,<br>Deb</p>
<p style="font-size: 14px; color: #666;">P.S. I promise to be a considerate guest in your inbox. I&rsquo;ll only stop by occasionally.</p>
</div>
```

---

## Welcome: General Opt-in (automation_id 196801661584278802, step_index 0)

Subject: `Come on in!`

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>I&rsquo;m so glad you found your way to Life Likes Me.</p>
<p>We&rsquo;re here to see what happens when we stop worrying quite so much about becoming our &ldquo;best&rdquo; selves and get more interested in becoming our favorite selves.</p>
<p>From time to time, I&rsquo;ll pop into your inbox to share something new, something I&rsquo;ve been thinking about or an invitation to come play.</p>
<p>Mostly, I hope Life Likes Me keeps you curious about what else might be possible when you say &ldquo;yes&rdquo; to what&rsquo;s calling you.</p>
<p>I&rsquo;m happy you&rsquo;re here.</p>
<p>Much love,<br>Deb</p>
<p style="font-size: 14px; color: #666;">P.S. I promise to be a considerate guest in your inbox. I&rsquo;ll stop by occasionally with something to think about, try or join.</p>
</div>
```

---

## Welcome: Spark Experiments — Email 1 "Day One" (automation_id 196801665637024904, step_index 0)

Subject: `Your Spark Experiments Are Here!`

**⚠️ Contains a placeholder download link — see "Still needed" below before activating.**

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>I&rsquo;m so glad you&rsquo;re here.</p>
<p>Here&rsquo;s your copy of <em>Spark Experiments: 3 Simple Ideas to Invite More Joy, Fun and Possibility into Everyday Life.</em></p>
<p style="text-align: center; margin: 28px 0;">
<a href="#REPLACE-WITH-HOSTED-PDF-LINK" style="background:#c0392b; color:#fff; padding:14px 22px; border-radius:4px; text-decoration:none; font-weight:bold; display:inline-block;">
&#9888;&#65039; REPLACE THIS LINK &mdash; Download Spark Experiments &#9888;&#65039;
</a>
</p>
<p>This is an invitation to play. Follow your curiosity. Try something just because it sounds fun. See what happens.</p>
<p>There&rsquo;s no right way to use this. Browse. Skip around. Circle things. Try something. Ignore anything that doesn&rsquo;t appeal to you.</p>
<p>Just notice the ideas that make something inside you say, <em>Ooh...that sounds fun.</em></p>
<p>That&rsquo;s your spark!</p>
<p>Much love,<br>Deb</p>
</div>
```

## Welcome: Spark Experiments — Email 2 "Day Five" (automation_id 196801665637024904, step_index 1, after a 4-day delay)

Subject: `What's Calling You?`

```html
<div style="font-family: Georgia, 'Times New Roman', serif; font-size: 16px; line-height: 1.6; color: #2b2b2b; max-width: 560px; margin: 0 auto; padding: 24px 12px;">
<p>Hi {$name},</p>
<p>There&rsquo;s a line in Spark Experiments that pretty much sums up why I created the whole thing:</p>
<p style="font-style: italic; margin: 20px 0;">Pay attention to what&rsquo;s calling you.</p>
<p>
That thing that gives your heart a little jolt.<br>
The idea that won&rsquo;t leave you alone.<br>
That place you&rsquo;d love to visit.<br>
The people who feel like your people.<br>
The class that sounds ridiculously fun.<br>
The tiny pleasures you want more of.
</p>
<p>And if you&rsquo;re out of touch with what&rsquo;s calling you, you&rsquo;re in the right place. We&rsquo;ll explore that together.</p>
<p>I&rsquo;m interested in what happens when we stop treating those things as frivolous and start treating them as information. I think life is offering us little invitations to more joy, love, connection, creativity and possibility.</p>
<p>All we need to do is say &ldquo;yes&rdquo; more often.</p>
<p>That&rsquo;s the idea behind Life Likes Me. I&rsquo;m really happy you found your way in.</p>
<p>Now go out and play!</p>
<p>Much love,<br>Deb</p>
<p style="font-size: 14px; color: #666;">P.S. And don&rsquo;t worry, I&rsquo;m not about to bombard you with emails. That&rsquo;s too much for both of us!</p>
</div>
```

---

## Still needed

Everything about the four welcome automations is done — all ✅ as of
2026-08-25:

1. ~~Spark Experiments PDF hosted link~~ ✅ Done. Mitchell uploaded
   `34e23dc2-Spark_Experiments.pdf` to MailerLite's File Manager and shared
   its URL:
   `https://storage.googleapis.com/mailerlite-uploads-prod/s2339466/bjwKeC9qdqyEwOlHXfAQ19dK9uVY5kqvqJMtJec0.pdf`.
   Pushed into both the HTML button and the plain-text version of Email 1
   (they're separate fields in MailerLite — updating one doesn't update
   the other).
2. ~~Activate all four automations~~ ✅ Done. All four show
   `enabled: true`, confirmed via direct `GET api/automations/{id}` calls.
   Note: `mcp__MailerLite__list_automations` briefly stopped listing three
   of the four after they were enabled (not deleted, just missing from
   that response) — direct per-ID lookups are more reliable for checking
   automation state.

Only remaining item, needs Deb: **Kindness Practices letter.** Not among
the four docs Deb sent. Group `Opt-in: Kindness Practices` (id
`196751701580973520`) exists and is wired to its Zap, but has no
automation yet — nothing to build until the letter arrives.

---

## How to set up the Spark Experiments PDF send (step-by-step)

This is what makes someone who signs up for Spark Experiments (the homepage
free-gift form) actually receive the PDF. Two pieces: the file has to be
hosted somewhere MailerLite can link to, and the "Day One" email has to
link to it. The welcome sequence (trigger, delay, second email) is already
built — this just finishes email 1.

**1. Get the PDF into MailerLite's File Manager**
   - Log into the MailerLite dashboard, account **InsightStream. com**
     (id `2339466` — confirm via the account switcher, do NOT do this in
     Gemini Coffee & Teahouse).
   - Go to **Files** (left sidebar, sometimes under "Content" or reached
     via the image/file picker inside the email editor).
   - Click **Upload** and add `34e23dc2-Spark_Experiments.pdf` (3.8MB,
     under the 10MB limit).
   - Click the uploaded file and copy its **direct file URL** — it'll look
     like `https://assets.mailerlite.com/.../Spark_Experiments.pdf` (exact
     path varies). That's the hosted link.

**2. Put that link into the Day One email**
   Two ways to do this — pick one:
   - **In the dashboard (simplest):** Automations → **Welcome: Spark
     Experiments** (`196801665637024904`) → open the first email ("Day
     One") in the visual editor → select the red "Download Spark
     Experiments" button → edit its link → paste the File Manager URL from
     step 1 in place of the `#` placeholder → Save.
   - **Via this connector, next session:** paste the File Manager URL here
     and Claude can substitute it for `#REPLACE-WITH-HOSTED-PDF-LINK` in
     the Email 1 HTML above and push the corrected HTML with
     `update_automation_email_content` (`automation_id 196801665637024904`,
     `step_index 0`). This still requires the sender-identity fix above to
     have already been done, since writing any content to that step hits
     the same authentication check.

**3. Confirm the trigger and delay are what you expect**
   Already built, nothing to change unless you want different timing:
   - Trigger: `subscriber_joins_group` on **Opt-in: Spark Experiment**
     (`196800848244769929`) — this group is populated by the homepage
     Zap the moment someone submits the Spark Experiments opt-in form.
   - Step 1 (Day One): sends the PDF-link email immediately on joining.
   - Step 2: 4-day delay.
   - Step 3 (Day Five): a follow-up email ("What's Calling You?") with no
     attachment — just a soft nurture message, already drafted above.

**4. Test before activating**
   - Add yourself as a test subscriber to `Opt-in: Spark Experiment`
     (dashboard → group → Add subscriber, or ask Claude to do it via
     `add_subscriber` with your email and that group ID) — this fires the
     automation live, or use MailerLite's "Send test email" on the
     automation step to preview without waiting on the real trigger.
   - Confirm the button links to the actual PDF and it downloads correctly.

**5. Activate**
   - Once the button link is live and content looks right in the
     dashboard preview, flip **Welcome: Spark Experiments** from disabled
     to enabled (Automations list → toggle). Do this for all four
     automations together once each is confirmed correct — they were
     deliberately built disabled so nothing sends prematurely.
