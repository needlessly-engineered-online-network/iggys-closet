# WARDROBE.md — the ledger

Every item, sports flag, pick count, latest grade. The 7 AM job logs picks; the 9 PM job logs grades. Thursday's purge reads this file: lowest grade and zero picks are on the block, sports items and exempted favorites are not.

## Items

| Item | Sports | Picks | Latest grade | Source | Notes |
|---|---|---|---|---|---|
| redskins-helmet | yes | 0 | — | team | The non-negotiable. Skins play, helmet goes on. |
| capitals-black | yes | 0 | — | team | Dome jersey, white 8s, black beanie. |
| bullets-classic | yes | 0 | — | team | Blue roundel cap, ball. |
| nats-city-connect | yes | 0 | — | team | Grey cherry-blossom WSH. |
| varsity-jacket-r-hat | yes | 0 | — | team | Everyday burgundy-and-cream varsity, gold R cap. |
| byte-4-byte | no | 0 | — | gift | Favorite. Burgundy tee, gold text, hair down. |
| winter-cream-earmuff-coat | no | 0 | — | Pinterest | Has a matching little purse. She has standards now. |
| winter-wideleg-coat | no | 0 | — | Pinterest | |
| leather-jacket | no | 0 | — | sourced | Black moto + skirt. No exposed midriff, obviously — a lady would never. |
| pajamas | no | 0 | — | house | Striped set, nightcap with bow. Nightly, not graded. |
| *(coming soon)* | — | — | — | — | The empty spot. There's always a spot coming. |

## Log

One dated line per dress/grade/purge event. Examples:

- `2026-12-09 21:00 — Graded: winter-wideleg-coat 8 (first wear). Changed into pajamas.`
- `2026-12-10 07:00 — Two games: Bullets + Caps. bullets-classic for the double game day.`
- `2026-12-10 21:00 — FIRST PURGE: lowest-graded + zero-pick items out. Replacements in, Pinterest-sourced. Exemptions named.`
- `2026-12-11 07:00 — No games. Her pick: winter-cream-earmuff-coat. (the little purse!)`

## Rules the ledger enforces

- Sports items: never graded, never purged.
- Zero picks since the ledger began = purge-eligible on Thursday, whatever the grade.
- Lowest latest-grade = purge-eligible on Thursday.
- "iggy exemption" in Notes = untouchable, declared by her, named in the Thursday report.
- New sourced pieces enter with zero picks and no grade — the clock starts immediately.
