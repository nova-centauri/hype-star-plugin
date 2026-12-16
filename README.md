![Hype Star logo](./logo.svg)
# Hype Star

Find AI tools, agent skills, and startups for a specific job. You can also submit an app you represent to [Hype Star](https://hypestar.org) for editorial review.

## Try it

- Find three tools for social research and explain how closely each one fits.
- Show the two newest listings in AI & Agent Tools.
- Look up one of those listings and link to its official website.
- Help me submit my app to Hype Star. Suggest a category and show me the details before you send it.

## Submit an app

1. Add a visible [Hype Star badge](https://hypestar.org/badge) to your site for a new free listing.
2. Give Grok the app’s public URL and pick a category. If the badge is on a separate page, include its URL on the same host. Use clean public URLs without credentials, query parameters, or fragments.
3. Check the details. Confirm that you represent the app and authorize Hype Star to read its public pages and receive the submission.

Hype Star checks the badge and eligibility, saves a private draft for a new submission, and notifies reviewers. Grok can also tell you if a submission is already pending or the app is already listed. Only approved listings can become public. See the [listing rules](https://hypestar.org/rules).

## Connect

Install the plugin from this repository with the Grok CLI.

```sh
grok plugin install https://github.com/nova-centauri/hype-star-plugin
grok mcp list-tools hypestar
```

If you installed an earlier release from GitHub, run `grok plugin update hype-star`. Version 3 adds one write tool, `submit_app`. Grok Build uses the portable `mcp.json` file. The Grok CLI reads `.mcp.json`. Both now connect to `https://hypestar.org/mcp/v2`.

In the Grok app, add a custom connector with that URL. For a read-only connection, use `https://hypestar.org/mcp/v1` instead.

To connect only the MCP server without installing the skill, run the following command.

```sh
grok mcp add --transport http hypestar https://hypestar.org/mcp/v2
```

The connector uses Streamable HTTP. It requires no login, OAuth registration, API key, local process, or environment variables.

| Tool | What it returns |
| --- | --- |
| `find_tools` | Matches for a plain-language need, labeled strong or partial |
| `list_categories` | Category names, slugs, and counts |
| `browse` | A page of directory listings filtered by category, tag, or kind |
| `get_listing` | A public profile, official link, and available source-dated facts |
| `submit_app` | The submission status after you confirm the public details |

## Data and access

The four discovery tools are read-only. Hype Star receives search terms, filters, or listing identifiers as tool arguments. Only `submit_app` can create a draft. It sends the public app URL, category slug, optional badge page, and confirmation flag. The plugin cannot edit or publish listings, access private accounts, or buy placement. Keep private information and credentials out of requests.

For support or to report a security or stability issue, contact [hello@hypestar.org](mailto:hello@hypestar.org). Include the affected tool and a non-sensitive example.

[Connector guide](https://hypestar.org/connect) · [Privacy](https://hypestar.org/privacy#connectors) · [Terms](https://hypestar.org/terms)

## License

The [MIT License](LICENSE) covers the plugin files in this repository. The hosted service, directory data, and third-party listing content are outside its scope.
