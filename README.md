# RaryLib

Search films, series, anime, books, games, albums and art, see where to watch in France, releases and guides. Link an account for your library.

- Server: `https://rarylib.app/api/mcp` (remote HTTPS, Streamable HTTP)
- 17 tools: 9 read-only catalogue tools, `creer_bibliotheque`, and 7 linked-account tools (`lire_bibliotheque`, `classer_oeuvre`, `retirer_oeuvre`, `gerer_agenda`, `creer_soiree`, `suivre_createur`, `suggerer_oeuvre`) that need OAuth sign-in.
- Catalogue tools work without an account. Account tools use OAuth (dynamic client registration).
- Documentation: https://rarylib.app/connecter-claude
- Publisher: Lumyo Studio, https://rarylib.app

## Skills

- **where-to-watch**: "Where can I watch Inception?", "A comedy under 100 minutes on Netflix". Gives the subscription platforms in France, with their source.
- **watch-and-reading-order**: "In what order should I read Dune?", "Where do I start with Star Wars?". Gives the order without spoilers and links the matching RaryLib guide.
- **get-started**: how to use the RaryLib tools well.

Catalogue texts and guides are in French. Platform availability covers France only and comes from JustWatch through TMDB. Privacy: https://rarylib.app/en/privacy

## Install

- Skills only, in any agent that reads skills: add `lumyo-studio/rarylib-plugin` with the skills.sh command line tool
- Antigravity: `agy plugin install https://github.com/lumyo-studio/rarylib-plugin`
- Gemini CLI: `gemini extensions install https://github.com/lumyo-studio/rarylib-plugin`
- Any other MCP client: add the server URL above as a remote (Streamable HTTP) MCP server.
