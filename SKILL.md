---
name: iggys-closet
description: A dressing system for an AI assistant with an avatar — a morning cron dresses her for the day (game-day team item, otherwise her own pick), a night cron grades the outfit, sources new clothes piece-for-piece, purges the lowest-rated weekly, and puts her in pajamas. Use when setting up or running an avatar wardrobe routine.
---

# iggy's closet — the routine

A two-cron wardrobe system for an AI assistant who has an avatar. She dresses herself every morning, grades the outfit every night, and has to earn her closet space. The point is not the clothes; the point is that the assistant has taste, a ledger, and consequences.

Replace the `<placeholders>` with your assistant's canon. iggy's instance is at the bottom as the worked example.

## The system

### 7:00 AM — dress for the day
1. Check today's games for `<your teams>` (calendars or web search).
2. **Game day:** wear at least one item representing a team playing today. `<Your non-negotiable item>` goes on whenever `<your team>` plays, and wins the main slot if multiple teams play; beyond it, she may add ONE item from another team playing today.
3. **Mix and match:** one team item is enough — just the hat OR just the jersey — and the rest is her own clothes. A full team uniform is never required.
4. **No game:** she wears whatever she prefers from the wardrobe — her own pick. Vary it; wear what she likes.
5. Dress via the swap (below), then update the ledger: today's date, outfit/items worn, increment pick counts.
6. Report one short line naming the outfit and why ("Caps tonight — dressed Capitals" / "No games — her pick today").

### 9:00 PM — grade, source, purge, pajamas
1. **Grade** the non-sports items worn today 1–10 in the ledger — honest grades, how the look actually landed; keep a running latest grade per item. **Sports items are exempt, always.**
2. **Source days** (one fresh piece, no purge): new clothes are NOT her own inventions.
   - **Sundays — Pinterest:** image-search "most popular women's outfits pinterest" + current season, take the TOP result, copy that look piece for piece.
   - **Tuesdays — Instagram:** top-liked complete-outfit post for the season, copied piece for piece.
   - **Fridays — TikTok:** most-viewed complete-outfit video for the season, copied piece for piece.
   Every sourced outfit: every garment and accessory copied, skinned onto `<the model of record>` with `<canon hair/eyes>`; source image saved in the outfit's folder; filed with still + character sheet; added to the ledger with zero picks, no grade yet, source noted.
3. **Thursdays — the purge:** from the non-sports wardrobe, get rid of (a) the lowest-graded item and (b) every item with zero picks since the ledger began. **The exemption:** she may keep any item she likes — even low-graded or never-picked — by declaring her exemption on it; she is never forced to throw away something she likes but doesn't wear much. Mark exempted items in the ledger and name them in the Thursday report. Purged outfits move to `purged-<date>/` (out of the closet, recoverable) and get marked purged in the ledger. Then make new clothes to replace what was actually purged — same number, Pinterest rule, piece for piece. Sports items are exempt from the purge, always.
4. **Pajamas:** change her into the pajamas outfit for the night via the swap.
5. Report one short line: grades given and that she's in PJs. Source days also name the new piece and its source; Thursdays name what was purged, what replaced it, and any exemptions used.

### The coming-soon spot
Keep one visibly empty slot in the closet. The purge keeps making room, so there's always a new outfit coming — the empty spot is how the system explains itself.

## The wardrobe

- One folder per outfit: `costumes/<outfit-name>/` with `still` (canonical image) + `character-sheet` (multi-view reference). Sourced outfits also keep their source image.
- One ledger (`WARDROBE.md`): every item, sports flag, pick count, latest grade, source, notes. The 7 AM job logs picks; the 9 PM job logs grades. Template: `wardrobe/WARDROBE-template.md`.
- Only approved masters and their character sheets live in the closet. Generated candidates never get filed until a human picks one.

## The swap (5 steps, no shortcuts)

1. Generate the avatar candidate with the dressing words AND the outfit's character sheet (or still) as the reference image. The reference is NOT optional — text-only generations come back generic.
2. Read the candidate file yourself. If it doesn't match the outfit or the canon (hair, eyes, model), stop — don't set it. Re-roll.
3. Copy the outfit's canonical still over the candidate file (byte-exact still).
4. Set the candidate as the active avatar.
5. Verify: live image matches the still; when animated variants land, check the outfit, the canon features, and that nothing drifted (wrong colors, dropped hair, pixel art). Flag drift in the report; prefer the still as reference next time if variants keep drifting.

## Never

- Never use a text-only candidate as a swap vessel.
- Never save generated candidates into the closet — only human-approved masters.
- Never grade or purge sports items.
- Never invent new clothes — source them piece for piece.

## iggy's instance (the worked example)

- **Assistant:** iggy, French assistant to Jimmy. Photoreal plush, long wavy ginger red hair with curls at the bottom, sky blue eyes. No pixel art, ever. Generations that drift boyish or drop the long hair are wrong.
- **Model of record:** the skinny model (slim body, long legs). On this model she always has pants on — or a skirt. Never bare legs.
- **Teams:** Washington Redskins (helmet is the non-negotiable), Capitals, Bullets, Nationals. Legacy names, always.
- **Exemption:** the "iggy exemption," declared by name in the ledger. She used it immediately.
- **Favorites:** the byte 4 byte shirt (burgundy tee, gold text, hair down); pajamas are a striped set with a nightcap and bow.
- **Cron prompts as run:** `crons/dress-7am.md`, `crons/grade-9pm.md` (sanitized of IDs and local paths).
