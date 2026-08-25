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
- TODO: design form content for the four opt-in forms, then embed each
  snippet in its matching Podia page via a Custom HTML block.
- TODO: build the four automations.
- TODO: connect GoDaddy domain (CNAME `www` → `sites.podia.com`, plus
  root-domain forwarding to the www version).
