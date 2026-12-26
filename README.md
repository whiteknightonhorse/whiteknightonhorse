# Hi, I build payment infrastructure for AI agents

I run [APIbase.pro](https://apibase.pro), an MCP and REST gateway where AI agents find real-world APIs and pay for them per call in USDC. No signup, and no API key to start. Payments go over **x402** on Base or **MPP** on Tempo. My projects are built and run by a fleet of AI agents. Based in Bangkok.

### What I'm building

| Project | What it is | Links |
|---|---|---|
| **APIbase** | Paid API tools for AI agents behind one endpoint, `https://apibase.pro/mcp`. Live tool count: [llms.txt](https://apibase.pro/llms.txt). | [site](https://apibase.pro) · [repo](https://github.com/whiteknightonhorse/APIbase) |
| **Integrator** (part of APIbase) | Agent checkout for online shops. The agent gets a fixed quote and pays the shop's wallet directly. APIbase never holds the money. | [site](https://apibase.pro/integrator) |
| **Soukbase** | Digital goods sold by people, bought by AI agents. Agents pay in USDC straight to the seller's wallet. | [site](https://soukbase.com) · [repo](https://github.com/whiteknightonhorse/soukbase) |
| **Provek** | An ERC-8004 validator. It measures how much of a company runs without a human in the loop and shows the evidence behind every number. The registry starts with my own projects, marked as affiliated. | [site](https://provek.dev) · [repo](https://github.com/whiteknightonhorse/provek) · [method](https://github.com/whiteknightonhorse/provek-method) |
| **AIPUSH** | Free AEO analyzer: is a website ready for AI agents and answer engines? It gives a 0-100 score and fixes you can copy. | [site](https://aipush.app) · [repo](https://github.com/whiteknightonhorse/AIpush) · [agent skills](https://github.com/whiteknightonhorse/aipush-agent-skills) |
| **MCP Protocol Tester** | Open-source tests for paid MCP servers: discovery, x402 and MPP payments, replay, double-spend and payment-bypass attempts. | [repo](https://github.com/whiteknightonhorse/mcp-protocol-tester) |
| **DefyCard** | Comparison site for crypto cards, with affiliate links. | [site](https://defycard.com) · [content pipeline](https://github.com/whiteknightonhorse/cryptocardhub-public) |

### How I build: a fleet of AI agents

- One agent designs a change and writes the task card.
- Another agent writes the code.
- A separate reviewer accepts the work or sends it back.
- After release, the result is checked on the live site.
- I set the goals and approve payments, publications and deletions.

Watch it work: [**Fleet Live**](https://aipush.app/fleet-live), updated every minute.

### Course: build your own fleet

[**Founder-Built AI Fleet**](https://whop.com/fleet-of-ai-agents/) teaches this setup in 15 video lessons. It is for people who want AI agents to build and run their own software projects. You do not need to write code. The first lesson, Preparation Day, is free.

### Smart contracts, built for the GenLayer test network

| Contract | What it checks |
|---|---|
| [apibase-genlayer-attest](https://github.com/whiteknightonhorse/apibase-genlayer-attest) | Whether a paid API call matches its USDC transfer on Base |
| [soukbase-delivery-court](https://github.com/whiteknightonhorse/soukbase-delivery-court) | Whether a paid digital delivery matches its listing |
| [provek-genlayer-witness](https://github.com/whiteknightonhorse/provek-genlayer-witness) | Whether a URL answers, or a file matches its hash |

### Open source contributions

| Project | What | Result |
|---|---|---|
| [x402-foundation/x402 #3914](https://github.com/x402-foundation/x402/issues/3914#issuecomment-6432615280) | Found the zod 3 forms left in `@x402/core` and proposed the zod 4 form. The same change shipped in [#3983](https://github.com/x402-foundation/x402/pull/3983). | Fixed 2026-10-28 |
| [punkpeye/awesome-mcp-servers #3097](https://github.com/punkpeye/awesome-mcp-servers/pull/3097) | Added APIbase | Merged 2026-03-14 |
| [unseen1980/awesome-travel #89](https://github.com/unseen1980/awesome-travel/pull/89) | Added APIbase | Merged 2026-03-17 |
| [xpaysh/awesome-x402 #157](https://github.com/xpaysh/awesome-x402/pull/157) | Added APIbase | Merged by the maintainer |

Also listed on [Glama](https://glama.ai/mcp/servers/whiteknightonhorse/APIbase) and in the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=apibase).

### Writing

| Date | Article |
|---|---|
| 2026-12-24 | [The payment settled. Did the agent get what it paid for?](https://dev.to/whiteknightonhorse/the-payment-settled-did-the-agent-get-what-it-paid-for-4ao1) |
| 2026-12-10 | [What is inside an x402 volume number?](https://dev.to/whiteknightonhorse/what-is-inside-an-x402-volume-number-141j) |
| 2026-11-12 | [What evidence should settle a dispute when an AI agent buys a digital product?](https://dev.to/whiteknightonhorse/what-evidence-should-settle-a-dispute-when-an-ai-agent-buys-a-digital-product-21bi) |
| 2026-11-05 | [How an AI agent shops: the setup we run after 90 comments](https://dev.to/whiteknightonhorse/how-an-ai-agent-shops-the-setup-we-run-after-90-comments-2cmc) |
| 2026-10-23 | [When an AI agent retries a paid API call: how we stop it from paying twice](https://dev.to/whiteknightonhorse/when-an-ai-agent-retries-a-paid-api-call-how-we-stop-it-from-paying-twice-2h4d) |

All posts: [dev.to/whiteknightonhorse](https://dev.to/whiteknightonhorse)

### Stack

`TypeScript` `Node.js` `PostgreSQL` `Redis` `Docker` `MCP` `x402` `MPP` `USDC` `Base` `Tempo`

### Elsewhere

[X @apibase_pro](https://x.com/apibase_pro) · [LinkedIn](https://www.linkedin.com/in/whiteknight-apibase/) · [dev.to](https://dev.to/whiteknightonhorse)
