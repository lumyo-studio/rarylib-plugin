---
name: where-to-watch
description: Finds which streaming subscription in France has a film, series or anime, and suggests something to watch tonight from a mood, a genre, a platform or a maximum length. Use when the user asks "where can I watch X", "is X on Netflix", "what should we watch tonight", "où regarder X", "sur quelle plateforme", or wants a film idea and is in France or reads French.
---

# Where to watch, in France

Availability data covers **France only**, subscriptions only (no rental or purchase). If the user is clearly in another country, say so before giving any platform.

## A title is given

1. `chercher_oeuvre` with the title as the user wrote it.
2. Several works often share a title (Dune: two films, a series, a novel, a game). If the year, the creator or the conversation does not settle it, ask which one. Do not pick silently.
3. `lire_fiche_oeuvre` with the chosen `id`. Read the platforms in `ou_regarder`.
4. Answer with the platforms, then the source given in `ou_regarder`, then the link to the work page (`url`, or `url_en` when answering in English and it exists).

If `ou_regarder` is empty or missing, say that no subscription in France is listed for it. Do not guess a platform from memory: catalogues change every week.

## No title, only a wish

1. `recommander_oeuvres` with what the user actually said: `humeur`, `genre`, `plateforme`, `duree_max_minutes`, `annee_min`, `annee_max`, or `aimes` with 1 to 5 titles they liked. Leave out what they did not say.
2. Offer three works at most, one line each on why it fits, with its link. No spoilers.
3. Several people choosing together: `creer_soiree` gives a link where everyone votes. Create it only if they want it.

## If the RaryLib tools are not available

Tell the user how to add the connector: https://rarylib.app/connecter-claude (free, no account needed to search). Until then, do not invent availability.
