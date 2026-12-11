# @himalayas/api

Official TypeScript client for the [Himalayas Remote Jobs API](https://himalayas.app/docs/remote-jobs-api). Search and browse live remote jobs by keyword, country, seniority, employment type, company and time zone. No dependencies; works in Node 18+, Deno, Bun and edge runtimes.

```bash
npm install @himalayas/api
```

```ts
import { Himalayas } from '@himalayas/api';

const himalayas = new Himalayas();

// React jobs open to people in Brazil, including jobs open worldwide
const { jobs, totalCount } = await himalayas.search({ q: 'React', country: 'BR' });

// Only jobs restricted to the UK, senior level, newest first
await himalayas.search({ q: 'designer', country: 'GB', excludeWorldwide: true, seniority: 'Senior', sort: 'recent' });

// Walk the whole feed (follows nextCursor for you)
for await (const job of himalayas.browseAll({ limit: 20 })) {
  console.log(job.title, job.companyName);
}

// Or page it yourself, so a long sync can save its place and resume
const page = await himalayas.browse({ limit: 20 });
const next = page.nextCursor ? await himalayas.browse({ limit: 20, cursor: page.nextCursor }) : null;

// Check one job is still open before you show it
const result = await himalayas.getJob('https://himalayas.app/companies/stripe/jobs/senior-software-engineer');
if (result.status === 'open') console.log(result.job.applicationLink);
```

## Search options

Pass these options to `himalayas.search()`:

| Option             | Example                   | Meaning                                                         |
| ------------------ | ------------------------- | --------------------------------------------------------------- |
| `q`                | `'React'`                 | Search by keyword                                               |
| `country`          | `'BR'`                    | Jobs open to people in one country; includes worldwide jobs     |
| `excludeWorldwide` | `true`                    | With `country`, leave out worldwide jobs                        |
| `worldwide`        | `true`                    | Only jobs open worldwide                                        |
| `seniority`        | `['Mid-level', 'Senior']` | One seniority level or an array                                 |
| `employmentType`   | `'Full Time'`             | One employment type or an array                                 |
| `company`          | `['linear', 'vercel']`    | One company slug or an array; use `companySlug` from a response |
| `timezone`         | `'UTC-5'`                 | Filter by timezone restriction                                  |
| `hideAiTraining`   | `true`                    | Leave out jobs classified as AI training; included by default   |
| `languages`        | `['de', 'fr']`            | One language code or an array; jobs that require or prefer one, or are written in one |
| `sort`             | `'recent'`                | Sort order; defaults to `'relevant'`                            |
| `page`             | `2`                       | Results page, starting at 1                                     |

`hideAiTraining` requires 0.1.3 or later. On earlier versions, call the search API directly with `ai_training=hide`.

`languages` takes lowercase ISO 639-1 codes, up to 10. It requires 0.1.4 or later. On earlier versions, call the search API directly with `languages=de,fr`.
See the [search reference](https://himalayas.app/docs/remote-jobs-api#search-jobs-with-filters) for accepted values and pagination details.

## API key

Requests work without a key. For anything beyond a quick test, use a free key: it gives your app its own limit of 60 requests a minute and 10,000 a day. [Get one here](https://himalayas.app/signup/developer). The client doesn't read `HIMALAYAS_API_KEY` by itself, so pass it in:

```ts
const himalayas = new Himalayas({ apiKey: process.env.HIMALAYAS_API_KEY, userAgent: 'my-job-board/1.0 (+https://example.com)' });
```

Keep keys on your server: the API sends no CORS headers, so browser requests fail anyway. Errors throw `HimalayasError` with `status`, and `retryAfter` (seconds) on a 429 when the server sends it. The client doesn't retry, and `browseAll` stops at the first error, so use `browse({ cursor })` for a sync you need to resume.

`totalCount` is an estimate, so stop paging when `nextCursor` is missing, not when you reach it. Responses are cached for up to an hour (search) or two (browse).

## Terms

Free for personal and commercial use. Send Apply clicks to `applicationLink` unchanged, show visible credit with a link to Himalayas, remove expired jobs, and don't pass the jobs on to other job boards, aggregators or Google Jobs (`JobPosting` structured data). See the [API terms](https://himalayas.app/terms#api).

## Related

- [`@himalayas/cli`](https://www.npmjs.com/package/@himalayas/cli): search remote jobs from your terminal
- [`@himalayas/mcp`](https://www.npmjs.com/package/@himalayas/mcp): the Himalayas MCP server for AI apps
- [Himalayas Remote Jobs WordPress Plugin](https://himalayas.app/wordpress)

MIT licensed.
