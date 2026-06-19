# Digit9 PaaS Integration Plugin

A dual Codex and Claude Code plugin for Licensed Financial Institutions integrating Digit9's Payments-as-a-Service cross-border remittance API.

## What it includes

- Canonical skills for authentication, onboarding, master data, quotes, transactions, status, and webhooks.
- Explicit scaffold, authentication-check, sandbox-test, and validation workflows.
- A bundled MCP server exposing eight typed Digit9 sandbox tools.
- Java/Spring Boot and Node.js/TypeScript partner starter projects.

## Codex

### Personal development install

The standard personal marketplace file is `~/.agents/plugins/marketplace.json`. Open **Plugins**, choose **Personal**, install **Digit9 PaaS**, then start a new thread.

The bundled MCP forwards these variables from the environment that launches Codex:

```text
D9_CLIENT_ID
D9_CLIENT_SECRET
D9_USERNAME
D9_PASSWORD
D9_SENDER
D9_COMPANY
D9_BRANCH
D9_WEBHOOK_SECRET       # optional
```

The plugin fixes `D9_BASE_URL` to `https://drap-sandbox.digitnine.com` and defaults `D9_CHANNEL` to `Direct`. Export credentials before starting Codex; adding them to `.env` after the thread starts does not update the running MCP process.

Explicit workflows:

```text
$d9-scaffold     Create a Java or Node.js partner starter
$d9-auth-check   Verify sandbox auth and required context headers
$d9-test         Create and confirm a live sandbox transaction
$d9-validate     Review integration code against Digit9 requirements
```

The seven API guidance skills can also load automatically when relevant.

### Partner marketplace

Partners install the public `Digit9paymentsorchestrator/digit9-codex-marketplace` catalog with:

```bash
codex plugin marketplace add Digit9paymentsorchestrator/digit9-codex-marketplace
```

Then run `codex`, open `/plugins`, choose the Digit9 marketplace, and install **Digit9 PaaS**. Start a new thread after installation so the skills and MCP tools are loaded.

## Claude Code

The existing Claude plugin remains supported:

```bash
claude plugin install git+https://github.com/Digit9paymentsorchestrator/digit9-paas-plugin.git
```

Use `/digit9-paas:d9-scaffold`, `/digit9-paas:d9-auth-check`, `/digit9-paas:d9-test`, and `/digit9-paas:d9-validate`.

## Coverage

The v0.1 plugin covers OAuth2 authentication, hosted KYC onboarding, corridors and bank masters, quote TTL handling, C2C/B2B transaction creation, confirmation and polling, and signed webhook processing.

## Support

- API documentation: <https://developer.digitnine.com>
- Sandbox access: contact your Digit9 integration manager
- Plugin issues: use the official Digit9 plugin repository once published
- Official directory readiness: see [OFFICIAL_DIRECTORY_SUBMISSION.md](OFFICIAL_DIRECTORY_SUBMISSION.md)
