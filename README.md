# A parts catalogue AI agents can order from

A short demo of an agent-facing layer for an online plumbing, heating and HVAC parts
supplier: an API and an MCP server that let an AI assistant find the right part, check
stock and delivery, and place the order, plus what the supplier sees.

[![Watch the demo video (no sound, captions on screen)](poster.png)](https://cdn.jsdelivr.net/gh/ALIBCJH/agent-ordering-demo@main/demo.webm)

**[▶ Watch the video](https://cdn.jsdelivr.net/gh/ALIBCJH/agent-ordering-demo@main/demo.webm)** (about a minute and a half, no sound, captions on screen)

> **Sample data.** All 422 parts, brands, prices and stock levels in the demo are
> invented. Orders are not real, and the traffic and revenue figures on the dashboard
> are simulated. It is an independent demo and is not affiliated with any supplier.

## What the video shows

1. **An agent places an order.** A real Claude session turns a discontinued pump number into the current part, adds two valves, checks delivery to the job site and orders: 9 calls, $301.37.
2. **A person stays in charge.** Each agent key has a per-order limit. A larger order is held, and the agent hands a checkout link to a person.
3. **The supplier sees it all.** Revenue from agent orders, carts that became orders, held orders, and searches that found nothing.

## How it is built

- **A thin layer.** The MCP server only calls a REST API over the catalogue and holds no data of its own.
- **One key per agent.** Each caller passes its own API key through. The key decides whether it may order and how large an order it may place without a person.
- **Cross-reference first.** The number on an old or discontinued part leads straight to the current part.
- **Search by specification.** Size, connection, voltage and so on, as exact filters, with stock and a delivery date for a ZIP code.
- **Two transports.** stdio for desktop assistants and streamable HTTP for hosted use.

Built by Simon Juma. This repository holds only the video and its page; the demo's
source code is available on request.
