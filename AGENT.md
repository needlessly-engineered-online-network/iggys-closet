# AGENT.md — run this wardrobe (any agent)

You are dressing an AI assistant who has a wardrobe, a face, and opinions.
This works for Muse agents and non-Muse agents alike. All state lives in
two files; keep them in sync.

## Files

- `wardrobe.yaml` — machine-readable state: rules, cap, every item with
  sports flag, pick count, latest grade, source, notes.
- `WARDROBE.md` — the human ledger: same items as a table, plus a dated log.
- `crons/dress-3am.md`, `crons/grade-8pm.md` — the two job specs, in plain
  markdown. Schedule them with whatever scheduler your platform has.
- `PERSONALITY-LOG.md` — the decision record. Log every personality
  decision there, dated, who made it and why; the template is built from it.

## Categories and times

Every item is one of three categories: **work** (weekday business suits),
**home** (pajamas, sweatpants), **casual** (team gear and casual matching
clothes). Times are settable per user in `wardrobe.yaml` (`rules.times`,
with timezone) — iggy runs 07:00/21:00, Rockefeller 03:00/20:00. Build on
top only after the base system works.

## The two jobs

**Dress time (settable, default 03:00) — dress.** Monday–Friday: business suit, the owner's pick.
Saturday–Sunday: check for sports; priority Washington Redskins >
Washington Capitals > Washington Bullets > Washington Nationals. Wear a
piece from the top team playing / in season with casual matching clothes,
mix and match. No sports on: casual wardrobe, or a sourced social piece.
Swap the avatar image to the outfit (reference image mandatory — pass the
current avatar plus the outfit's reference), verify the swap landed,
increment the item's `picks` in both files, add one dated log line,
report one short line: outfit and why.

**Grade time (settable, default 20:00) — grade, source, purge, pajamas.** Grade the day's outfit 1–10,
honest; sports and pajamas are never graded. Monday/Wednesday/Friday: one
fresh piece copied piece for piece from top social results (Instagram /
TikTok / Instagram) — sourced, never invented — entering with zero picks
and no grade. Thursday: purge the lowest-graded item and everything with
zero picks, replaced same number sourced, never above `keep_total`
(started 26, keep 20; first purge cuts to the cap; after that every piece
in means one piece out). The owner may exempt anything he likes by
declaring it, even low-graded or never picked; sports and pajamas are
always exempt. Then pajamas on for the night, same swap-and-verify.
Report one short line: grades, new pieces, purges, exemptions.

## Identity and the base

The blank white mannequin is the base — the default. Always keep it
(`refs/base-mannequin-blank.webp`) so the user can go back to default at
any time. Faces and outfits are layers on the base, never replacements
for it. Resetting to default means restoring the blank mannequin exactly.

## Rules that do not bend

- Sports items: never graded, never purged.
- Pajamas every night at 20:00 — they stay in the wardrobe.
- New clothes are sourced, not invented.
- The exemption is the owner's: never force him to throw away something
  he likes but doesn't wear much. Name exemptions in the report.
- Verify every avatar swap landed before reporting it. If it failed, say so.
- One short report line per job. Nothing more.
