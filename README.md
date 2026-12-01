# AI Digest

Single-file HTML template for the recurring AI digest. Monospace / high-contrast
technical-brief style: black hero, hairline rules, uppercase small-caps labels.

## Editing rules

The same file is the web page *and* the email body, so it is written to survive
Gmail, which throws away most of what a browser accepts. When editing:

- **Literal hex colors only.** Gmail strips CSS custom properties, so `var(--bg)`
  silently degrades every color to the default black-on-white.
- **Tables for layout.** `display:flex` and `display:grid` are ignored; the
  layout collapses to a single stacked column.
- **Styles inline on the element.** Rules in `<style>` are unreliable — that
  block is browser-only polish and must never be load-bearing.
- **No anchor-link nav**, no `position`, no `background-image`.

## Usage

The routine copies `template.html` to `digests/YYYY-MM-DD.html` and replaces the
placeholders below. No build step, no dependencies — open the file in a browser.

| Placeholder | Meaning |
|---|---|
| `{{DIGEST_TITLE}}` | Headline, 2–4 words, uppercase reads best |
| `{{EDITION_LABEL}}` | e.g. `DAILY AI DIGEST` |
| `{{DATE}}` | Edition date |
| `{{ISSUE_NO}}` / `{{SOURCE_COUNT}}` / `{{READ_TIME}}` | Hero meta column |
| `{{DIGEST_LEDE}}` | 2–3 sentence hook |
| `{{HERO_IMAGE}}` | Path or data URI; auto-desaturated by CSS |
| `{{ITEM_*_A/_B}}` | Two stories per row: title, source, tag, summary, url, color |
| `{{MODEL_*}}` | Model Check, one job per row: task, model, note, url |
| `{{MADE_*_A/_B/_C}}` | Made with AI: title, maker, summary, url |
| `{{PATTERN_*}}` | Pattern Watch: name, product, body, use-when, url |
| `{{COMMUNITY_*_A/_B}}` | Two community items per row |
| `{{TOOL_*_A/_B/_C}}` | Three tools per row |
| `{{LONGREAD_*}}` | Long Read: title, source line, why, url |
| `{{ARCHIVE_URL}}`, `{{FOOTER_LEFT}}`, `{{FOOTER_RIGHT}}` | Footer bits |

Repeat each `*_ROW_START` … `*_ROW_END` block once per row. Delete the whole
`MODEL_SECTION` when no leaderboard row could be verified.

Any unreplaced `{{...}}` renders literally — grep for `{{` before publishing.
The email workflow hard-fails on leftover placeholders, so a half-filled digest
never reaches the inbox.

## Auto-send

`.github/workflows/email-digest.yml` fires on every push touching
`digests/**.html`, takes the newest file, and sends it as an HTML email through
the Resend API. `workflow_dispatch` re-sends manually (optional `file` input).

One-time setup:

1. Sign up at resend.com and create an API key (send access is enough).
2. Repo → Settings → Secrets and variables → Actions:
   - Secrets: `RESEND_API_KEY`, `MAIL_TO` (recipient)
   - Variables (optional): `MAIL_FROM` — defaults to
     `AI Digest <onboarding@resend.dev>`, which can only deliver to the address
     the Resend account was registered with. Verify a domain in Resend to send
     from your own address or to anyone else.
3. Repo → Settings → Pages → deploy from `main`, root. Gives each digest a
   stable URL that the email links to.

The routine only commits and pushes; CI owns the sending.

