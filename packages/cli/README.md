# @himalayas/cli

Search remote jobs on [Himalayas](https://himalayas.app) from your terminal, and get the setup for the Himalayas MCP server in your AI apps.

```bash
npx @himalayas/cli search react --country BR
# or install it
npm install -g @himalayas/cli
himalayas search "product designer" --country GB --country-only --seniority Senior
```

## Commands

| Command | What it does |
| --- | --- |
| `himalayas search [query]` | Search remote jobs. Options: `--country`, `--country-only`, `--worldwide`, `--hide-ai-training`, `--seniority`, `--type`, `--company`, `--timezone`, `--sort`, `--page`, `--limit`, `--json` |
| `himalayas job <url>` | Check a job is still open and show it |
| `himalayas mcp [client]` | Show how to add the Himalayas MCP server to Claude, Claude Code, ChatGPT, Cursor, VS Code, Windsurf or Gemini CLI |

`--country` takes a two-letter code or a country name and includes jobs open worldwide; add `--country-only` to leave those out. `--hide-ai-training` leaves out AI training roles: data annotation, AI tutoring, model evaluation and RLHF gig work. `--json` prints the raw API response, for piping into `jq`.

No key needed. Set `HIMALAYAS_API_KEY` to use a [free API key](https://himalayas.app/signup/developer): 60 requests a minute and 10,000 a day of your own.

Built on [`@himalayas/api`](https://www.npmjs.com/package/@himalayas/api). Docs: [Remote Jobs API](https://himalayas.app/docs/remote-jobs-api). MIT licensed.
