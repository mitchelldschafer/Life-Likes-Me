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

Note: the MailerLite MCP connector in Claude was bound to Gemini Coffee,
so automated changes went to the wrong account. Verify the connector's
target account before trusting it.

## Planned MailerLite structure (build in InsightStream. com)

Four landing pages, each with its own opt-in form → its own group →
its own automation, all feeding one master newsletter group.

| Landing page | Group | Form |
|---|---|---|
| Possibility Projects | `Opt-in: Possibility Projects` | Possibility Projects Opt-in |
| Joy Lab | `Opt-in: Joy Lab` | Joy Lab Opt-in |
| Shame Department | `Opt-in: Shame Department` | Shame Department Opt-in |
| Kindness Practices | `Opt-in: Kindness Practices` | Kindness Practices Opt-in |
| — | `Newsletter — All Subscribers` | (no form; filled by automations) |

Each automation: trigger "subscriber joins group" → send that page's
letter → final action "add to group: Newsletter — All Subscribers".

Do NOT build a 5th automation triggered on joining the master group —
it would double-send to everyone.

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
  and removed them both times. See the account warning above.
- TODO: verify which MailerLite account the Podia API key was generated
  from — if it came from Gemini Coffee, the Podia integration is wired to
  the wrong account.
- TODO: connect GoDaddy domain (CNAME `www` → `sites.podia.com`, plus
  root-domain forwarding to the www version).
