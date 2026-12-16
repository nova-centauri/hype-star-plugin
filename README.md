![Hype Star logo](./logo.svg)

# Hype Star

Find AI tools, agent skills, and startups for a specific job. [Hype Star](https://hypestar.org) returns public directory matches, links to official sites, and source dates when available.

## Try it

- Find three tools for social research and explain how closely each one fits.
- Show the two newest listings in AI & Agent Tools.
- Look up one of those listings and link to its official website.

## Connect

Install the plugin from this repository with the Grok CLI.

```sh
grok plugin install https://github.com/nova-centauri/hype-star-plugin
grok mcp list-tools hypestar
```

Grok Build uses the portable `mcp.json` file. The Grok CLI reads `.mcp.json`. Both point to the same read-only server.

To connect only the MCP server without installing the skill, run the following command.

```sh
grok mcp add --transport http hypestar https://hypestar.org/mcp/v1
```

The connector uses Streamable HTTP. It requires no login, OAuth registration, API key, local process, or environment variables.

| Tool | What it returns |
| --- | --- |
| `find_tools` | Matches for a plain-language need, labeled strong or partial |
| `list_categories` | Category names, slugs, and counts |
| `browse` | A page of directory listings filtered by category, tag, or kind |
| `get_listing` | A public profile, official link, and available source-dated facts |

## Data and access

These four tools are read-only. They cannot submit or edit listings, access private accounts, or buy placement. Hype Star receives search terms, filters, or listing identifiers as tool arguments. Keep private information and credentials out of searches. Listings contain third-party descriptions and may change over time.

For support or to report a security or stability issue, contact [hello@hypestar.org](mailto:hello@hypestar.org). Include the affected tool and a non-sensitive example.

[Connector guide](https://hypestar.org/connect) · [Privacy](https://hypestar.org/privacy#connectors) · [Terms](https://hypestar.org/terms)

## License

The [MIT License](LICENSE) covers the plugin files in this repository. The hosted service, directory data, and third-party listing content are outside its scope.
