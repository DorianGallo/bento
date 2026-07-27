# bento/vault — design and product vision

*Rewritten 2026-07-27. Status: **proposed** — nothing built. Supersedes the
2026-07-25 "personal server" framing; see the decision log entry of the same
date. Companion to `relay-design.md` (the rendezvous plumbing),
`collab-design.md` (live multiplayer on one document) and `PLATFORM.md` (the
invariants every Bento app honours).*

> **Naming conflict, unresolved.** AppFlowy sells a **"Vault Workspace"** add-on
> at $6/user/month, pitched as *"Private and offline — AI runs locally, no data
> transfer"* (verified at appflowy.com/pricing, 2026-07-27). That is the same
> word attached to the same promise in the same market. Decide the name before
> anything ships under it; this document keeps "vault" only as a working title.

## What it is, in one sentence

**The box that remembers your documents after they leave.**

A Bento file is complete on its own — it opens, edits and presents with nothing
installed, and that is not changing. But a file that travels has no home
address. It cannot be searched alongside its siblings, cannot hold a credential,
and cannot call a model. Vault is a small server you run that holds the index of
the documents you own, holds the keys, and brokers the calls a portable file
structurally cannot make — while any document remains exportable as a standalone
`.bento.html` at any moment.

## What it is not

- **Not a sync service.** Dropbox, iCloud Drive and Syncthing already do this,
  and for most people they already deliver "my documents on every device" —
  combined with `bento/tray` on iOS, that promise is met today with no Bento
  infrastructure at all.
- **Not a place documents live inside.** That is Nextcloud, and they own it.
- **Not an access-control system.** It cannot recall a file already sent. Ever.
  Any pitch implying otherwise fails the first security review it meets.
- **Not a RAG product.** Onyx CE is MIT, free, unlimited-user and already ships
  an MCP server, funded far beyond this project.
- **Not required.** Every Bento app works fully, forever, with no vault.

## Who it is for

The individual and the organisation are the same software at different scales —
same index, same owner→invite→member key chain, same broker — but they are not
the same product to sell, and the evidence says they barely overlap.

**Build for the individual first.** One person, several devices, a machine that
is usually awake, who already runs Ollama and resents that their decks are
scattered across three laptops. That is the constituency that actually showed
up, and it is buildable by one maintainer.

**The organisation is the destination, not the first release.** The paying
segment for self-hosted collaboration starts around 25 seats — Zulip's minimum,
ONLYOFFICE 50, Nextcloud and Collabora 100 — and a solo maintainer has no
enterprise sales motion. A single-user vault *is* the org vault with one user.
Design toward multi-user; promise nothing.

## The pillars, ranked on evidence

### 1. The AI broker — the pillar that makes vault necessary

Everything else on this list is a convenience. This one is structural.

A self-contained document travels, so **it can never carry a model credential** —
that is emailing your API key to everyone you share the deck with. `localStorage`
is per-device, and under tray it is per-*document* (the origin is
`bento-tray://<sha256 of path>`, `EditorViewController.swift:55-58`), so it
degenerates into configuring a key per deck. The only place a credential can live
once and serve a whole library is a server the user runs.

**In-app AI is architecturally impossible without something vault-shaped.** That
is the argument, and it rests on credentials alone.

There is a second, weaker argument about browser origins that should be stated
carefully because it is easy to get wrong. A page opened from `file://` sends
`Origin: null`. Ollama's default allow-list *does* include `file://*`
(`envconfig/config.go:100-106`) — so the common claim that Ollama simply refuses
local files is **false as usually stated**. But `gin-contrib/cors` matches
origins by exact string or regex (`config.go:128-140`), and `null` does not match
`file://*`, so a real browser request from a saved deck is likely still refused.
**This is reasoned, not measured** — verify it against a running Ollama before
relying on it. Under tray the question does not arise: `bento-tray://…` is not in
any default allow-list.

Keep the broker. Build it off by default. Do not sell it, and do not lead with
it — competitors ship this free (Collabora Online 26.04 added exactly this in
July 2026; Nextcloud gives local-LLM AI away in the free edition; LiteLLM ships
virtual keys, budgets and spend attribution in its *free* tier). "Configure a
model once" is a base-URL field, not a moat. The moat, if any, is the format
around it.

### 2. Search over the library — the one unmet need, measured

**Bento documents are invisible to the operating system's search.** Verified with
a control: a plain HTML file with a phrase in `<body>` is found by Spotlight; the
same phrase inside a `<script>` block is not; a real deck, whose content lives in
`#bento-doc`, is not found — though `grep` finds it immediately.

So "find the deck where I showed Q3 churn" is genuinely unserved by the OS the
user already runs. This is the only part of the original vault promise that no
existing tool has quietly taken, and the same index serves both search and
retrieval for the broker.

**One cheaper avenue must be tested before building an indexer.** Text inside
`<noscript>` *is* indexed by Spotlight (measured), and since v1.0.11 every save
writes a page-one render into `<noscript data-bento-preview>`. If that block
carried the text of every slide, decks would become searchable with **no vault at
all**. Unverified end-to-end — no deck in the repo carries a preview block yet,
and generating one needs a real DOM. Constraints: `PREVIEW_BUDGET` is 64KB, and
anything written into a document is additive forever (`PLATFORM.md` §3).

### 3. Centralisation without SaaS — true, but a consequence, not a product

Docmost, AFFiNE, AppFlowy and Nextcloud all say "your data never leaves your
servers" in those words. It cannot carry a price and it cannot carry a launch.
The first question on every thread will be "why not Nextcloud?", and the answer
has to be about the **format** — a file that is its own application — not about
whose hardware it sits on.

### 4. SSO — demote, and never charge for the login

The most reputationally loaded paywall available to this project. `sso.tax`
explicitly disregards free tiers when computing a vendor's base price, and being
open-source is no shield — Plausible is on the list. CISA's own guidance calls
SSO "a table stakes feature for organizations of all sizes."

It also cannot deliver its implied promise. **SSO gates distribution, never the
file.** Once someone holds the bytes they open them forever, offline, with no
server — that is the product, not a bug. What SSO can gate is access to the vault
and the distribution of decryption keys (the `bento/enc` envelope and the
owner→invite→member chain already exist for this). **Revocation is forward-only**:
a revoked member keeps what they already downloaded, exactly as `collab-design.md`
documents for devices. Say this in the first conversation, not the fifth.

If identity ever ships, call it *key distribution and forward revocation*, keep
OIDC free, and gate at most the admin surface — SCIM, audit export,
directory→role mapping. Never the login. Never the file.

### 5. Backup and version history — cut it

The audience runs restic, borg, ZFS and git. `kernel/src/autosave.ts` already
ships version history free. Charging for save history inside software the
customer hosts is the textbook open-core tell self-hosters name on sight. The one
genuine gap — autosave's history is per-device IndexedDB and dies with the
browser profile — is a feature of the vault, not a reason for it.

## The commercial model

**There is no proven paid model for self-hosted software sold by a solo
maintainer, and vault must not be planned as one.** TiddlyWiki — architecturally
the closest relative there is, a self-contained HTML file that edits itself — is
22 years old and has raised low four figures in donations. Every success in the
comparison set sells an operated *service*, or is funded by a patron or a
foundation.

Therefore: **the software is free, forever, all of it.** What can be sold is
operated infrastructure and organisational assurance —

- a **hosted relay subscription**, the Nabu Casa shape: you pay for rendezvous
  someone else keeps running; self-hosters pay nothing and lose nothing;
- a **commercial licence that gates nothing**, framed as a purchase rather than a
  donation (FUTO's reframe from "donate" to "buy" multiplied its revenue);
- **institutional funding** for the format — sovereign-tech programmes fund
  maintainers directly and are a shorter path to real money than any procurement
  cycle;
- later, if ever, a **flat per-vault** org price. Never per seat: the README's
  own thesis is anti-per-seat.

The defence against the sso.tax critique is a single sentence: **we do not charge
for a bit-flip in software you run.**

**Licence.** The runtime stays MIT, non-negotiable — `THIRD_PARTY_NOTICES.md` is
embedded in every saved file, so copyleft on the shell would attach to every
document a user emails. Vault is a **separate repo with its licence chosen at
commit #1**. Never relicense slides.

## Invariants

1. **Export always works.** Any document is exportable as a standalone
   `.bento.html` from any client at any time. Without this we have built Notion
   with extra steps.
2. **Vault is optional.** Every Bento app works fully with no vault, forever.
3. **AI is additive, never load-bearing.** No app may require a vault or a model
   to edit. If it ever does, `PLATFORM.md` §1 is gone.
4. **No document makes an outbound call by default.** Opt-in per document, a
   visible endpoint indicator, and a readable log of what was sent where.
5. **The relay only ever sees ciphertext**, in every deployment.
6. **Never remove a capability a free release shipped.**

## Sequencing

1. **Make the self-hosting claim true.** The r/selfhosted copy already says the
   collab relay is self-hostable; that is untested under standalone `workerd`.
   Fix it or soften it — a false self-hosting claim is the fastest way to lose
   this audience.
2. **Test the `<noscript>` search avenue** before building any indexer. If it
   works, most of pillar 2 ships with no server.
3. **The index**, local and rebuildable from the files.
4. **The broker**, off by default, framed as plumbing.
5. **Vault as an MCP server** over the library, so existing agents can search and
   edit decks — buying the agent ecosystem cheaply and on-brand.

**Defer:** multi-user, SSO, RBAC, audit, org pricing, the dead-drop, NAT
traversal. **Never build:** a feature gate inside a document file, a cloud-only
relay, a general RAG product, backups.

## The strongest argument against all of this

The self-contained-file thesis has already run as a 22-year experiment and did
not monetise. Adding a server adds back the exact thing the brand sells against,
and it will read that way. Every pillar is already free from a better-funded
incumbent. The audience that loves this pays nothing and forks anything gated —
Vaultwarden has several times the stars of the official Bitwarden server. The
buyers who would pay want SOC 2, Net-30 and a bus factor above one.

The defensible conclusion: **build vault because it makes Bento good, fund it
with services and patronage, and never make it load-bearing for revenue.**
