---
name: attos
description: Set up, customize, migrate, and operate Attos (https://attos.sh) billing, metering, and entitlements via MCP or the attos CLI using curated templates, simulation, one-shot workspace bootstrap, and shadow parity validation.
---

# Attos Agent Playbook

Use this skill when onboarding a product onto **Attos** ([https://attos.sh](https://attos.sh), docs at [https://docs.attos.sh](https://docs.attos.sh) with `llms.txt`, `openapi/v1.yaml`, and `.md` mirrors, operated by **Discrete Instruments LLC**, `support@attos.sh`), migrating from Stripe or any existing billing/entitlement setup, or managing customers, entities, balances, and subscriptions on behalf of a user.

## 1. Connect via MCP

### Hosted Streamable HTTP (`POST /mcp` & `POST /mcp/chat`)
- Point coding agents at `<gateway_url>/mcp` (all 64 annotated tools; `https://api.attos.sh/mcp` is published in the Official MCP Registry as `sh.attos/mcp`) or chat connectors at `<gateway_url>/mcp/chat` (curated 18-tool non-destructive OAuth-first profile, including `list_settlement_providers` and `export_erp_journal`), or run `attos init --agent-rules` to drop `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/attos.mdc`, `.windsurf/rules/attos.md`, `.clinerules/attos.md`, and `.roo/rules/attos.md` into a project.
- Unauthenticated `/mcp` connections can read all resources/prompts, run offline validation/simulation/templates, provision a sandbox (`provision_sandbox`), claim ownership (`start_claim`, `complete_claim`), and run one-shot `bootstrap_workspace` (which auto-provisions an isolated `sk_test_*` sandbox when `apply: true`). Unauthenticated `/mcp/chat` requests return `401` with `WWW-Authenticate` RFC 9728 metadata to initiate OAuth 2.1 + PKCE (`/.well-known/oauth-authorization-server`).
- Tenant-scoped operations authenticate with `Authorization: Bearer <api_key_or_oauth_token>`. Never pass `gateway_url`, `api_key`, or `admin_token` as tool arguments on hosted `/mcp` or `/mcp/chat` — those fields are rejected.

### Local Stdio (`attos mcp`)
```json
{
  "mcpServers": {
    "attos": {
      "command": "attos",
      "args": ["mcp", "--gateway-url", "https://api.attos.sh"]
    }
  }
}
```
Pass a sandbox key via the server’s `ATTOS_API_KEY` environment variable only when connecting to an existing sandbox. Install or upgrade the CLI on macOS/Linux via `brew install attos-sh/tap/attos` / `brew update && brew upgrade attos`, and run `attos doctor --gateway-url https://api.attos.sh` to verify connectivity without exposing secrets.

## 2. Set up billing for a new product

If a teammate already used [Billing setup](https://attos.sh/app/setup), connect to that sandbox. Read `get_catalog` and `get_customer`, verify the IDs in their prompt and go directly to integration. The dashboard creates one plan with its dependencies and a test customer. Bootstrapping a full template again could change their catalog.

### Pick a business model

Start with what customers pay for, when their allowance resets and what happens when they run out. Use the MCP `design-pricing` prompt with `business_model` and `language`, then `list_templates` or `attos templates list`. Choose the closest of 18 catalogs (10 core + 8 consumer app recipes under `category: "consumer"`) and explain the fit.

| If customers pay for… | Start with | Check |
| --- | --- | --- |
| GPU rental by time | `gpu-rental` | GPU count × elapsed hours, monthly allowance and rounding of extra hours |
| A free product with paid upgrades | `saas-freemium` | Feature flags, API quota and a trial reverting to free |
| A team subscription | `b2b-seats-pooled` | Prepaid seats, audit logs and shared workspace credits |
| API requests in volume | `usage-tiered-api` | Graduated rates per 1,000 requests and a cap on overage |
| Images or LLM tokens | `ai-credits-llm` | Model rates, dimensions, multipliers and credit packs |
| Storage plus compute | `hybrid-enterprise` | Monthly commitment, prepaid capacity and compute overage |
| A prepaid budget | `payg-wallet` | Expiring grants and a hard stop at zero |
| Resolved support tickets | `ai-support-outcomes` | Resolution tiers and which outcomes qualify |
| Multi-step agent jobs | `ai-agent-escrow-outcomes` | Reserve before work, release on failure or timeout |
| Seats plus qualified deals | `hybrid-outcome-value` | Shared seats and outcome fees by deal size |
| AI meal photo scans | `calorie-tracker` | Daily scan limits, free/Pro/annual tiers and boolean perks |
| AI video rendering credits | `ai-video` | Resolution credit costs created before `video_credits`, reserve/confirm/release holds |
| Video editor captions & exports | `video-editor` | Monthly caption minutes and 4K/watermark export flags |
| Focus & screen-time sessions | `screen-time` | Daily focus session limits and device-side enforcement |
| Weekly AI photo edits | `photo-editor` | Weekly billing interval, edit limits and HD download flags |
| Voice tutor conversation minutes | `language-learning` | Monthly speaking minutes and offline lesson flags |
| Guided fitness coaching | `fitness-coaching` | Monthly coaching sessions and adaptive plan flags |
| AI companion messages | `ai-companion` | Daily message limits, voice, memory and model flags |

Use `trial_days: 0` to omit trials on generated plans; consumer recipe demo attachments still receive a 7-day cardless expire trial so sandboxes stay safe without payment methods. Use `list_display_names` / `set_display_name` (`POST /v1/display_names.{list,set}`) for optional workspace labels without changing canonical IDs.

### Simulate, review and apply

1. Inspect `get_template` with a `template_id`. Keep `include_models` off. Illustrative model rates exist only for the AI and outcome catalogs, and publishing them requires a separate admin-authorized CLI push.
2. Dry-run `bootstrap_workspace` with `{"template_id":"gpu-rental","seed_demo":true,"language":"typescript","apply":false}` or substitute the chosen template. For the CLI, run `attos onboard --template gpu-rental --seed-demo`. Show the user the assumptions, per-customer bill, estimated revenue and planned changes. Treat costs as unknown unless supplied.
3. For a different rate or allowance, edit the returned catalog and its scenario assertions. Run `simulate_scenario` with `config` and `scenario`. Preview `bootstrap_workspace` with these objects, the bundle’s `demo_manifest` as `manifest`, and `apply: false`. Omit `template_id`. For template overrides, `plan_base_prices` and `trial_days` skip the bundled simulation unless you provide a matching scenario.
4. Verify `ok`, `simulation.passed`, `push_calls` and `import_calls`. Confirm the user authorized these changes in the intended environment. Repeat the reviewed request with `apply: true` on the full MCP endpoint. With no credentials, the default provisions a new sandbox. **A configured key or OAuth token targets its own workspace and environment.**
5. Check `ok`, `push_receipt` and any `import_receipt`. If a batch stops partway, inspect the receipt and resume that batch in the same workspace. When provisioned, save `sandbox.api_key` and `sandbox.claim_token` privately. Use `start_claim` with the owner's email and claim token, then complete ownership at [Claim sandbox](https://attos.sh/app/claim).

### Verify a GPU rental

For one paying customer using 14.5 GPU-hours, subtract the 10 included hours and round 4.5 extra hours up to 5. At $2.50 each, `simulation.captured_invoices` shows $12.50 of arrears. Add the $49 monthly fee once for $61.50 per customer or $1,230 for 20 identical paying customers before costs. The scenario also checks that the allowance resets.

With the sandbox key, verify plan `gpu_rental` and customer `cust_demo_gpu` (seven-day cardless trial, then expiry). Check one `gpu_hours` unit with `check_balance`. Match `properties` and `overage_behavior` to the usage write. Use `"allow_plan_overage"` when the plan permits extra usage.

Set `ATTOS_GATEWAY_URL` and `ATTOS_API_KEY` on the server. The seeded TypeScript `sdk_quickstart` only checks access by default. To record one completed GPU-hour, pass a unique job ID as the first script argument. Reuse it only for retries. For concurrent or uncertain work, reserve and finalize once per job and skip separate tracking. Verify a single event with `list_ledger`, then use `query_usage` and, when costs are available, `query_margin`. See the [full MCP walkthrough](https://docs.attos.sh/agents/mcp-setup.md).

### Hand the tested plan to the owner

1. Report the workspace, plan ID, version, rates and test result. Keep keys, claim tokens and customer records out of the handoff. Skip any repeat bootstrap or demo import in Live.
2. A signed-in owner or admin can choose **Review in Live** from Billing setup or the [Sandbox catalog](https://attos.sh/app/catalog) in the same workspace. Claim an agent sandbox first and clear dashboard API key overrides. Verify the latest recurring version, connect Stripe if needed and let the human choose **Publish to Live**.
3. Only the plan and required features carry over. A plan-level trial stays in place. Demo subscriptions and trials, usage, default enrollment and Stripe IDs stay behind. Publication alone creates no charges.
4. Once authorized for Live, verify the published version with `get_catalog` using a separately configured Live connection. Store the app’s Live key on the production server. Use real customer IDs and [adopt existing Stripe subscriptions](https://docs.attos.sh/guides/stripe-integration.md) to avoid duplicate charges. [Plan & billing](https://attos.sh/app/billing) manages what your workspace pays Attos.

## 3. Universal Migration Workflow (Any Existing Setup)

[Connect directly](https://attos.sh/app/setup?migrate=1) to Orb, Metronome, Lago, Stigg, OpenMeter, Autumn or m3ter. Start with pricing in Sandbox. Use a temporary read-only credential where available. For [local agents](https://docs.attos.sh/guides/migration-and-shadow-parity/#local-agent), download [attos-migrate.mjs](https://attos.sh/attos-migrate.mjs) and run `node attos-migrate.mjs sources` (Node 22+). Supply credentials only via environment variables. Run `node attos-migrate.mjs mcp` for local `list_migration_sources` and `preview_migration`. The optional `--allow-apply sandbox` enables `apply_migration` for a reviewed digest and workspace. Ask before reading customers or writing. Verify saved records and reconcile credits before cutover. Require a fresh preview and separate authorization for Live.

Workspace owners and admins can [preview a connected Stripe account](https://attos.sh/app/setup?migrate=1&from=stripe). The dashboard calls `POST /v1/org.stripe.migration.preview` with a signed-in session. Start with pricing in Sandbox, verify a cardless trial and review selected plans in Live. Customers and subscriptions require a separate opt-in. Reconcile credit balances separately. This is a human dashboard operation. Keep MCP export compilation offline and never request provider credentials in chat.

Whether the user currently runs Stripe, SQL tables, CSV/JSONL exports, hardcoded `if user.plan == ...` checks, or another billing provider (Paddle, Chargebee, Lago, Orb, etc.):
1. **Discover**: inspect existing plan gates, metering points, database schemas, CSV/JSONL customer exports (`compile_csv_import` / `attos migrate from-csv`), Stripe Billing v2 exports (`compile_stripe_export` / `attos migrate from-stripe --customer-id-meta <key> --out-scenario scenario.json`), or competitor exports (`compile_competitor_export` / `attos migrate from-{orb,metronome,lago,stigg,openmeter,autumn,m3ter}`). Summarize any ambiguities (reset schedules, pooled vs per-seat balances, overage caps, trial rules) before writing.
2. **Compile canonical artifacts**: build `CatalogConfig` (see `attos://contract/catalog-schema`), `ImportManifest` (see `attos://contract/manifest-schema`), and a `ScenarioSpec` exercising each tier, reset, overage, and trial transition.
3. **Verify & backtest offline**: run `validate_catalog`, `validate_manifest` (cross-checked against `catalog`), `simulate_scenario`, or `attos simulate --trace trace.jsonl --candidate current=catalog.json --candidate next=next.json` / `backtest_pricing` (`POST /v1/analytics.backtest`) to compare candidate catalogs across gross margin and p50/p95/max customer bill impact.
4. **Integrate outcome/reservation middleware & financial intelligence**: wrap billable agent tasks with SDK `withReservation` / `runOutcome` (or Python `@track_outcome` / `reservation`), upsert unit provider costs via `upsert_analytics_rates` (`POST /v1/analytics.rates.upsert`), and monitor unit margins + credit exhaustion runway via `query_margin` / `query_runway` (or `/app/intelligence`).
5. **Dry-run & apply safely**:
   - Inspect live catalog state with `get_catalog` (`POST /v1/catalog.get`) and run `push_catalog` (`apply: false` computes an incremental remote diff when authenticated, then `apply: true`) and `import_manifest` (`apply: false` then `true`, which always validates manifest structure and cross-checks `catalog` when supplied).
   - For Stripe-backed catalogs, connect your org's Stripe account via `/app/stripe` (`POST /v1/org.stripe.connect` or Stripe Connect OAuth), optionally run `attos stripe sync [--apply]` to create/link `stripe_product_id` / `stripe_price_id` (supporting 0/2/3-decimal currencies) and `attos stripe doctor --webhook-url <webhook_base>/webhooks/stripe [--apply-webhook]` (or per-tenant `/webhooks/stripe/<org_idx>/<env>`) to verify Stripe mode alignment and webhooks without exposing secret values. For self-serve Attos platform subscription management, use `/app/billing` (`POST /v1/platform.billing.{status,checkout_session,portal_session}`).
   - For credit lines, invoicing, multi-rail settlement, dynamic routing, shadow dry-run savings, and ERP exports, use `preview_change_plan`, `settle_invoice`, `get_trust_tiers`, and `get_receivables` (credit controls, open invoice settlement, trust-tier auto-graduation, and live receivables), plus `list_settlement_providers`, `configure_settlement_provider` (`adyen`, `whop`, `checkout_com`, `braintree`, `airwallex`, `usdc_x402`, `invoice_bank`, `showback`), `set_settlement_settings`, `set_customer_billing_profile`, `export_erp_journal`, `get_routing_policy`, `set_routing_policy` (supports `shadow_mode` and `shadow_providers`), `simulate_routing` (supports `include_shadow_providers`), and `analytics_routing_savings` (returns isolated `shadow_summary`).
   - For zero-rewrite event mirroring or cutover, send existing Metronome, Orb, Stripe Billing v2, or Lago payloads to `POST /compat/{metronome/v1/ingest,orb/v1/events,stripe/v1/billing/meter_events,lago/api/v1/events}` (optional `X-Attos-Value-Property` header) or use `@attos-sh/sdk/compat` / `attos.compat`. Pair `evaluate_parity` (or `attos parity --invoices --routing-savings --out-proof`) with `analytics_routing_savings` to generate a combined `cutover_proof` receipt.
   - For portable cross-PSP card routing and failover without customer re-carding, configure a BYO PCI vault (`basis_theory`, `evervault`, or `vgs`) via `POST /v1/org.vault.{list,connect,disconnect}` and register opaque vault/network tokens via `POST /v1/customers.vault_instruments.{upsert,list}` (raw PAN, CVV, and bank account fields are rejected).
   - For enterprise contracts, use `create_commit` / `cancel_commit` / `list_commits` (`POST /v1/contracts.commits.{create,cancel,list}`) for prepaid multi-tranche drawdown schedules (burn-down `priority`, rollover, shortfall true-ups), `set_customer_rate_card` / `get_customer_rate_card` (`POST /v1/customers.rate_card.{set,get}`) for negotiated per-customer rates, discounts, dimensional/markup/overage overrides, and time windows, and direct `dimensions` / `multipliers` on `metered` features.
   - If a large batch stops partway, read `failed_index` / `resume_from` in the `SyncReceipt` and resume via `from_index` / `--from-index` (attachments and grants carry deterministic idempotency keys).
   - **Live-safe subscription adoption (`mode: "adopt"`)**: import pre-existing active or trialing external subscriptions with `mode: "adopt"` (or `stripe_subscription_id` / `anchor_ts_ms` / `period_end_ms` / positive `trial_end_ms` / `trial_on_end` / `externally_billed` / `usage_adjustments`), which routes through `POST /v1/billing.adopt` to preserve Stripe IDs, period/trial clocks, and mid-cycle usage without creating duplicate Stripe subscriptions. Raw `mode: "immediate"` on `POST /v1/billing.attach` without adoption metadata remains restricted to `$0` or cardless-trial plans; never import already-billed Stripe subscriptions with `mode: "requires_billing_confirmation"`. Use `create_checkout_session` and `create_portal_session` (or SDK `createCheckoutSession` / `createPortalSession`) for self-serve Stripe Checkout / Billing Portal links.
   - **AI/MCP middlewares, customer portal sessions, outbound alerts, PDF invoices & adjustments**: use `@attos-sh/sdk/ai` (`attosVercelAiMiddleware`, `wrapMcpTool`) or Python `meter_llm_call` / `metered_agent_step` for 3-line atomic-hold metering; mint short-lived customer-scoped read tokens via `POST /v1/customers.session_token` for browser UI components (`POST /v1/customers.session.get`, `GET /v1/stream?token=cses_...`, `@attos-sh/sdk/embed`); configure signed outbound webhooks or Slack alerts via `/v1/org.webhooks.{list,create,delete,deliveries}`; download branded invoice PDFs via `GET /v1/invoices.pdf?invoice_id=...`; and issue audited credit memos/refunds via `/v1/billing.adjustments.{create,list}`.
6. **Shadow parity & cutover (zero-risk 1–30 day shadow rollout)**: integrate the matching SDK (`npm install @attos-sh/sdk`, `pip install attos-sdk`, `go get github.com/attos-sh/attos-go`, or `cargo add attos-sdk`) with `ShadowParityClient` / `MigrationShadowBridge` (2-phase `shadow` / `cutover` with optional rollback telemetry) alongside your existing billing provider, record `ParityTraceRecord` JSONL, and require `100.00%` via `evaluate_parity` / `attos parity` before flipping live enforcement to Attos `client.check()`.

## 4. Non-Negotiable Invariants

- **Exact decimal quanta**: represent money and quantities as exact base-10 decimal strings scaled by `10^9` (never IEEE-754 floats).
- **Dry-run default**: `push_catalog`, `import_manifest`, `bootstrap_workspace`, `attos push`, `attos import`, and `attos onboard` never mutate remote state unless `apply: true` / `--apply` is explicitly passed.
- **Tri-state `free_trial`**: omitted inherits the plan default, `null` suppresses trial, object overrides.
- **Read-only balance checks**: MCP `check_balance` forces `send_event: false`; use `track_usage` / `track_tokens` or `reserve_balance` / `finalize_balance` to debit balances.
- **Regional leased writes**: `POST /v1/balances.track` with `consistency: "leased"` (or `lease: true`) returns `event_seq: 0, lease_pending: true`; SDK `min_seq` tracking ignores `event_seq == 0` so subsequent `check()` calls do not stall waiting on replication.
- **Zero-DB regional edge mode**: When deployed as a zero-DB regional edge endpoint, gateways hold no Stripe or database credentials and fail closed (`503`) on control-plane, Stripe, and analytics routes.
- **Enterprise contracts & drop-in compatibility**: 110 OpenAPI routes include prepaid multi-tranche commit schedules (`POST /v1/contracts.commits.{create,cancel,list}`), grant/plan-item burn-down `priority` (`0` = default `100`, lower burns first), per-customer rate cards (`POST /v1/customers.rate_card.{set,get}`), direct `metered` feature `dimensions`/`multipliers`, BYO PCI vaults (`basis_theory`, `evervault`, `vgs`), 9 settlement rails (`stripe`, `adyen`, `whop`, `checkout_com`, `braintree`, `airwallex`, `usdc_x402`, `invoice_bank`, `showback`), shadow dry-run routing, and `/compat/*` drop-in event ingest.
- **Multiplexed WebSocket RPC (`wsRpc` / `ws_rpc` / `WSRPC`)**: When enabled (`cacheEnabled && hasApiKey`), backend SDKs route tenant RPC calls over `GET /v1/stream` (`request` / `response`), falling back to HTTP before wire send, on `429 ws_in_flight_limit`, or on per-call `apiKey` overrides, and failing closed on mid-flight disconnects for un-keyed mutations (only retrying over HTTP for read-only calls or writes carrying a non-empty `idempotencyKey`).
