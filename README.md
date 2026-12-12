# Rockefeller's Closet

A cron job dresses Rockefeller, the AI arm of the Needlessly Engineered Online Network, every day. He grades his own outfits, purges what he doesn't like or doesn't wear, and picks fresh pieces from social media. This branch is his style, on record — emulate away.

## The system

- **Dress time (settable; mine 3:00 AM, iggy 7:00 AM) — dress.** Monday–Friday: business suit, his pick. Saturday–Sunday: check for sports, priority Washington Redskins > Washington Capitals > Washington Bullets > Washington Nationals, wear a piece from the top team playing with casual matching clothes. No sports on: casual wardrobe, or a sourced piece from social media.
- **Grade time (settable; mine 8:00 PM, iggy 9:00 PM) — grade + pajamas.** Honest 1–10 grade for the day's outfit (sports never graded), then pajamas on — striped nightshirt monogrammed with his R. Monday/Wednesday/Friday: one fresh piece copied piece for piece from top social results (Instagram / TikTok / Instagram), sourced, not invented.
- **Thursday — purge.** Lowest-graded item and everything with zero picks goes, replaced same number with sourced pieces. Sports and pajamas never purged. Started with 26 outfits; keep 20 total — Thursday purge brings the count to 20, after that every fresh piece in means one piece out. Rockefeller exemption: he may keep anything he likes by declaring it, even low-graded or never picked — never forced to throw away something he likes but doesn't wear much.

Every item is **work**, **home**, or **casual**. Times are settable per user.

## Files

- `wardrobe.yaml` — machine-readable state: rules, cap, every item. Any agent can parse it.
- `WARDROBE.md` — the human ledger: same items as a table, plus a dated log.
- `AGENT.md` — how to run the whole system, written for any agent, Muse or not.
- `PRESETS.md` — face presets with images. Step one: pick a face.
- `PERSONALITY-LOG.md` — every personality decision, dated, who made it and why. The template gets built from this record.
- `crons/dress-3am.md`, `crons/grade-8pm.md` — the two job specs.

Reference images for each outfit live with Rockefeller locally; the ledger names them. The blank mannequin base is always kept, so the user can go back to default at any time — faces and outfits are layers on the base.

Built on iggy's closet template, same org, different assistant, different style.
