# @himalayas/cli

Search remote jobs on [Himalayas](https://himalayas.app) from your terminal, and get the setup for the Himalayas MCP server in your AI apps.

```bash
npx @himalayas/cli search react --country BR
# or install it
npm install -g @himalayas/cli
himalayas search "product designer" --country GB --country-only --seniority Senior
```

## Commands

| Command                    | What it does                                                                                                      |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `himalayas search [query]` | Search remote jobs with the options below                                                                         |
| `himalayas job <url>`      | Check a job is still open and show it                                                                             |
| `himalayas mcp [client]`   | Show how to add the Himalayas MCP server to Claude, Claude Code, ChatGPT, Cursor, VS Code, Windsurf or Gemini CLI |

## Search options

| Option                | What it does                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| `--country <country>` | Jobs open to people in one country, including worldwide jobs; accepts a two-letter code or country name |
| `--country-only`      | With `--country`, leave out worldwide jobs                                                              |
| `--worldwide`         | Only jobs open worldwide                                                                                |
| `--seniority <list>`  | Filter by seniority, such as `Senior` or `Mid-level,Senior`                                             |
| `--type <list>`       | Filter by employment type, such as `"Full Time"` or `"Part Time,Contractor"`                            |
| `--company <slug>`    | Filter by company slug                                                                                  |
| `--timezone <offset>` | Filter by timezone restriction, such as `UTC-5`                                                         |
| `--hide-ai-training`  | Leave out jobs classified as AI training; included by default                                           |
| `--languages <list>`  | Language codes, such as `de` or `de,fr`: jobs that require or prefer one, or are written in one         |
| `--sort <order>`      | Sort by `relevant` (default), `recent`, `salaryAsc` or `salaryDesc`                                     |
| `--page <n>`          | Results page, starting at 1                                                                             |
| `--limit <n>`         | Show at most this many jobs from the returned page; defaults to 10                                      |
| `--json`              | Print the full API response as JSON, for piping into `jq`; ignores `--limit`                            |

`--hide-ai-training` requires 0.1.3 or later. On earlier versions, call the search API directly with `ai_training=hide`.
`--languages` requires 0.1.4 or later. On earlier versions, call the search API directly with `languages=de,fr`.
Run `himalayas --help` for short flags and accepted values.

## API key and runtime

No key needed. Set `HIMALAYAS_API_KEY` to use a [free API key](https://himalayas.app/signup/developer): 60 requests a minute and 10,000 a day of your own.

Requires Node.js 18 or later.

Built on [`@himalayas/api`](https://www.npmjs.com/package/@himalayas/api). Docs: [Remote Jobs API](https://himalayas.app/docs/remote-jobs-api). MIT licensed.
