---
name: d9-scaffold
description: Bootstrap a Digit9 PaaS partner integration from the bundled Java/Spring or Node.js/TypeScript starter. Use only when the user explicitly asks to scaffold, initialize, or create a new Digit9 integration project.
---

# Scaffold a Digit9 PaaS Integration

Create a partner project from the plugin's canonical templates and leave it ready for sandbox authentication.

## 1. Protect existing work

Inspect the current directory before writing. If it already contains a substantial project, ask whether to use `./d9-integration/`; default to that subdirectory. Merge existing `.env`, `.env.example`, and `.gitignore` files instead of replacing them.

## 2. Collect project choices

Ask for:

1. Language: Java/Spring Boot 3 (Maven) or Node.js/TypeScript (ESM + Express).
2. Service type: C2C or B2B.
3. Default corridor: `AE→IN BANK`, `AE→PK BANK`, `AE→BD BANK`, `AE→PH CASHPICKUP`, `AE→LK BANK`, or `AE→NP BANK`.

## 3. Handle sandbox configuration safely

Required variables are `D9_CLIENT_ID`, `D9_CLIENT_SECRET`, `D9_USERNAME`, `D9_PASSWORD`, `D9_SENDER`, `D9_COMPANY`, and `D9_BRANCH`. `D9_WEBHOOK_SECRET` is optional. The bundled MCP supplies the sandbox base URL and `D9_CHANNEL=Direct`.

- Never print tokens or secret values.
- Write local values to `.env`, keep `.env` ignored, and create an empty `.env.example`.
- Do not create a project `.mcp.json`: Codex loads `digit9-sandbox` from the installed plugin.
- The MCP server receives credentials from the environment inherited when Codex starts. If the variables were not already exported, explain that the partner must export them and start a new Codex thread before authentication can pass.

## 4. Render the starter

The plugin root is two levels above this skill directory.

- Copy `templates/java-spring/` for Java.
- Copy `templates/node-ts/` for Node.js.
- Replace `{{PROJECT_NAME}}`, `{{LANGUAGE}}`, `{{SERVICE_TYPE}}`, and `{{DEFAULT_CORRIDOR}}` in copied files.
- Render `AGENTS.md.template` into the project root as `AGENTS.md` with the same substitutions.

Preserve UTF-8 without a byte-order mark. Do not modify files outside the selected target directory.

## 5. Verify

Confirm the expected source tree, `.env.example`, `.gitignore`, and `AGENTS.md` exist. If the required variables were inherited by Codex, call `d9_get_token` and then `d9_get_banks` with `country="IN"` and `mode="BANK"`. Otherwise report authentication as pending restart, not as a successful check.

For Java, note missing Java or Maven but leave the scaffold intact. For Node.js, note missing Node.js rather than installing it without permission.

## 6. Report

List the files created, the selected language/service/corridor, authentication status, and the next action. Recommend `$d9-test` only after `$d9-auth-check` succeeds. Remind the partner never to commit `D9_CLIENT_SECRET`, `D9_PASSWORD`, or `D9_WEBHOOK_SECRET`.
