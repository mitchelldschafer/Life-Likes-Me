# Life Likes Me

Working notes and scratch space for Deb Purdy's "Life Likes Me" Podia site,
kept in one repo/project so context doesn't get lost across sessions.

## What this is

This isn't an app or codebase — it's a place to track ongoing admin/setup
work for the Podia site (login/access, domain connection, DNS, MailerLite
automations) using Claude Code as a general assistant.

## Site reference

- Temporary Podia URL: https://deb16.podia.com
- Podia admin: https://app.podia.com
- Site name in the Podia editor: "Life Likes Me"
- Podia community product is named "DebPurdy.com"
- Registrar for the custom domain: GoDaddy
- Client contact: deb@debpurdy.com

## ⚠️ MailerLite: TWO ACCOUNTS — check before every change

Mitchell's MailerLite login (mitchell.schafer@zorlexai.com) belongs to two
separate accounts. They are easy to confuse and have already caused one
round of building in the wrong place:

| Account | Plan | Whose | Use for Life Likes Me? |
|---|---|---|---|
| **InsightStream. com** | Advanced | **Deb's** (old rebrand domain name) | ✅ YES — everything goes here |
| Gemini Coffee & Teahouse | Free | A different client | ❌ NO |

Deb's account is named "InsightStream. com", NOT "Life Likes Me" or
"DebPurdy" — that's the trap. Confirm via the account switcher at
dashboard.mailerlite.com/accounts before creating anything.

Deb's account should contain groups like: Webinar List (from website),
Pre-Book Launch, Master SMS List, Master List--July D School Promo.
Gemini Coffee contains: Opening Announcement. If you see the latter,
you are in the WRONG account.

Account IDs (definitive check — the account NAME is ambiguous):
- `2339466` = InsightStream. com = **Deb's** ✅
- `2568713` = Gemini Coffee & Teahouse ❌

The MailerLite MCP connector was originally bound to Gemini Coffee and had
to be disconnected and re-authorized with InsightStream as the active
account. If automated changes ever look like they vanished, check the
connector's account ID first.

## MailerLite build state (in InsightStream. com / `2339466`)

Four landing pages, each with its own opt-in form → its own group →
its own automation, all feeding one newsletter group.

| Landing page | Group | Form | Status |
|---|---|---|---|
| Possibility Projects | `Opt-in: Possibility Projects` | Possibility Projects Opt-in | ✅ created |
| Joy Lab | `Opt-in: Joy Lab` | Joy Lab Opt-in | ✅ created |
| Shame Department | `Opt-in: Shame Department` | Shame Department Opt-in | ✅ created |
| Kindness Practices | `Opt-in: Kindness Practices` | Kindness Practices Opt-in | ✅ created |
| — | `Newsletter — Life Likes Me` | (no form; filled by automations) | ✅ created |

Forms are shells — no content/fields designed yet, and all four default to
**double opt-in** (subscribers must confirm by email before joining the
group). Decide with Deb whether to keep that.

Each automation (not yet built): trigger "subscriber joins group" → send
that page's letter → final action "add to group: Newsletter — Life Likes Me".

Do NOT build a fifth automation triggered on joining the newsletter group —
it would double-send to everyone.

## ⚠️ Finding: existing subscribers are ungrouped

The account holds **2,570 subscribers, but all 50 pre-existing groups
report 0 members.** The `AC-Status-*` group names suggest a migration from
ActiveCampaign where group structure came across but memberships did not.

Consequences:
- Sending to any legacy group (`1 Master List`, `D School Buyers`, etc.)
  currently reaches zero people. Deb may not know this.
- Decision made: the newsletter group holds **new opt-ins only**, so the
  2,570 legacy contacts are deliberately excluded from it. Hence the name
  `Newsletter — Life Likes Me` rather than "All Subscribers".

This is worth raising with Deb as its own issue — it is larger in scope
than the four automations.

## ⚠️ Podia cannot route its own forms to separate lists

Podia's MailerLite integration applies **one group to every email form
sitewide**. Per Podia's docs: "Adding different Tags to users based on the
Podia email form they subscribed to currently isn't possible when using
external email service integrations." Products and communities CAN map
individually — only email form sections are collapsed.

**Decision: replace Podia's form blocks with MailerLite embedded forms** on
the four lead-magnet pages. Each MailerLite form carries its group at the
MailerLite level, so routing is guaranteed.

Trade-off Deb has been told about: embed signups land in MailerLite only,
not in Podia's audience/contacts.

Technique for keeping it looking native: the coloured band, heading and
subtext are **Podia section** properties, not form properties. Keep the
Podia section, set the MailerLite form background to `transparent`, and
swap only the input fields.

## ⚠️ CORRECTION: Podia does not accept pasted HTML/JS at all

The original runbook (linked below) assumed Podia had a "Custom HTML /
Embed block" that accepts pasted code. That's wrong — confirmed against
Podia's own docs. Podia's editor only embeds by **URL** (via iFramely,
same mechanism as a YouTube-link preview card). "Direct HTML code and
embeds are not supported."

Options, in current order of confidence:

1. **Untested, try first**: paste a MailerLite form's *share URL*
   (`https://preview.mailerlite.io/forms/<acct>/<form_id>/share`) into
   Podia via `/` → Embed → paste URL. iFramely may render it as a working
   inline form. Check the PUBLISHED page, not the editor (embeds often
   don't render in edit mode). Unverified — no live Podia access to test.
2. **Reliable fallback A**: keep Podia's existing section/button, but link
   the button out to MailerLite's own hosted form page instead of an
   inline embed. Guaranteed to work; loses the one-step inline feel.
2. **Reliable fallback B (currently favored if #1 fails)**: turn each lead
   magnet into a $0 Podia product after all — previously rejected for
   checkout friction, but Podia's per-product MailerLite mapping is native
   and needs no embedding, unlike the form-embed path which turned out to
   not exist.

Runbook (written before this correction, step 5 is now known wrong):
https://claude.ai/code/artifact/d0df0beb-6310-4786-95d0-eabd23f2631b

## Contract scope (Upwork)

1. Point the custom URL at the Podia site so it goes live.
2. Four opt-in automations feeding a master newsletter list.
Ongoing: additional automations and sales page setups as offerings change.

## Log

- Resolved initial login confusion — the invite flow had created duplicate
  member accounts; admin/editor access confirmed via app.podia.com.
- Learned Podia pages were sitting **Unpublished**, which is why the
  temporary podia.com URL showed nothing.
- Built groups/forms twice in the wrong MailerLite account (Gemini Coffee)
  and removed them both times. Connector re-authorized; third build landed
  correctly in InsightStream.
- Confirmed the Podia API key was generated from InsightStream (correct).
- Found that Podia collapses all email forms to one MailerLite group;
  decided on MailerLite embeds. Deb notified.
- Domain confirmed as lifelikesme.com.
- TODO: design the four forms in MailerLite and embed each in its page.
- TODO: confirm whether Podia allows a Custom HTML block inside a
  multi-column section (decides whether the form sits beside or below the
  heading).
- TODO: reconcile group names against Deb's real offer names (e.g. the
  homepage gift is "Spark Experiments", not a landing-page name).
- TODO: build the four automations once one form tests clean.
- TODO: get the four letters from Deb.
- TODO: connect GoDaddy domain (CNAME `www` → `sites.podia.com`, plus
  root-domain forwarding to the www version).
