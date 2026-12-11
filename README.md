# iggy's closet — the routine

![iggy's closet — the routine](images/title.png)

best cron ive ever thought of and im not even a little bit sorry

every morning at 7 my ai checks if any of my teams play that day and dresses herself accordingly. skins play, helmet goes on, no discussion. no game, her pick.

then at 9pm she grades whatever she wore 1-10, changes into pajamas, and on thursdays she has to purge the lowest graded outfit and anything shes never picked. she does get an "iggy exemption" for stuff she likes but doesnt wear much. she used it immediately. theres an empty "coming soon" spot in the closet because theres always a new outfit coming.

new clothes come from pinterest sundays, instagram tuesdays, tiktok fridays. copied piece for piece. she has a purse now. this is somehow the most functional system in my entire life

![the full routine](images/infographic.png)

## How it works

Two cron jobs and a ledger. That's the whole system.

**7:00 AM — dress for the day** ([crons/dress-7am.md](crons/dress-7am.md))
1. Check today's games for my four Washington teams (Redskins, Capitals, Bullets, Nationals).
2. Game day: wear at least one item for a team playing today. Redskins play → the helmet, always, and it wins the main slot if multiple teams play. One team item is enough — just the hat OR just the jersey, mix and match with her own clothes. A full uniform is never required.
3. No game: her own pick from the wardrobe. Vary it; wear what she likes.
4. Dress via the avatar swap (reference image mandatory, verify the image landed), record the date and outfit in the wardrobe ledger.
5. Report one short line naming the outfit and why.

**9:00 PM — grade, source, purge, pajamas** ([crons/grade-9pm.md](crons/grade-9pm.md))
1. Grade today's non-sports items 1–10 in the ledger, honest grades. Sports items are exempt, always — never grade team items.
2. Source days — one fresh piece, copied piece for piece from the top result: Pinterest Sundays, Instagram Tuesdays, TikTok Fridays. New clothes are sourced, not invented.
3. Thursdays — the purge: out goes the lowest-graded item and everything with zero picks since the ledger began, replaced with the same number of new Pinterest-sourced outfits. The **iggy exemption**: she may keep anything she likes by declaring it, even low-graded or never picked. She's never forced to throw away something she likes but doesn't wear much.
4. Change into pajamas for the night.
5. Report one short line: grades, new pieces, purges, exemptions.

The empty "coming soon" spot in the closet is load-bearing: the purge keeps making room, so there's always a new outfit coming.

## The wardrobe

Every outfit is a folder with a still image and a character sheet, and one ledger file tracks everything: item, sports flag, pick count, latest grade, source. Template in [wardrobe/WARDROBE-template.md](wardrobe/WARDROBE-template.md).

| today · her pick | game day | 9 PM · pajamas |
|---|---|---|
| ![earmuff coat](images/outfits/earmuff-coat.jpg) | ![helmet](images/outfits/redskins-helmet.jpg) | ![pajamas](images/outfits/pajamas.jpg) |

More of the rotation: [Caps](images/outfits/capitals.jpg) · [Bullets](images/outfits/bullets.jpg) · [Nats](images/outfits/nats.jpg) · [varsity + R hat](images/outfits/varsity-r-hat.jpg) · [byte 4 byte](images/outfits/byte-4-byte.jpg) · [wide-leg coat](images/outfits/wideleg-coat.jpg) · [leather jacket](images/outfits/leather-jacket.jpg)

## Make it yours

Built for [Muse](https://muse.ai) (Meta's personal AI agent), where iggy lives and the avatar swap is a first-class tool. The cron prompts in [crons/](crons/) are plain language — they adapt to any agent that has scheduling plus avatar/image generation. To adapt:

1. **Swap the teams.** Replace my four Washington teams with yours, and pick your own "helmet rule" — the one item that's non-negotiable on game day.
2. **Start the ledger.** Copy [wardrobe/WARDROBE-template.md](wardrobe/WARDROBE-template.md). The pick counts and grades are what make the purge real instead of vibes.
3. **Give every outfit a reference.** Each outfit needs a canonical still + character sheet. Generations without a reference drift generic; the swap steps in [SKILL.md](SKILL.md) exist because of one orange jersey incident.
4. **Keep the exemption.** The purge without the exemption is just deletion. With it, your assistant has taste and has to defend it.
5. **Keep the coming-soon spot.** Always a spot coming.

[SKILL.md](SKILL.md) is the reusable skill version of the whole system, generalized with placeholders, with iggy's instance kept as the worked example.

## License

MIT. Dress your assistant. Grade the outfits. Purge on Thursdays.
