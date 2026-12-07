# Secure Parameters Problem Statement

**Contributors:** @kurtisvg, @anubhav756  
**Last Updated:** Dec 7, 2026

## TL;DR

MCP currently has no standard way to pass parameters to a server **outside the LLM's
control**. Today, servers fall back on STDIO environment variables, HTTP query
parameters, custom headers, or bespoke extensions. None of these are discoverable,
resilient to change, portable across transports, or consistently safe for sensitive
data. MCP needs a standard mechanism for declaring, discovering, and passing out-of-band
parameters across both server-wide configuration and individual tool calls.

## Problem

This issue surfaced while discussing **Programmatic Tool Calling (PTC)**: a server may
need to expose a different set of tools—or different tool shapes—depending on whether
the host harness uses PTC or conventional conversational tool calling. The host knows
which calling mode it uses, and the model should not be responsible for selecting or
overriding it.

That is one example of a broader, generic problem in MCP: **many parameters belong to
the user or the host application, not the LLM**. We refer to these as **Secure
Parameters**—not because every value is a secret, but because every value must stay
outside the model's control (and often outside its context).

Common use cases span a spectrum from configuration to security isolation:

* **Harness and capability shaping:** Selecting PTC vs. legacy tool sets, enabling
  read-only mode, or filtering toolsets before the model sees them.
* **Environment and resource scoping:** Pointing a server at a specific database
  instance (e.g., an instance name in MCP Toolbox) or project (`project_ref` in
  Supabase) so the agent cannot wander across environments.
* **Runtime security and tenant context:** Passing a verified `customer_id`, tenant ID,
  or database role into a tool call. If these live in `inputSchema`, prompt injection
  can trick the model into changing `customer_id` and leaking another user's data.

Today, MCP exposes a single `inputSchema` populated by the model (`arguments`). Any
parameter that must stay outside the model's control falls into a protocol gap across
three key dimensions:

| Dimension     | Question                                                                                                       | Why it matters                                                                                                                                                                                                                                                                         |
| :------------ | :------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Discovery** | How does an application find out which parameters a server accepts or requires, and whether they have changed? | Without a schema, clients cannot render config UIs, validate values upfront, or detect when parameters are added, renamed, or deprecated over time.                                                                                                                                    |
| **Audience**  | Should the **end user** set the value, or the **developer / host application**?                                | Some values are user choices (e.g., picking an instance, toggling read-only mode, supplying an API key). Others are deterministic facts the application enforces (e.g., PTC harness mode, authenticated `customer_id`) that users should neither be prompted for nor allowed to spoof. |
| **Scope**     | Is this **server-wide configuration** or a **per-call (`tools/call`) parameter**?                              | Server-wide settings shape server behavior and the tools returned by `tools/list` (e.g., PTC mode, read-only, target instance). Per-call parameters supply runtime values to specific invocations (e.g., `customer_id`, tenant ID) and may change on every request in stateless MCP.   |

### Why Elicitation Is Not Good Enough

MCP
[Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
allows servers to request input from users outside the model's control, but it does not
solve this problem:

1. **Wrong audience:** Elicitation is built for interactive *end-user* input. It cannot
   distinguish between a value a human should enter and a value the *application or
   harness* must supply deterministically (e.g., PTC mode or an authenticated
   `customer_id`).
2. **Wrong timing and UX:** Elicitation is reactive and mid-request—the server pauses a
   tool call to interrupt a human. It cannot configure a server upfront before
   `tools/list`, does not work for headless or autonomous agents, and creates
   unacceptable friction if triggered repeatedly.
3. **Sensitive data and statelessness limits:** Form mode explicitly prohibits secrets
   and credentials, while URL mode requires out-of-band browser redirects and
   server-managed state. Under stateless MCP
   ([SEP-2575](https://modelcontextprotocol.io/seps/2575-stateless-mcp)), there is no
   built-in session state to safely reuse elicited values across requests.
4. **No upfront discovery and sparse adoption:** Clients only learn what a server needs
   when an elicitation request fires at runtime, and client support for elicitation
   remains low across the ecosystem.

## Examples of Workarounds Today

Because MCP lacks a standard primitive, servers and frameworks have each invented their
own out-of-band channels:

| Server / Ecosystem   | Scope               | Mechanism(s) Used Today                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| :------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **MCP Toolbox**      | Server & tool level | STDIO env vars / CLI flags for prebuilt instance configs; HTTP [URL Parameter Binding](https://mcp-toolbox.dev/documentation/configuration/tools/url_parameter_binding/) (`?project=...&instance=...`, stripped from `tools/list` and injected on `tools/call`); OIDC authenticated parameters; and a custom MCP extension (`com.google.cloud/toolbox.v1`) adding tool-level [Secure Parameters](https://mcp-toolbox.dev/documentation/configuration/tools/#secure-parameters) (`secureInputSchema` / `secureArguments`). |
| **GitHub MCP**       | Server-wide         | Parallel transport-specific mechanisms: HTTP headers (`X-MCP-Toolsets`, `X-MCP-Readonly`, `X-MCP-Lockdown`, `X-MCP-Features`), URL paths (`/x/{toolset}`, `/readonly`), query params (`?features=`), plus STDIO env vars (`GITHUB_TOOLSETS`, `GITHUB_READ_ONLY`) and CLI flags ([docs](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md)).                                                                                                                                              |
| **Supabase MCP**     | Server-wide         | HTTP query parameters (`?project_ref=...&read_only=true&features=database,docs`) paired with a documentation URL builder, plus matching SDK options (e.g., `projectScoped` to omit `project_id` from tool schemas) ([repo](https://github.com/supabase/mcp)).                                                                                                                                                                                                                                                             |
| **Agent Frameworks** | Per-call            | In-process context injection (e.g., LangChain `InjectedToolArg` / tool interceptors, Google ADK `ToolContext`, OpenAI Agents `RunContext`) that strips arguments from the LLM schema and injects them client-side before calling the MCP server.                                                                                                                                                                                                                                                                          |

## Why Current Workarounds Are Not Good Enough

* **No discovery or change visibility:** Clients cannot programmatically inspect which
  parameters a server supports, what types or enum values are valid, or whether a
  parameter was added, renamed, or deprecated. Users must read documentation, use
  bespoke web URL builders, or debug runtime failures.
* **Transport fragmentation:** STDIO servers rely on environment variables and CLI
  flags; HTTP servers split across query strings, URL paths, and custom `X-` headers.
  Generic MCP clients cannot provide a consistent experience across servers or
  transports.
* **Unsuitable for sensitive data:** HTTP query parameters and URL paths are routinely
  logged by proxies, load balancers, browser history, and telemetry pipelines, making
  them a poor fit for secrets, tokens, or sensitive identifiers.
* **No portable trust boundary:** Client-side stripping and interceptors hide fields
  from the LLM locally, but the server receives everything in `arguments` and cannot
  verify that a value came from the host rather than a prompt-injected model.
  Conversely, custom extensions (like MCP Toolbox's `secure_parameters`) enforce
  separation on the wire but only work with bespoke SDKs.
* **Static vs. dynamic mismatch:** Environment variables and connection URLs are
  effectively static. Under stateless MCP (`2026-07-28`), multi-tenant hosts need a
  clean way to send per-request or per-user parameters without maintaining separate
  server connections per user.

## Requirements for a Solution

A standard MCP solution should:

* **Keep parameters outside LLM control:** Values must be excluded from model-facing
  tool schemas (`inputSchema`) and transmitted separately so the model cannot see,
  guess, or override them (with fail-closed server validation).
* **Support programmatic discovery and evolution:** Clients must be able to discover
  available and required parameters—including types, constraints, defaults, and
  sensitivity—and detect when a server's parameter contract changes over time.
* **Distinguish audience explicitly:** Declare whether a parameter is intended for an
  **end user** (e.g., safe to collect via a host settings UI) or for the **developer /
  host application** (bound programmatically and hidden from end-user override).
* **Cover both scopes cleanly:** Support **server-wide configuration** (capable of
  shaping `tools/list` and overall server behavior, such as PTC mode or read-only
  access) as well as **per-invocation (`tools/call`) parameters** (supporting values
  that vary per request in stateless MCP).
* **Be transport-agnostic and safe for sensitive data:** Work consistently across STDIO
  and Streamable HTTP without placing sensitive values in URLs or query strings.
* **Work across generic clients without custom code:** Any conforming MCP host should be
  able to connect to any conforming server, discover its parameters, and supply them
  without server-specific SDKs or hardcoded header/URL conventions.

## Open Questions

* Should server-wide configuration and per-call secure parameters be modeled as one
  unified mechanism or two distinct primitives?
* How should runtime discovery (e.g., via `server/discover` and `tools/list`) relate to
  static install-time metadata (such as MCP Registry `server.json`)?
* How should servers signal parameter schema changes or deprecations to
  already-configured clients in a stateless protocol?
* Should non-secret capability/mode selectors (like PTC harness support) live under
  Secure Parameters, capability negotiation, or both?
* When a parameter is marked sensitive, what minimum handling guarantees should MCP
  require of hosts (e.g., secret storage, redaction in logs)?

## Related Artifacts

* [MCP Elicitation specification (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
* [SEP-2575: Make MCP Stateless](https://modelcontextprotocol.io/seps/2575-stateless-mcp)
* [PR #3221: SEP-3221 Secure Parameters Extension](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3221)
  — earlier extension draft focused on tool-level `secureInputSchema` /
  `secureArguments`
* [Issue #1596: SEP-1596 Configuration Schema for MCP Servers](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1596)
  and
  [Issue #292: Define a Standard MCP Configuration Schema](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/292)
* [MCP Toolbox: URL Parameter Binding](https://mcp-toolbox.dev/documentation/configuration/tools/url_parameter_binding/)
  and
  [Secure Parameters](https://mcp-toolbox.dev/documentation/configuration/tools/#secure-parameters)
* [GitHub MCP Server Configuration Guide](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md)
* [Supabase MCP Server](https://github.com/supabase/mcp)
