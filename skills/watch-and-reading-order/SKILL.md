---
name: watch-and-reading-order
description: Gives the order to watch, read or play a saga (films, series, anime, manga, novels, games) without spoilers, with release order and story order kept apart, plus the French titles and the guide to link. Use it for famous sagas too (Dune, Star Wars, One Piece), because lists from memory miss recent and upcoming releases. Use when the user asks "in what order should I watch/read/play X", "where do I start with X", "do I need to see X before Y", "book or film first", "dans quel ordre regarder", "par où commencer".
---

# Watch, reading and play order

## Steps

1. `lister_saga` with the name of the saga. It returns the works in **release order** and, when one exists, the RaryLib guide (`guide.slug`).
2. If there is a guide, `lire_guide` with that slug and follow it: it says which order suits a first time, and what can be skipped. Guides are in French; translate for the user.
3. If there is no guide, give the release order from `lister_saga`. Say it is the release order and that it is not the order of the story. Add a story order only if you are sure of it, and say it does not come from RaryLib.
4. No saga found: `chercher_oeuvre` with the title, then the related works on its page with `lire_fiche_oeuvre`.

## Answer

- Start with the direct answer: the first work to pick, then the numbered list.
- Separate what is essential from what is optional.
- Never reveal a plot point, not even to explain why one work comes before another. Say "after this one, because it relies on it".
- Mention works that are not out yet as such, with their year.
- End with the link to the guide, or to the saga page (`url_univers`).

## If the RaryLib tools are not available

The guides are public pages: https://rarylib.app/guides. Read the matching one and link it.
