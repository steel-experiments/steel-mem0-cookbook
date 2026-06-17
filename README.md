# Steel × mem0 — cookbook proposal

> ⚠️ **Disclaimer — early-stage conceptualization, authored by an AI coding agent.**
>
> This repository is an **early draft conceptualization** exploring a potential Steel × mem0 collaboration. It is **not** a finished product, not an official release, and contains **no working code** — only a design proposal (`README.md`) and a draft cookbook article (`mem0-shopping-agent.mdx`). The example described inside has not been built yet.
>
> The contents were **written entirely by an AI coding agent** (Claude, by Anthropic) as a design exercise under human direction. Some framework and SDK shapes are noted as verified in the *Status* section below, but several integration details (e.g. exact `steel-sdk` scrape response fields, the `mem0ai` JS `search()` return shape) remain **illustrative and unverified**. Do not treat anything here as accurate documentation — verify against the official [Steel](https://docs.steel.dev) and [mem0](https://docs.mem0.ai) docs before building.
>
> This is **not** an official statement from Steel or mem0 and implies no formal partnership or endorsement. It is an experiment shared publicly for transparency and feedback. See [`DISCLAIMER.md`](./DISCLAIMER.md) for the full disclaimer.

## The pitch in one sentence

> **mem0 remembers the user; the Claude Agent SDK runs the loop; Steel acts on the web.** A cookbook where a Node agent browses live retail pages through Steel and applies the user's *durable* preferences — budget, constraints, prior corrections — recalled from mem0 across sessions.

Steel and mem0 are stack neighbors that don't overlap: Steel is ephemeral execution infra (cloud browsers that *do* things), mem0 is durable state infra (memory that *remembers* across sessions), and the Claude Agent SDK is the loop that connects them. The collaboration lives at the application layer, and a shopping/research concierge is the cleanest place to show it.

## Chassis decision: Claude Agent SDK (not a hand-rolled loop)

The agent needs *some* loop. Rather than write one, the recipe uses `@anthropic-ai/claude-agent-sdk` — the engine behind Claude Code, exposed as a Node library. It already has a Steel sibling ([`claude-agent-sdk`](../../docs/content/docs/cookbook/claude-agent-sdk.mdx)), so "Steel + Claude Agent SDK" is an established pairing; this recipe is "that, plus a memory layer." Readers who've done the first one only have to learn one new idea.

The SDK's `query()` takes a `systemPrompt` and yields a final `result` message — which means memory wraps it **deterministically**, not as a tool inside it:

- **Before `query()`:** `recall(userId, …)` → fold the facts into `systemPrompt`.
- **`query()` owns the middle:** the model calls a `browse` tool (Steel scrape) served over an in-process MCP server.
- **After `query()`:** `remember(userId, exchange)` with the final answer.

This preserves the load-bearing guarantee — **recall shapes *this* turn's browsing** — without the model ever deciding whether to remember. (A fully-agentic alternative exists: mem0 ships an [MCP server](https://docs.mem0.ai/platform/mem0-mcp), so you can expose save/search as tools and let the model drive memory. That's the *Make it yours* variant, not the flagship — determinism is the better default for a teaching recipe.)

## Why this example (and not the obvious other one)

The most natural-seeming Steel × mem0 idea is a **price watch** — Steel scrapes a price every hour, mem0 stores it, alert on change. **Don't build that one.** A numeric snapshot is a database row, not a memory; mem0's semantic recall adds nothing a `SELECT … ORDER BY captured_at DESC` doesn't do better, and shipping it as the flagship would make mem0 look gratuitous. (The existing `convex-price-watch` recipe already owns that niche — correctly — using Convex as the store.)

The memory-shaped problem is **durable user preferences and corrections that must steer future browsing**, e.g.:

- "I already own a Baratza grinder — never recommend espresso machines that bundle one."
- "Budget under $500, small kitchen, no built-in grinders."
- "I avoid brand X after the last return."

That last category — a *correction* expressed in session 1 that must shape every future session — is exactly what mem0 is built for, and it only matters if the agent is actually *checking live pages* (Steel). Without mem0 the agent re-asks every session; without Steel it can't verify current options. Both pieces are load-bearing.

## The example: a purchase-research agent that remembers you

Two-session CLI demo against the same `user_id`:

1. **Session 1.** User describes what they want and states a few durable constraints. The agent browses live retail pages through Steel, filters the field, answers, and stores the exchange in mem0.
2. **Session 2 (fresh process, no chat history).** User asks a related question. The agent recalls the constraints from mem0, steers its Steel queries by them, and honors "don't bundle a grinder" — without ever being told again.

The memorable moment is session 2 honoring a preference it was never given. That's the entire collab value prop in one screenshot.

```
examples/mem0-shopping-agent/
├── package.json        # @anthropic-ai/claude-agent-sdk, mem0ai, steel-sdk, zod
├── .env.example        # STEEL_API_KEY, MEM0_API_KEY, ANTHROPIC_API_KEY
└── src/
    ├── memory.ts       # mem0 client: recall(user_id, query) + remember(user_id, msgs)
    ├── browse.ts       # Steel scrape exposed as the agent's `browse` tool
    ├── agent.ts        # recall → query() → remember
    └── index.ts        # two-session demo against one user_id
```

## The load-bearing details (this is the actual cookbook value)

Every good Steel cookbook documents the *one non-obvious thing* that makes the integration work (`convex-price-watch`: the `delay` for client-side hydration; `claude-agent-sdk`: `tools: []` + `settingSources: []`). Ours:

1. **Memory bookends the loop, it isn't a tool inside it.** Recall before `query()` (into `systemPrompt`), remember after (from the final result). This is the structural decision — see *Chassis decision* above.
2. **The mem0 `add()` / `search()` shapes are the gotcha.** `search()` scopes via `filters={ user_id }` and wraps results in a `{ results: [...] }` envelope (Python) or returns the list directly (JS) — extract before iterating. `add()` takes `user_id` *directly* plus a list of `{role, content}` dicts, **not** a `text=` string. Pass the full exchange so the extractor pulls durable facts, not raw turns.
3. **`tools: []` and `settingSources: []`.** Drop the Claude Code built-in catalog so the agent can only act through `browse`; ignore local `.claude/` so it runs identically everywhere. Inherited from the sibling recipe.
4. **Steel output is a better memory input than the user's string.** Retail pages hydrate client-side (`waitFor` on the scrape). Store the agent's *answer* — which reflects what Steel saw and what memory filtered — not the raw page HTML.

## What's explicitly out of scope (keep the collab honest)

- **Don't store verified research claims or cited findings in mem0.** That's the Atlas use case, and mem0's fact extraction would flatten away the citations and verification status that are the whole point. mem0 fits *user + workflow* memory around research, not the research claims themselves.
- **No LLM-free cron snapshot recipe.** That's `convex-price-watch`'s job and a DB is the right store.

## Sibling idea (phase 2, if the first lands)

A **stateful monitoring agent that learns site quirks** — a recurring Steel workflow on a logged-in dashboard that stores *procedural* memory in mem0 ("the export button moved to X", "the CAPTCHA approach that worked", "logged in via profile Y"). Touches the `profiles` + `credentials` recipes and the procedural/identity-memory angle. More moving parts (auth, fragile selectors), so it's a better *second* cookbook than a first.

## Status / what needs building

Verified against current docs:
- ✅ Claude Agent SDK: `@anthropic-ai/claude-agent-sdk`, `tool()` + `createSdkMcpServer()` + `query()` async iterator, `tools: []` / `settingSources: []`, final text on `message.type === "result"`.
- ✅ mem0 MCP server exists (`docs.mem0.ai/platform/mem0-mcp`) — used as the *Make it yours* agentic variant.
- ✅ Cookbook format, author handle (`nibzard`), and sibling conventions matched.

Still to do before publish:
- [ ] Build the example repo at `examples/mem0-shopping-agent` (skeleton above).
- [ ] Confirm exact `steel-sdk` scrape response field names (`.data?.markdown`) against current docs — illustrative in the draft.
- [ ] Confirm `mem0ai` JS `search()` return shape vs the Python envelope (the draft's `recall` handles both).
- [ ] Pin the demo to a stable, JS-rendered retail-ish target page so the cookbook doesn't rot.
- [ ] Fill in `sourceUrl` / commit placeholders in the `.mdx`, then drop it into `docs/content/docs/cookbook/`.

The publish-ready cookbook draft is `mem0-shopping-agent.mdx` next to this file.
