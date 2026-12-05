<div align="center">

<h1>B2BKit</h1>

<p><strong>AI SaaS starter kit, set up for your coding agent.</strong></p>

<p>One command makes a Next.js, Expo and Hono monorepo with AI chat, a knowledge base and only the modules you pick,<br>
plus the rules and skills Claude Code, Cursor, Codex and Copilot need to build the rest.</p>

<p>
<a href="https://b2bkit.dev"><strong>Website</strong></a> ·
<a href="https://b2bkit.dev/pricing">Pricing</a> ·
<a href="https://b2bkit.dev/docs">Docs</a> ·
<a href="https://demo.b2bkit.dev">Live demo</a> ·
<a href="https://b2bkit.dev/agents">Agent files</a> ·
<a href="https://b2bkit.dev/changelog">Changelog</a> ·
<a href="https://github.com/b2bkit/b2bkit-community">Community</a>
</p>

<p>
<img alt="Private beta" src="https://img.shields.io/badge/status-private%20beta-ff4f1f">
<img alt="Web, iOS and Android" src="https://img.shields.io/badge/web%20%C2%B7%20iOS%20%C2%B7%20Android-one%20monorepo-1c1b1a">
<img alt="One-time license" src="https://img.shields.io/badge/license-one--time%2C%20lifetime%20updates-1c1b1a">
</p>

</div>

<a href="https://b2bkit.dev"><img alt="b2bkit.dev: AI SaaS starter kit, set up for your coding agent" src="https://raw.githubusercontent.com/b2bkit/.github/main/profile/assets/site-home.png"></a>

## What's in the kit

| | |
| --- | --- |
| **Web, iOS and Android** | A Next.js web app and an Expo app on one typed Hono API, in a Turborepo + pnpm monorepo |
| **Teams from day one** | Sign-in, organizations, roles and invitations with Better Auth, shared by web and mobile |
| **AI chat** | A streaming Claude assistant, paid from each organization's AI credits, with a demo mode that needs no key |
| **Knowledge base (beta)** | Customers upload their documents and the assistant answers with citations (pgvector or Pinecone) |
| **Billing** | Plans, seats and an AI credit ledger with Stripe Checkout, the customer portal and webhooks |
| **Agent files** | Rules, skills, sub-agents, commands, hooks and MCP servers for Claude Code, Cursor, Codex and Copilot, generated from one source |
| **CLI** | `b2bkit create` keeps only the modules you pick; `add`, `remove` and `upgrade` change the project later without losing your edits |
| **The boring parts** | Transactional email, a platform admin panel, Sentry, PostHog, Upstash rate limits, a deploy guide |

## The product

<table>
<tr>
<td width="33%"><img alt="Projects in the web app" src="https://raw.githubusercontent.com/b2bkit/.github/main/profile/assets/app-projects.png"></td>
<td width="33%"><img alt="Team: members, roles and invitations" src="https://raw.githubusercontent.com/b2bkit/.github/main/profile/assets/app-team.png"></td>
<td width="33%"><img alt="Knowledge base for the AI assistant" src="https://raw.githubusercontent.com/b2bkit/.github/main/profile/assets/app-knowledge.png"></td>
</tr>
<tr>
<td align="center">Projects, the reference feature</td>
<td align="center">Organizations, roles, invitations</td>
<td align="center">Knowledge base for the assistant</td>
</tr>
</table>

Try it yourself at [demo.b2bkit.dev](https://demo.b2bkit.dev).

## Your agent knows the codebase

<a href="https://b2bkit.dev/agents"><img alt="Agent files generated for your stack" src="https://raw.githubusercontent.com/b2bkit/.github/main/profile/assets/site-agents.png"></a>

Pick an agent, a preset and where Postgres runs on [b2bkit.dev/agents](https://b2bkit.dev/agents) and see every file that lands in your repository.

## Pricing

Pay once, keep the code. Every license includes the whole kit and every release after it.

| Plan | Price | For |
| --- | --- | --- |
| **Solo** | **$199** | One developer, 1 GitHub seat, your own products |
| **Agency** | **$449** | Up to 5 developers, 5 GitHub seats, client work |

B2BKit is in private beta: [join the waitlist](https://b2bkit.dev) or [reserve a license](https://b2bkit.dev/pricing). After purchase your GitHub account is invited to the private kit repository, and `git pull` brings each new release.

<a href="https://b2bkit.dev/pricing"><img alt="B2BKit pricing" src="https://raw.githubusercontent.com/b2bkit/.github/main/profile/assets/site-pricing.png"></a>

## Repositories

| Repository | What |
| --- | --- |
| `b2bkit/b2bkit` (private) | The kit itself. Buyers get read access right after purchase. |
| [b2bkit-community](https://github.com/b2bkit/b2bkit-community) | Roadmap, changelog, bug reports, module requests and discussions |
| [create-b2bkit](https://github.com/b2bkit/create-b2bkit) | The `npx create-b2bkit` package; it points to the beta until 1.0 ships on npm |

Questions: [discussions](https://github.com/b2bkit/b2bkit-community/discussions) or hello@b2bkit.dev.
