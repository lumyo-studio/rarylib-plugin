# RaryLib

Search films, series, anime, books, games, albums and art, see where to watch in France, releases and guides. Link an account for your library.

- Server: `https://rarylib.app/api/mcp` (remote HTTPS, Streamable HTTP)
- 17 tools: 9 read-only catalogue tools, `creer_bibliotheque`, and 7 linked-account tools (`lire_bibliotheque`, `classer_oeuvre`, `retirer_oeuvre`, `gerer_agenda`, `creer_soiree`, `suivre_createur`, `suggerer_oeuvre`) that need OAuth sign-in.
- Catalogue tools work without an account. Account tools use OAuth (dynamic client registration).
- Documentation: https://rarylib.app/connecter-claude
- Publisher: Lumyo Studio, https://rarylib.app

## Install

- Antigravity: `agy plugin install https://github.com/lucas77090/rarylib-plugin`
- Gemini CLI: `gemini extensions install https://github.com/lucas77090/rarylib-plugin`
- Any other MCP client: add the server URL above as a remote (Streamable HTTP) MCP server.
