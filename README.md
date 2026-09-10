# Life Likes Me

Working notes and scratch space for Deb Purdy's "Life Likes Me" Podia site,
kept in one repo/project so context doesn't get lost across sessions.

## 🔴 Resume here

Everything is built. The one remaining blocker: **push the welcome-email
content into MailerLite.** Full ready-to-paste HTML for all five emails is
in [`mailerlite-welcome-emails.md`](./mailerlite-welcome-emails.md), plus
the exact automation IDs. Every previous attempt failed with `Sender email
must be authenticated`, but `lifelikesme.com` is now Authenticated in
MailerLite (domain DNS done at GoDaddy) — **first move in a new session:
just retry `update_automation_email_content` with the content in that
file.** If it still errors, check that a sender address at
`lifelikesme.com` is actually selected as the automation's "from" address
in Account settings → Domains, not just that the domain shows Authenticated.

Two open items outside that file, both need Mitchell (not Deb):
1. Upload the Spark Experiments PDF to MailerLite's File Manager and swap
   the placeholder link in Email 1 (see that file's last section).
2. Still waiting on the Kindness Practices letter from Deb — no automation
   built for that group yet.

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
| Spark Experiments (homepage) | `Opt-in: Spark Experiment` (`196800848244769929`) | 1 | `Welcome: Spark Experiments` (`196801665637024904`) — 2 emails, 4-day gap | ⛔ blocked on sender auth, see "Resume here" |
| Joy Lab | `Opt-in: Joy Lab` (`196751696634840470`) | 2 | `Welcome: Joy Lab` (`196801653964277318`) | ⛔ blocked on sender auth |
| Shame Department | `Opt-in: Shame Department` (`196751699081168372`) | 2 | `Welcome: Shame Department` (`196801657905874418`) | ⛔ blocked on sender auth |
| General (bottom of every page) | `Opt-in: General` (`196791461610522492`) | 2 | `Welcome: General Opt-in` (`196801661584278802`) | ⛔ blocked on sender auth |
| Kindness Practices | `Opt-in: Kindness Practices` (`196751701580973520`) | 0 | not built — no letter yet | — |
| — | `Newsletter — Life Likes Me` (`196751817898460314`) | fed by all of the above | (no automation — see below) | — |

Full HTML for every email is in
[`mailerlite-welcome-emails.md`](./mailerlite-welcome-emails.md).

## New: book buyer feedback flow (native, no Zapier)

Separate from the four opt-in welcomes above. Deb wants a post-purchase
feedback/review sequence for her one book product on Podia. This one uses a
**different, simpler routing path** than the Zapier architecture below —
Podia natively supports mapping one specific product to one specific
MailerLite group (Products → book → Details tab → Integrations), no Zapier
needed since it's a single product/single group mapping rather than the
per-form multi-routing problem that forced Zapier for the four welcomes.

- Product is **"Hello, Future Me"** (Podia download — guided journal/collage
  experience, not a physical/ebook book).
- Group: `Opt-in: Book Buyer` (`198256909974767173`) — Podia's product page
  is mapped to this group (confirmed working: a test purchase landed the
  buyer in this group).
- Automation: `Book Buyer Feedback Sequence` (`198257595162560326`) —
  trigger `subscriber_joins_group` on the group above. Thank-you (immediate)
  → wait 7 days → check-in → wait 4 days → paid-Substack upsell.
- **Finding: Podia has no native review/rating collection** — only a
  manual, creator-typed Testimonials page block. So instead of a review
  ask, Email 3 was written as an invitation to Deb's paid Substack
  (https://substack.com/@lifelikesme) — an upsell, not a feedback request.
- Content finalized and **pushed into MailerLite** (subjects + HTML for all
  3 emails) — see
  [`mailerlite-book-buyer-feedback-emails.md`](./mailerlite-book-buyer-feedback-emails.md)
  for the full copy. Automation still built **disabled** — leave it off
  until Deb/Mitchell review the emails in the dashboard, then activate.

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
- Built the book buyer feedback flow: `Opt-in: Book Buyer` group created,
  Podia's "Hello, Future Me" product mapped to it (test purchase confirmed
  the sync works), and `Book Buyer Feedback Sequence` automation built
  (thank-you → 7-day wait → check-in → 4-day wait → paid-Substack upsell).
  Found Podia has no native review collection, so Deb chose to route Email
  3 to her paid Substack instead of a review ask. Final content written
  and pushed into MailerLite via the API — see
  `mailerlite-book-buyer-feedback-emails.md`. TODO: Deb/Mitchell review in
  the dashboard, then activate (built disabled on purpose, same as the
  other four).
