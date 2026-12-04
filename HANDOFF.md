# Handoff

Planning phase. No code yet. Spec: issue #1 (PRD). Related: #2 (web UI), #3 (Nix module), LeeKrane/nixos-dotfiles#22 (server wiring). Read them first; this file only adds what they do not say.

## Settled (see issue #1 for detail)
- Rust core library + thin CLI, single test seam, SQLite (rusqlite, WAL), tokio/reqwest/axum/clap, `buildRustPackage` for Nix.
- Ticketmaster is the only v1 source (resale excluded). Bandsintown and Songkick are out.
- Web UI is a thin axum + htmx front end, reachable only over the private WireGuard network, no app login.
- Issue #1 was updated with these decisions; #3 does not yet mention `buildRustPackage`.

## Open: source of event data
- Ticketmaster key: user is registering. The sign-up form says personal email addresses will not be approved; use a domain address and truthful details. Status unknown. Coverage of Austria is untested (a third-party test suggests a small Austrian catalogue).
- oeticket/Eventim: a partner "Veranstaltungsdaten" feed (daily JSON/XML) exists. 2018 price was a one-time 1,000 EUR; current price, eligibility for private persons, and fields are unknown. A German inquiry email is drafted but NOT sent; user will investigate more first.
- Other candidates, ranked: Ticketmaster Discovery Feed (access unclear), JamBase free tier (1,000 calls/month, Austrian coverage unverified), per-venue iCal/JSON-LD (only one venue confirmed). Terms-risky, do not use: Eventim public API, Resident Advisor, scraping.
- Fallback if no automatic source works: manual `add-event` command feeding the same pipeline. Not yet added to #1; user has not answered whether to add it as a v1 slice.

## Next steps
1. Decide on the `add-event` slice and add it to #1.
2. When the Ticketmaster key arrives, run a throwaway coverage query for the user's artists and local venues before building source adapters.
3. Slice #1 into vertical child issues (core and storage, add artist, merge and radius, notifications, reminders, cancellation and source health, CLI, `add-event`, then #2, #3, source adapters last). Core slices need no key; use a fake `Source`.
4. Write `CONTEXT.md` glossary and first ADRs.
5. Prototype the web UI (Impeccable plugin is enabled for this repo via local settings; UI copy goes through `/impeccable clarify`).
6. Scaffold the Cargo workspace and flake.

## Suggested skills
`domain-modeling`, `wayfinder`, `triage`, `grilling`, `research`, `prototype`.
