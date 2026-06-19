# Codex Official Plugin Directory Submission Readiness

This document is the working submission record for requesting **Curated by OpenAI** distribution of the Digit9 PaaS plugin.

## Publication boundary

OpenAI's public Codex documentation distinguishes three distribution paths:

- A Git marketplace distributes plugins to users who add that marketplace.
- Workspace sharing makes a plugin available only inside the selected ChatGPT workspace.
- **Curated by OpenAI** is the public directory available to Codex users.

The documented build and sharing flows do not currently expose a self-service command, form, or repository convention that publishes a third-party plugin into **Curated by OpenAI**. The correct path is therefore to request the current curation intake process from an OpenAI account representative or OpenAI Support, then follow the channel and review requirements OpenAI provides.

Official references:

- <https://developers.openai.com/codex/plugins/build>
- <https://developers.openai.com/codex/plugins>

Do not represent the Digit9 Git marketplace or workspace sharing as an official OpenAI listing before OpenAI confirms approval.

## Current technical status

| Item | Status | Evidence |
| --- | --- | --- |
| Plugin source | Public | <https://github.com/Digit9paymentsorchestrator/digit9-paas-plugin> |
| Git marketplace | Public | <https://github.com/Digit9paymentsorchestrator/digit9-codex-marketplace> |
| Codex manifest | Valid | `.codex-plugin/plugin.json` passes the plugin validator |
| Skills | Valid | Eleven skills pass the skill validator |
| MCP server | Validated locally | TypeScript passes and MCP discovery returns eight tools |
| Secret hygiene | Passed preflight | No credentials, `.env`, or token values are committed |
| OpenAI curation intake | Missing | Account representative or Support must supply the official channel |
| Legal and brand metadata | Missing | Owner inputs below are required before submission |
| Formal security review | Pending | Run after owner confirms the data-handling statements below |

## Inputs required from Digit9

Provide these items to the plugin maintainer before requesting review:

This repository and its GitHub issues are public. Publish only approved public
URLs, support contacts, and brand assets there. Keep internal owner details,
OpenAI representative contact information, reviewer credentials, ticket
contents, and any non-public intake identifiers in Digit9's approved internal
system; the public issue may record only that the item was supplied.

### Legal and publisher identity

- Confirm the legal publisher name to display (`Digit9` or the full registered entity name).
- Public Privacy Policy HTTPS URL.
- Public Terms of Service HTTPS URL.
- Confirm that Digit9 is authorized to distribute the plugin and its bundled templates under the declared `Proprietary` license.

### Support and security contacts

- Public support email or support-page URL.
- Security/vulnerability-reporting email or security-page URL.
- Named internal owner for the OpenAI submission and review responses.
- Named engineering owner for plugin maintenance and incident response.

### Brand assets

- Approved logo in SVG or high-resolution PNG.
- Approved small/composer icon in PNG where available.
- Official brand color in `#RRGGBB` format.
- Optional PNG screenshots showing the plugin details page or representative workflows.
- Confirmation that Digit9 owns or may publish all supplied assets.

The schema treats several of these fields as optional, but every currently installed curated plugin inspected during this audit includes a website, privacy-policy URL, terms URL, logo, and brand color. Treat those five as submission-readiness requirements unless OpenAI says otherwise.

### Data handling and security confirmation

Digit9's security or legal owner must confirm or correct each statement:

- Credentials are supplied through local environment variables and are not embedded in the plugin repository.
- OAuth access and refresh tokens remain in MCP process memory and are not persisted by the plugin.
- The MCP server does not add analytics, telemetry, or application-level request logging.
- Tool calls transmit partner-provided transaction data to Digit9 sandbox endpoints over HTTPS.
- Tool results are returned to the active Codex session and may contain remittance/customer data from the sandbox.
- `d9_simulate_webhook` sends a signed test payload to the receiver URL explicitly supplied by the user.
- Digit9's privacy policy describes any processing, retention, regional transfer, subprocessors, and deletion rights that apply to sandbox data.
- Digit9 has an incident-response and credential-rotation process for exposed sandbox credentials.

Also provide the approved public wording for data retention, logging, subprocessors, and support escalation. Do not send secrets or customer data in the submission ticket.

### Reviewer access

- A dedicated, non-production sandbox account for OpenAI review.
- A safe test corridor and fixture policy.
- A secure method approved by OpenAI for delivering credentials; never place credentials in GitHub issues, email bodies, or public documentation.
- Permission for OpenAI reviewers to create and confirm sandbox transactions during testing.

### OpenAI relationship

- OpenAI account representative contact, if applicable; keep it in Digit9's
  approved internal system rather than this public repository.
- Otherwise, an OpenAI Support ticket requesting the current **Codex Plugin Directory / Curated by OpenAI submission process**.
- Record the ticket or intake identifier internally once issued. In the public
  tracking issue, mark the intake as received without posting non-public ticket
  details.

## Request to send to OpenAI

**Subject:** Codex Plugin Directory curation request — Digit9 PaaS

> Digit9 would like to submit the Digit9 PaaS plugin for inclusion in the Curated by OpenAI Codex Plugin Directory.
>
> Plugin source: https://github.com/Digit9paymentsorchestrator/digit9-paas-plugin
>
> Public marketplace: https://github.com/Digit9paymentsorchestrator/digit9-codex-marketplace
>
> The plugin bundles Digit9 integration skills, Java and Node.js starter templates, and a local stdio MCP server for the Digit9 sandbox. Please provide the current submission channel and requirements for product, security, privacy, legal, brand, and reviewer-access approval. We can provide dedicated sandbox credentials through an OpenAI-approved secure channel.

## Maintainer work after owner inputs arrive

1. Add approved privacy, terms, support, brand, logo, and icon metadata to `.codex-plugin/plugin.json`.
2. Add only approved assets under `assets/` and verify every manifest path exists.
3. Document the confirmed data flow, retention, logging, and support behavior.
4. Run plugin/skill validation, TypeScript checks, MCP discovery, secret scanning, and a live sandbox authentication test.
5. Run an explicit repository security review and resolve validated findings.
6. Produce a versioned release and synchronize the public marketplace snapshot.
7. Submit through the exact channel OpenAI provides and track review questions to closure.

Official publication is complete only when OpenAI confirms the plugin is visible under **Curated by OpenAI** in the Codex Plugin Directory.
