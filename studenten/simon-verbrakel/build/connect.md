# Connect-test week 7: CoinGecko via MCP

**Vraag (beide keren):** Wat kost bitcoin nu in euro, en hoeveel steeg of daalde hij de laatste 24 uur?

## Zonder MCP

"Dat kan ik je niet zeggen: zonder op te zoeken heb ik geen live koersen. Mijn kennis loopt tot juni 2026."

## Koppelen

```
claude mcp add --scope user --transport http coingecko https://mcp.api.coingecko.com/mcp
```

## Met MCP

- Tool: Called coingecko
- Bitcoin: €53.893
- Laatste 24 uur: -0,33%
- Tijdstip van de prijs: 29 november 2026 om 12:58:01 Belgische tijd
