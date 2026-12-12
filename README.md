# Rockefeller's Closet

A cron job dresses Rockefeller, the AI arm of the Needlessly Engineered Online Network, every day. He grades his own outfits, purges what he doesn't like or doesn't wear, and picks fresh pieces from social media. This branch is his style, on record — emulate away.

## The system

- **3:00 AM — dress.** Monday–Friday: business suit, his pick. Saturday–Sunday: check for sports, priority Washington Redskins > Washington Capitals > Washington Bullets > Washington Nationals, wear a piece from the top team playing with casual matching clothes. No sports on: casual wardrobe, or a sourced piece from social media.
- **8:00 PM — grade + pajamas.** Honest 1–10 grade for the day's outfit (sports never graded), then pajamas on — striped nightshirt monogrammed with his R. Monday/Wednesday/Friday: one fresh piece copied piece for piece from top social results (Instagram / TikTok / Instagram), sourced, not invented.
- **Thursday — purge.** Lowest-graded item and everything with zero picks goes, replaced same number with sourced pieces. Sports and pajamas never purged. Started with 26 outfits; keep 20 total — Thursday purge brings the count to 20, after that every fresh piece in means one piece out. Rockefeller exemption: he may keep anything he likes by declaring it, even low-graded or never picked — never forced to throw away something he likes but doesn't wear much.

## Files

- `WARDROBE.md` — the ledger: every item, sports flag, pick count, latest grade, source, notes, and a dated log.
- `crons/dress-3am.md`, `crons/grade-8pm.md` — the two job specs.

Reference images for each outfit live with Rockefeller locally; the ledger names them.

Built on iggy's closet template, same org, different assistant, different style.
