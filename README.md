# Life Likes Me

Working notes and scratch space for Deb Purdy's "Life Likes Me" Podia site,
kept in one repo/project so context doesn't get lost across sessions.

## ✅ All four welcome automations are live (2026-08-25)

All five emails (subject, plain text, HTML) are pushed, the Spark
Experiments PDF link is live
(`https://storage.googleapis.com/mailerlite-uploads-prod/s2339466/bjwKeC9qdqyEwOlHXfAQ19dK9uVY5kqvqJMtJec0.pdf`,
replacing the old placeholder in both HTML and plain-text versions of the
Day One email), and **all four automations are `enabled: true`**:

| Automation | Enabled | Notes |
|---|---|---|
| Welcome: Joy Lab | ✅ | already sent to its 2 existing subscribers |
| Welcome: Shame Department | ✅ | already sent to its 2 existing subscribers |
| Welcome: General Opt-in | ✅ | already sent to its 2 existing subscribers |
| Welcome: Spark Experiments | ✅ | activated via `POST api/automations/{id}/enable` — the dashboard toggle and a plain `PUT` both silently no-op on `enabled`, that endpoint is what actually works |

Content in [`mailerlite-welcome-emails.md`](./mailerlite-welcome-emails.md)
is the historical record of what was pushed, not a to-do list.

**Unsubscribe compliance:** confirmed via API — all 5 email steps report
`has_unsubscribe_url: true` and `has_good_unsubscribe_contrast: true`.
MailerLite auto-appends a footer unsubscribe link to every automation
email regardless of the pasted HTML, so no manual link is needed in the
copy (and adding one would just duplicate it).

One item outside all that, needs Deb: still waiting on the Kindness
Practices letter — no automation built for that group yet (group
`Opt-in: Kindness Practices`, id `196751701580973520`, exists and is wired
to its Zap).

**Note for future sessions:** `mcp__MailerLite__list_automations` stopped
showing Joy Lab/Shame Department/General Opt-in in its results at some
point after they were enabled (only Spark Experiments still appeared) —
they were NOT deleted, just missing from that list response for unknown
reasons. Always confirm automation state with a direct
`GET api/automations/{id}` (via `batch_requests`) rather than trusting
`list_automations` alone.

## ⚠️ Finding: lifelikesme.com went blank — MailerLite auth silently broke Podia's DNS

**2026-08-25, after the MailerLite sender-domain fix above:** the live site
started showing a blank page at both `lifelikesme.com` and
`www.lifelikesme.com`, despite Podia's editor showing the page content
correctly. Diagnosed from a GoDaddy DNS export (screenshot review, not
API — no GoDaddy MCP access):

**Root cause:** Podia requires `www` to be a `CNAME → sites.podia.com`
(that's how it was originally set up, and it worked). A DNS name can only
be a CNAME *or* carry other record types, never both. At some point —
almost certainly during the MailerLite domain-authentication step —
MailerLite's setup wizard added an **MX** record (`mail.litesrv.io`) and an
**SPF TXT** record at `www`, which forced the CNAME to be dropped in favor
of a plain **A record** (`34.91.249.129`, not a Podia IP). That silently
broke Podia hosting for `www` (and the root domain, which forwards to
`www`) — with no error shown anywhere, the site just started resolving to
nothing.

This is a **structural conflict, not a one-time mistake**: if MailerLite's
domain-connect flow is ever re-run against `www.lifelikesme.com` (e.g. by
re-authenticating, or by a "verify domain" retry), it may recreate this
same MX/SPF-at-`www` pattern and knock the CNAME out again. The account's
real sender is `deb@lifelikesme.com` — a **root-domain** identity — so
`www` never needed any mail-related records in the first place; those were
extraneous. If the site goes blank again after any MailerLite domain
action, check GoDaddy DNS for exactly this pattern before assuming it's a
Podia problem.

**Fix applied (Mitchell, GoDaddy DNS panel):**
- Deleted at `www`: the stray `A` record (`34.91.249.129`), the `MX`
  record (`mail.litesrv.io`), and the SPF `TXT` record.
- Deleted the supporting `TXT` record at `dc-db9e4b7a04._spfm.www`.
- Re-added `CNAME  www → sites.podia.com`.
- Root-domain (`@`) records — the two `mailerlite-domain-verification` TXT
  records, the root SPF TXT, `litesrv._domainkey` CNAME (DKIM), and the
  GoDaddy forwarding A records — were left untouched; those are correct
  and support the real `deb@lifelikesme.com` sender identity.
- **Status: confirmed fixed** — Mitchell reported the site loading correctly
  again after propagation completed.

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

**Final architecture** (see "Final routing architecture: Zapier" below for
how signups get here): each Podia opt-in form applies a distinct tag →
Zapier's "Someone Gets Tagged" trigger reads it → a filter step per Zap
matches the exact tag → a MailerLite action adds the subscriber to **both**
their specific group and `Newsletter — Life Likes Me` in the same call.
Each group then has its own MailerLite automation (trigger: subscriber
joins group) that sends the welcome letter(s). Real signups are already
flowing — subscriber counts below are live, not test data.

| Page | Group (id) | Subscribers | Automation | Content |
|---|---|---|---|---|
| Spark Experiments (homepage) | `Opt-in: Spark Experiment` (`196800848244769929`) | 1 | `Welcome: Spark Experiments` (`196801665637024904`) — 2 emails, 4-day gap | ✅ content live; ⚠️ PDF link still placeholder, see "Resume here" |
| Joy Lab | `Opt-in: Joy Lab` (`196751696634840470`) | 2 | `Welcome: Joy Lab` (`196801653964277318`) | ✅ content live |
| Shame Department | `Opt-in: Shame Department` (`196751699081168372`) | 2 | `Welcome: Shame Department` (`196801657905874418`) | ✅ content live |
| General (bottom of every page) | `Opt-in: General` (`196791461610522492`) | 2 | `Welcome: General Opt-in` (`196801661584278802`) | ✅ content live |
| Kindness Practices | `Opt-in: Kindness Practices` (`196751701580973520`) | 0 | not built — no letter yet | — |
| — | `Newsletter — Life Likes Me` (`196751817898460314`) | fed by all of the above | (no automation — see below) | — |

All four automations are still built **disabled** — activate once content
is confirmed in the dashboard (and, for Spark Experiments, once the PDF
link is live).

Full HTML for every email is in
[`mailerlite-welcome-emails.md`](./mailerlite-welcome-emails.md).

**Stale/duplicate**: `Opt-in: Possibility Projects` (`196751693579290577`,
0 subscribers) was the original placeholder group before the real homepage
offer name ("Spark Experiments") was confirmed. Superseded by
`Opt-in: Spark Experiment` above — safe to delete, just hasn't been yet.

Do NOT build a "subscriber joins Newsletter group" automation — every one
of the automations above already results in a Newsletter add via the Zap,
so a Newsletter-triggered automation would double-send to everyone.
MailerLite's automation API also has no "move to group" action-step type
at all (dashboard-only) — this is *why* the Zap does the dual-group add
instead of the automation doing it as a final step.

All four built automations were created **disabled**. Leave them off until
content is confirmed correct in the dashboard, then activate.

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

## Final routing architecture: Zapier (superseded two earlier attempts)

**Problem**: Podia's native MailerLite integration applies one group to
every email form sitewide — no per-form routing possible that way.

**Attempt 1 (abandoned): MailerLite embedded forms in place of Podia's
forms.** Would have worked but turned out to depend on Podia accepting
pasted HTML/embed code, which — confirmed against Podia's own docs — it
does not. Podia only embeds by URL (iFramely), and "Direct HTML code and
embeds are not supported."

**Attempt 2 (abandoned): Podia's own native Email/Campaigns tool**, using
its per-form tags as entrance conditions, entirely sidestepping MailerLite
for the four letters. Technically solid and required no Zapier, but Deb
hit Podia Email's subscriber-count cap and called it a dealbreaker.

**Final: Zapier.** Each Podia opt-in form already tags signups distinctly
(a native Podia feature, confirmed working). Four Zaps, each: Podia
"Someone Gets Tagged" trigger → filter step matching that page's exact tag
→ MailerLite action adding the subscriber to both their specific group and
`Newsletter — Life Likes Me`. Requires Podia Shaker/Earthquaker plan (for
the trigger) and Zapier Professional (for the filter/multi-step Zap) —
both already in place; Mitchell built and tested all four Zaps, confirmed
by real subscribers landing in the right groups. This fully replaces the
MailerLite-form-embed idea — Podia's own native forms are used as-is, no
embedding needed.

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
- Explored and abandoned two routing architectures (MailerLite embeds,
  Podia-native Campaigns) before landing on Zapier — see "Final routing
  architecture" above.
- Domain confirmed as lifelikesme.com; connected to Podia (CNAME `www` →
  `sites.podia.com`, root-domain forwarding) and confirmed live.
- Real offer name confirmed as "Spark Experiments" (homepage gift), not
  the placeholder "Possibility Projects" — new group created, old one
  flagged stale in the table above.
- Mitchell built and tested all four Zaps (tag → filter → MailerLite dual
  group add). Confirmed working via real subscriber counts, not just test
  signups.
- lifelikesme.com fully authenticated in MailerLite (DKIM CNAME + SPF TXT
  + domain-verification TXT all added at GoDaddy, no conflicting existing
  SPF record). debpurdy.com also listed in MailerLite but authentication
  failed there and isn't needed — Deb confirmed she doesn't need reply
  capability, so no MX record was added for lifelikesme.com either.
- Deb sent the four welcome letters (Word docs) plus the Spark Experiments
  PDF gift. Content extracted and written up in
  `mailerlite-welcome-emails.md`, four automations built in MailerLite
  (disabled, pending content) — see "Resume here" at top for the exact
  blocker and next action.
- 2026-08-25: Attempted to push all five email bodies (subject, plain text,
  HTML) into the four automations via the connector. All attempts failed
  with the sender-authentication error. Root-caused it precisely this time:
  account-level default `sender_email` is still `deb@debpurdy.com`
  (confirmed via `GET api/account`), which is what every automation step
  inherited at creation — `lifelikesme.com` being Authenticated in Domains
  settings doesn't change the default sender identity. Confirmed via API
  that changing this is dashboard-only (`PUT api/account` with a new
  `sender_email` → "You are not authorized to update this field"); no
  connector workaround exists.
- 2026-08-25: Mitchell found the correct dashboard setting (Sender Details,
  distinct from Company/Address Details which he'd changed first without
  effect) and updated the account's default sender to
  `deb@lifelikesme.com`. Confirmed via `GET api/account` (`sender_email`
  now `deb@lifelikesme.com`). Retried the push — all five email bodies
  (subject, plain text, HTML) wrote successfully to all four automations.
  Mitchell also uploaded the Spark Experiments PDF to MailerLite's File
  Manager. Only remaining gap: the File Manager has no public API endpoint
  to fetch the resulting hosted URL, so the Day One email's download button
  still points at the `#REPLACE-WITH-HOSTED-PDF-LINK` placeholder — see
  "Resume here" for the next step.
- 2026-08-25: lifelikesme.com went blank shortly after the MailerLite
  sender fix above. Diagnosed from a GoDaddy DNS screenshot: the `www`
  CNAME to `sites.podia.com` had been replaced with a plain A record,
  because MailerLite's domain-auth setup had added an MX and SPF TXT
  record at `www` (a name can't be both a CNAME and carry other records).
  Mitchell removed the stray `www` A/MX/SPF records and restored the
  `www → sites.podia.com` CNAME. See "Finding: lifelikesme.com went blank"
  above for the full writeup — flagged as a structural conflict that could
  recur if MailerLite's domain-connect flow is ever re-run against `www`.
  Change made, awaiting DNS propagation, not yet confirmed live.
- Sent Deb a progress brief covering domain, forms, sequences, and the two
  outstanding asks (Kindness Practices letter, nothing else needed from
  her).
- TODO (Mitchell): upload Spark Experiments PDF to MailerLite File Manager,
  swap the placeholder link.
- TODO (blocked on Deb): Kindness Practices welcome letter.
- TODO: once content is confirmed in the dashboard, activate all four
  automations (they're built disabled on purpose).
- TODO: delete the stale `Opt-in: Possibility Projects` group.
- Still open, deferred: the 2,570 ungrouped legacy MailerLite subscribers
  (see finding above) — raise with Deb separately, not urgent.
