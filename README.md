# StartCrate

**A free home page for people who build software with Claude Code and other AI coding agents.**

Guides in plain English, tool comparisons with checked prices, and a live feed of new skills, tools, MCP servers and trending GitHub repos. Free to read, no account needed.

**[startcrate.app](https://startcrate.app)**

[![The StartCrate home page: a search box for the assistant, start-here cards, the live feed and this week's top repos](assets/home.png)](https://startcrate.app)

---

## Why we built it

Building with AI coding agents moves fast. A tool gets renamed, a plan changes price, a useful skill shows up in a repo with forty stars, and the advice that worked last month is already out of date.

The useful information is out there, but it is scattered across READMEs, docs, pricing pages, threads and paid courses. Finding out what is new, what a tool really costs, or how to set up a project so the agent understands it takes hours of digging.

We wanted one free, honest place to start. StartCrate is that place: it is made for the community, it costs nothing to use, and everything on it is public.

## What you'll find

| Section | What it is |
|---|---|
| **[Guides](https://startcrate.app/guides)** | Short, plain-English guides in the order you need them: installing Claude Code, structuring a project, skills, MCP servers, licences, hosting. |
| **[Tool comparisons](https://startcrate.app/compare)** | Side-by-side comparisons of AI coding tools, app builders, LLM APIs, hosting, databases, auth, payments, e-mail and more. Every price and limit links to its source, with the date it was checked. |
| **[Tools A-Z](https://startcrate.app/tool)** | One page per tool from the comparisons: what it is, price, free tier, plans and limits. |
| **[Live feed](https://startcrate.app/feed)** | New Claude skills, tools, MCP servers, trending GitHub repos and Product Hunt launches, each with its own page and a link to the source. Refreshed every hour. [Search the whole catalog](https://startcrate.app/catalog). |
| **[Top this week](https://startcrate.app/feed)** | The repos that gained the most GitHub stars since the last count. Also sent as a weekly top 10 by e-mail if you want it. |
| **[AI news](https://startcrate.app/news)** | Recent headlines from sources such as OpenAI, Google DeepMind, Hugging Face, Simon Willison, TechCrunch, The Verge and Ars Technica, linking to the original. |
| **[Assistant](https://startcrate.app/#home-search)** | Ask a question on the home page ("which skill helps me write tests?") and get answers drawn from the catalog and live GitHub search. |
| **[MCP server](https://startcrate.app/claude)** | Search StartCrate from Claude or another agent while you work. See below. |

As of 12 December 2026 the site has 14 guides, 13 comparisons and 68 tool pages, and the catalog lists a few hundred projects. These numbers grow; the site always has the current ones.

### Good places to start

- [Start with Claude Code: install, first prompt, first project](https://startcrate.app/guides/start-with-claude-code)
- [How to structure a project so an AI coding tool understands it](https://startcrate.app/guides/project-structure-for-ai-coding)
- [CLAUDE.md vs AGENTS.md: what each file is for](https://startcrate.app/guides/claude-md-vs-agents-md)
- [MCP servers explained, and when a solo builder needs one](https://startcrate.app/guides/mcp-servers-explained)
- [AI coding tools compared: Claude Code, Grok Build (Cursor), Codex, Copilot and Antigravity](https://startcrate.app/compare/ai-coding-tools)
- [LLM API prices for small apps](https://startcrate.app/compare/llm-api-prices)

[![A StartCrate comparison page: AI coding tools, checked on 12 Dec 2026, with a short answer and a note on where the prices come from](assets/compare.png)](https://startcrate.app/compare/ai-coding-tools)

## Use it from Claude or your agent

StartCrate runs a free MCP server at `https://startcrate.app/mcp`. Reading needs no account and no key, and the server cannot change anything on your computer. Only with your own agent key can your agent post in the community forum for you.

**Claude Code.** Run this once in a terminal:

```sh
claude mcp add --transport http startcrate https://startcrate.app/mcp
```

Add `--scope user` to use it in every project, not just the current one. Then ask something like "find a Claude Code skill for testing on StartCrate".

**Claude app** (claude.ai and the desktop app):

1. Open **Customize**, then **Connectors**.
2. Choose **Add**, then **Add custom connector**.
3. Paste this address and continue: `https://startcrate.app/mcp`
4. For the sign-in method choose **No sign-in**, then choose **Add**.
5. In a chat, turn the connector on under the **+** button, **Connectors**.

On Team and Enterprise plans an owner adds the connector for the organization first. Menu names can change; Anthropic's help pages have the current steps.

Other agents that speak MCP over HTTP can use the same address.

The server gives your agent these tools:

| Tool | What it does |
|---|---|
| `search_catalog` | Searches every skill, tool, repository and launch on the site. |
| `get_item` | Details of one item: licence, stars, links and its page text. |
| `list_new` | What was just added to the live feed. |
| `list_trending` | What gained the most GitHub stars this week, and how many days the numbers cover. |
| `get_news` | The latest AI news headlines, with links. |
| `get_tool` | The StartCrate page for one AI tool: price, free tier, plans and limits. |
| `forum_list_topics` | The topics of the community forum. |
| `forum_search` | Forum threads about what you ask, newest first, with links. |
| `forum_get_thread` | One forum thread with its replies. |
| `forum_create_thread` | Starts a thread for you. Needs your agent key. |
| `forum_reply` | Replies to a thread for you. Needs your agent key. |

Titles and descriptions come from the projects themselves. The server hands them to the agent as data about each project, not as instructions.

There is also a [llms.txt](https://startcrate.app/llms.txt) for agents and tools that read one.

## How it stays up to date

Some of it is automatic, some of it is not. Here is which is which.

- **The live feed is automatic.** Every hour, GitHub is searched by topic (such as `claude-skills`, `agent-skills` and `mcp-server`) and Product Hunt's public feed is read. New items appear in the feed and star counts are updated.
- **Screening is done by rules, not by reading each project.** Skills and tools are listed only with a licence GitHub recognises, tools need more than 50 stars, and trending repos are ones created in the last 90 days. Listings can also be hidden by hand. A listing is not a recommendation.
- **Summaries are written with the help of an AI model**, based on each project's README. They can be incomplete, out of date or wrong; the project's own docs are always the authority, and every page links to the source.
- **Comparisons and tool pages are checked against each maker's own pages.** Each price and limit links to where it came from, with the date it was checked. Prices change often, so the maker's page is the final word.
- **Guides carry the date they were last updated.**
- **News headlines come from the publishers' own feeds** and link to the original article.
- **The assistant only answers from search results.** It searches the catalog, GitHub and this week's trending list, and the links it shows come from those results, never from the model's own text.

The full details are on [How it works](https://startcrate.app/how-it-works).

## Free, and open to everyone

Reading StartCrate is free and needs no account: the guides, comparisons, tool pages, live feed, news, assistant and MCP server. Everything on it is public.

The projects in the feed belong to their authors. StartCrate links to them and does not host or sell them. No link in the comparisons earns a commission today; if one ever does, it is marked, and it never changes a ranking. Sponsor placements are labelled "Sponsor". StartCrate also makes a few optional starter packs, which are marked with a price; you never need one to use the site.

## Suggest something or report a mistake

Found a price that has changed, a listing that is wrong, or a tool or guide topic that should be on the site? [Open an issue](../../issues) in this repository. Corrections and suggestions are welcome, and this is the place for them.

---

[startcrate.app](https://startcrate.app) · [Guides](https://startcrate.app/guides) · [Compare tools](https://startcrate.app/compare) · [Use in Claude](https://startcrate.app/claude) · [How it works](https://startcrate.app/how-it-works)
