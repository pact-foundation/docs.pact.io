---
title: Pact Open Source Update - Dec 2026
author: Yousaf Nabi
authorURL: https://twitter.com/you54f
tags: [pact, oss, community, pactflow]
keywords: [pact, oss, community, pactflow]
date: 2026-12-08
draft: false
hide_table_of_contents: false
---

# Pact Open Source Update - December 2026

👋 Hello folks, and welcome to the last update of 2026. It's been a busy autumn, with a few things I've been waiting a long time to write about: Pact-Net now has plugin support, the Pact CLI and Broker CLI have both reached 1.0, and Ron has put forward an RFC that asks what Pact would look like if we designed it from scratch today.

Let's get into it.

## Pact MkII - we want your eyes on this one 👀

If you only read one section of this post, make it this one.

Ron ([rholshausen](https://github.com/rholshausen)) has opened an RFC on the roadmap repo: **[Pact MkII - a ground-up redesign of the Pact framework](https://github.com/pact-foundation/roadmap/pull/146)**. It's a thought experiment made concrete: if we were starting Pact today, with everything we've learned over the last decade, what would we keep, what would we change and what would we throw away?

It's built around five pillars:

1. **One core, thin SDKs** - a single reference engine behind a coarse-grained, versioned protocol (WASM component, subprocess, or a minimal C ABI), replacing today's arrangement of pact-jvm and pact-reference moving in lock-step, and the fine-grained C FFI that every language wraps.
2. **Declarative interactions, compiled plans** - DSLs produce declarative interaction specs, which the engine compiles into matching plans you can inspect (`pact explain`). This builds on the V2 matching engine work that's been landing in the Rust core and JVM this year.
3. **Everything is a component** - transports, content handlers, matchers, generators and hooks all implement the same interfaces, including the built-in ones. Plugins stop being a bolt-on.
4. **Shapes with honest optionality** - `optional`, `oneOf`, `anyOf` and cardinality, made safe by variant testing (every declared variation is actually exercised and replayed), plus provider-published shapes with a subsumption check to catch response variance the consumer never declared.
5. **Scriptable lifecycle** - named hook points (auth injection, state setup, message production), with declarative config first and scripts as the escape hatch.

What stays: the consumer-driven workflow, the pact file as the artifact, and the Broker / `can-i-deploy` workflow. v1-v4 pact files would remain verifiable, and a `pact upgrade` tool is proposed. Deterministic verification remains the foundation, and AI assistance is strictly optional.

This isn't just a document either. Ron has built a prototype, **[Pact Janus](https://github.com/rholshausen/pact-janus)**, to test the pillars against real code: one Rust engine, TypeScript and JVM SDKs, a CLI and several embeddings. The RFC has already been revised once based on what the prototype turned up (spoiler: the first draft was still too HTTP-centric). If you want the short version, start with the plain-language write-up: **[Pact Janus: what we built, and what we learned](https://github.com/rholshausen/pact-janus/blob/main/Documentation/prototype/prototype-report.md)**.

Backwards compatibility was deliberately not a constraint for the exercise, which is exactly why we need your input. The RFC lists the open questions where community feedback would help most:

- naming and versioning
- the day-one scope of the component model
- defaults for variant sampling
- policy for the subsumption check

Whether you maintain a Pact implementation, write plugins, or just run `can-i-deploy` in CI every day, please [have a read and leave a comment on the PR](https://github.com/pact-foundation/roadmap/pull/146). Shaping it now is much easier than changing it later.

## Pact OSS Updates

### Pact-Net

Back in September I had to tell you the .NET plugin work was still waiting on review. I'm delighted to say that's changed: **[Pact-Net 5.1.0](https://github.com/pact-foundation/pact-net/releases/tag/5.1.0) is out, and it supports plugins** 🎉

5.1.0 adds synchronous messaging, both natively and through Pact plugins. That means you can now write gRPC contract tests in .NET using the [pact-protobuf-plugin](https://github.com/pact-foundation/pact-protobuf-plugin) and the new `PactNet.Extensions.Grpc` wrapper. See the [pact-net-extensions README](https://github.com/pact-foundation/pact-net-extensions#pactnetextensionsgrpc) for usage.

Alongside that, 5.1.0 brings:

- consumer-side support for synchronous (request/response) messages
- AsyncAPI reference support for message pacts
- an array contains matcher
- a verifier option to configure whether "no pacts found" is an error
- message-only provider verification
- an upgrade to libpact_ffi 0.5.13

What I love about this release is how many people it took. It's built on contributions from [Max Lancaster](https://github.com/max-lancaster) (synchronous plugin interactions), [Fabio Rodrigues](https://github.com/fabio-andre-rodrigues) (sync messages, plus the FFI functions in the Rust core that made it possible), [mr-roman-vivint](https://github.com/mr-roman-vivint) (AsyncAPI references), [levanoz](https://github.com/levanoz), [MaxCampman](https://github.com/MaxCampman), [indranilmaitihyland](https://github.com/indranilmaitihyland) and [JP-Ellis](https://github.com/JP-Ellis). Several of those PRs had been open for a while, so thank you all for your patience as well as your code. 🧡

#### Pact-Net - Slack

Chat with us in: [#pact-net](https://pact-foundation.slack.com/archives/C9UTHV2AD)

### Pact-JS

No new Pact-JS release since v17.0.1, but there's plenty queued up on `master`:

- fixes to the verifier proxy so `application/x-www-form-urlencoded` bodies and string bodies set by a `requestFilter` are forwarded correctly
- new docs explaining the request filter proxy middleware
- a rewrite of the docs following the [Diátaxis](https://diataxis.fr/) framework ([#2045](https://github.com/pact-foundation/pact-js/pull/2045))
- a run of PRs replacing `ramda`, `lodash` and `js-base64` with native APIs, trimming the dependency tree

Keep an eye on the [changelog](https://github.com/pact-foundation/pact-js/blob/master/CHANGELOG.md) for the next release.

#### Pact-JS - Slack

Chat with us in: [#pact-js](https://pact-foundation.slack.com/archives/C9VBGLUM9)

### Pact-JVM

Two bugfix releases this cycle, both with a long list of community contributors.

[4.7.6](https://github.com/pact-foundation/pact-jvm/releases/tag/4_7_6):

- `eachValue` matchers now apply the rules nested under them, in both engines
- ClassGraph replaced with reflection to find `@PactVerifyProvider` methods
- custom header values are no longer split on commas when reading pact files
- plugin metadata is merged correctly when combining pacts from multiple `@Pact` methods
- thread-safe accumulation of provider verification results
- compatibility with tika-core 4.x
- Spring 7 default value resolution
- CI now runs on the LTS JDKs and the latest JDK

[4.7.7](https://github.com/pact-foundation/pact-jvm/releases/tag/4_7_7):

- the pending flag is passed through when verifying via a plugin
- header matchers apply to the whole value when a multi-value header is split
- JSON bodies without a charset are read and written as UTF-8
- `minArrayLike` / `minMaxArrayLike` generate the minimum number of examples

Thanks to Dmitrijs Munda, [fedossayenko](https://github.com/fedossayenko), [Obrams](https://github.com/Obrams), [austek](https://github.com/austek), [nick-m-b](https://github.com/nick-m-b), [arimu1](https://github.com/arimu1), Joost van Wollingen, Stephen Arnold, [yyyyyph](https://github.com/yyyyyph) and Vinícius Ribeiro, alongside Ron as ever.

#### Pact-JVM - Slack

Chat with us in: #pact-jvm on [Slack](https://slack.pact.io/)

### Pact-Python

**Pact-Python 4 is here.** [4.0.0](https://github.com/pact-foundation/pact-python/releases/tag/pact-python%2F4.0.0) removes the `pact.v2` compatibility module, the `compat-v2` extra and the `pact-verifier` console script, and requires Python 3.11 or newer. If you're still on the v2 API, see [MIGRATION.md](https://github.com/pact-foundation/pact-python/blob/main/MIGRATION.md) or pin `pact-python<4`.

[4.1.0](https://github.com/pact-foundation/pact-python/releases/tag/pact-python%2F4.1.0) replaces `yarl.URL` with a lightweight `str`-based URL type, which drops `yarl` as a dependency. Note that this is breaking if you pass `yarl.URL`s to the verifier; it was meant to ship in 4.0.0. It also makes Pact imports lazy, for faster startup.

[4.2.0](https://github.com/pact-foundation/pact-python/releases/tag/pact-python%2F4.2.0) is all about logs:

- Pact library and plugin logs are routed through Python's standard `logging` module
- the test run ID is scoped to each pytest test, with a unittest mixin too
- the FFI is only loaded when Pact is actually used
- the FFI package ships `abi3t` wheels for free-threaded Python

There's a [blog post on Pact logs in test output](https://pact-foundation.github.io/pact-python/blog/) if you want the details. This builds on the log callback JP added to the Rust FFI in 0.5.9, so other languages can pick it up too.

Great work as always from [JP-Ellis](https://github.com/JP-Ellis), with contributions from [kaos](https://github.com/kaos) and [Endika](https://github.com/Endika) in 3.4.1.

#### Pact-Python - Slack

Chat to us in: [#pact-python](https://pact-foundation.slack.com/archives/C9VECUP6E)

### Pact-PHP

Two releases from [Tien](https://github.com/tienvx). [10.3.0](https://github.com/pact-foundation/pact-php/releases/tag/10.3.0) adds a "no pacts is error" verification option to the 10.x line. [11.0.0-alpha3](https://github.com/pact-foundation/pact-php/releases/tag/11.0.0-alpha3) brings the same option to V11, upgrades the FFI to 0.5.4, tidies up a lot of PHPStan type errors, and adds Windows troubleshooting docs. Welcome to [@hidingmyname](https://github.com/hidingmyname) on their first contribution.

#### Pact-PHP - Slack

Chat to us in: [#pact-php](https://pact-foundation.slack.com/archives/C9W94PXPY)

### Pact-Go

Three releases, with a focus on robustness:

- [v2.8.0](https://github.com/pact-foundation/pact-go/releases/tag/v2.8.0) bumps pact-ffi to 0.5.8, handles error returns properly, and waits for plugin transports to be ready before returning their port.
- [v2.9.0](https://github.com/pact-foundation/pact-go/releases/tag/v2.9.0) adds the **Pact compatibility suite** with a ratchet baseline, and fixes several things:
  - multi-value headers keep every value
  - pacts that fail to load are treated as a failure to run, not a mismatch
  - verifier C strings and message iterators are freed properly
  - the full linter set (including gosec) is enabled
- [v2.9.1](https://github.com/pact-foundation/pact-go/releases/tag/v2.9.1) fixes `StructMatcher.GetValue`, stops cgo searching `/tmp` for the FFI library, and modernises the reverse proxy.

#### Pact-Go - Slack

Chat with us in: [#pact-go](https://pact-foundation.slack.com/archives/C9UTHTFFB)

### Pact-Ruby

The v2 line has kept moving. [v2.1.0](https://github.com/pact-foundation/pact-ruby/releases/tag/v2.1.0) adds interaction references, [v2.1.1](https://github.com/pact-foundation/pact-ruby/releases/tag/v2.1.1) attaches them to the interaction rather than the pact, and [v2.1.2](https://github.com/pact-foundation/pact-ruby/releases/tag/v2.1.2) supports plugin message contents without a transport and removes the old `pact` bin that's no longer packaged in v2.

#### Pact-Ruby - Slack

Chat to us in: [#pact-ruby](https://pact-foundation.slack.com/archives/C9VHVEDE1)

### Pact-Reference (Rust core)

A big few months for the core. Highlights:

- **New FFI functions for synchronous messages** - `pactffi_sync_message_generate_contents` and `pactffi_sync_message_match_response_contents` ([Fabio Rodrigues](https://github.com/fabio-andre-rodrigues)), which power the new sync message support in Pact-Net.
- **A log callback for host-language logging** ([libpact_ffi 0.5.9](https://github.com/pact-foundation/pact-reference/releases/tag/libpact_ffi-v0.5.9), JP-Ellis), forwarding core and plugin log events to the calling language. This is what Pact-Python 4.2 uses.
- **Repeated header matching overhaul** in [pact_matching 2.2.0](https://github.com/pact-foundation/pact-reference/releases/tag/pact_matching-v2.2.0). Headers are split and compared using each header's own grammar (including `Link` and `Via`), consistently across both matching engines.
- `eachValue` matchers now apply their nested rules.
- Body generators are applied shallowest-path-first ([Tien](https://github.com/tienvx)), and generators now apply to form-urlencoded request bodies (ChangkeunJ).
- [pact_verifier 1.5.0](https://github.com/pact-foundation/pact-reference/releases/tag/pact_verifier-v1.5.0) includes pact and mismatch details in interaction results. [1.6.0](https://github.com/pact-foundation/pact-reference/releases/tag/pact_verifier-v1.6.0) lets you set provider state change retries with `PACT_PROVIDER_STATE_CHANGE_RETRIES`.

On the release side, the FFI is now published as `pact_ffi-vX.Y.Z` releases built with cargo-dist. The old `libpact_ffi-vX.Y.Z` release names and asset names will keep being published until **30 June 2027**, so if you download the FFI directly in your own tooling, now's a good time to switch.

Welcome to [@w3lld1](https://github.com/w3lld1) and [@fabio-andre-rodrigues](https://github.com/fabio-andre-rodrigues), who made their first contributions.

#### Pact-Reference - Slack

Chat with us in: [#pact-rust](https://pact-foundation.slack.com/archives/CA2S7E6KC)

### Pact Plugins

The Rust plugin driver reached [1.2.7](https://github.com/pact-foundation/pact-plugins/releases/tag/pact-rust-driver-v1.2.7). It validates plugin manifest paths to prevent directory traversal (thanks [@muhammad-hassnain](https://github.com/muhammad-hassnain)), moves to zip 9, and adds Avro plugin 0.1.4 to the repository index (thanks [austek](https://github.com/austek)). A CSV plugin 0.1.0 also landed.

### Pact Broker

Four feature releases:

- [v2.122.0](https://github.com/pact-foundation/pact_broker/releases/tag/v2.122.0) renders pact diffs as **standard unified diffs**. If you parse the diff endpoints' output, check the migration note.
- [v2.123.0](https://github.com/pact-foundation/pact_broker/releases/tag/v2.123.0) adds a **`fallbackToMainBranch` consumer version selector** option and fixes `fallbackBranch` / `fallbackTag` so they apply per consumer. It also speeds up publishing large contracts.
- [v2.124.0](https://github.com/pact-foundation/pact_broker/releases/tag/v2.124.0) adds `matrix_max_limit` to cap matrix queries, and supports an environment in a matrix selector alongside a version.
- [v2.125.0](https://github.com/pact-foundation/pact_broker/releases/tag/v2.125.0) records whether a pact has HTTP interactions and counts V4 messages correctly. It also renders the `can-i-deploy` badge grey when deployability is unknown, and keeps webhook events when an update omits them.

#### Pact-Broker - Slack

Chat to us in: [#pact-broker](https://pact-foundation.slack.com/archives/C9VPNUJR2)

### Pact CLI & Pact Broker CLI hit 1.0 🎉

Both the unified [Pact CLI](https://github.com/pact-foundation/pact-cli/releases/tag/v1.0.0) and [pact-broker-cli](https://github.com/pact-foundation/pact-broker-cli/releases/tag/v1.0.0) are now at **1.0.0**. There are no breaking changes. The major version marks a commitment to stability, following the deprecation of the Ruby-based Pact CLI. If you're still on the Ruby tools, this is your sign to move.

On the way to 1.0, pact-broker-cli 0.9.0 properly URL-encodes branch, tag, environment and other path values across every command, and keeps pact downloads inside `--download-dir`. 1.0.0 adds PactFlow commands to **name a provider contract on publish, list the provider contracts for a provider version, and delete a provider contract**. More on why below. 👇

## Swagger Contract Testing

### Multiple contract types - coming soon

Today, Bi-Directional Contract Testing assumes one provider contract per provider version. That doesn't fit providers that expose several kinds of API at once, such as a REST API described by OpenAPI alongside events described by AsyncAPI, or a gRPC service.

Support for **multiple provider contracts per provider version**, across contract types, is coming soon. The CLI groundwork has already shipped in pact-broker-cli 1.0.0: you can name provider contracts on publish, list them and delete them. Drift can also already publish provider contracts for APIs that don't use OpenAPI or AsyncAPI, including gRPC and Protobuf. Watch this space.

### openapi-pact-comparator

The open source [openapi-pact-comparator](https://github.com/pactflow/openapi-pact-comparator), the engine behind BDCT's comparisons, has had its busiest stretch since it was open sourced. It now goes well beyond OpenAPI.

- [v2.3.2](https://github.com/pactflow/openapi-pact-comparator/releases/tag/v2.3.2) ignores `minProperties` in response schemas, since a consumer may only declare some of the properties it uses.
- [v2.3.3](https://github.com/pactflow/openapi-pact-comparator/releases/tag/v2.3.3) supports **AsyncAPI 3 Multi Format Schema Objects** (`{ schemaFormat, schema }`), as generated by tools like Springwolf. Before this, wrapped schemas were treated as empty and every message silently passed. Unsupported formats now raise an explicit `unvalidatable` warning.
- [v2.4.0](https://github.com/pactflow/openapi-pact-comparator/releases/tag/v2.4.0) adds **Avro and Protobuf message payloads**. Binary payloads from the pact-avro-plugin and pact-protobuf-plugin are decoded, and Avro/Protobuf schemas in AsyncAPI documents are converted to JSON Schema on demand. Payloads are also compared structurally: the consumer's embedded schema is checked against the provider's using Protobuf field and enum numbers, or Avro writer/reader resolution. Format and type mismatches get their own error codes.
- [v2.5.0](https://github.com/pactflow/openapi-pact-comparator/releases/tag/v2.5.0) improves path matching. A path parameter that fails its schema is now reported as `request.path-parameter.incompatible`, not "unknown path". When the most specific route fails, other matching routes are tried in router precedence. If you match on the old error code string, update it.
- [v2.6.0](https://github.com/pactflow/openapi-pact-comparator/releases/tag/v2.6.0) matches V4 interaction types exactly, as `pact_models` does.

### Drift

Drift has shipped four bundles since September:

- **Apache Avro** support as a data format plugin, including inline AsyncAPI Avro schemas
- a new `drift component` command
- `--trace` on `drift-verify`, which writes a call trace with an HTML viewer
- a single-command installer for Linux and macOS, plus downloads from a configurable mirror
- Kafka support for compressed record batches (gzip, snappy, lz4, zstd) and a `capture-filter` to narrow captures by headers or payload fields
- auth-protected remote `drift.yaml` files, with credentials from PactFlow
- a versioned plugin interface (`drift:plugins@1.0.0`), with the WIT files published so you can build your own plugins

### Everything else

- **MCP server** - rebuilt on a modular architecture following the open agent plugin standard. It adds deployment tools (deployed and released versions of an app, and what's in a given environment), and every PactFlow tool now defines an output schema.
- **AI** - the pact-coverage agent can use your own code knowledge graph to find the provider operations your consumers use, and the gaps in your Pact tests.
- **UI** - a new Deployments page, and a fix for an outdated provider version showing as latest when filtering by branch.
- **Teams API** - new `/admin/teams/{uuid}/pacticipants` endpoints to add, remove or list a single application on a team.
- **BDCT** - fixes for comparisons that could be delayed by hours (blocking `can-i-deploy`) and verifications that could fail without returning a result. Publishing large contracts is faster too.

As ever, the [full release notes](https://support.smartbear.com/swagger/contract-testing/docs/en/release-notes.html) have all the detail.

## Community Events

Are you talking about Pact or contract testing at an event? Let us know and get yourself featured! Drop into Slack or open a PR on the [docs site](https://docs.pact.io/contributing).

## Community Projects

If you're building something on top of Pact, like a plugin, a helper library or an integration, I'd love to hear about it. The Pact-Net release is a good reminder of what happens when a few people each pick up a piece. Don't be shy.

## That's a wrap

Want to carry on the conversation? Sign up [here](https://slack.pact.io/) to join our Slack community, where you'll be amongst thousands of other users. It's a safe place to ask questions, and a great place to share the awesome work you're doing in the Pact ecosystem.

One last nudge: go and read the [Pact MkII RFC](https://github.com/pact-foundation/roadmap/pull/146) over the holidays and tell us what you think. 🎄

Thanks to everyone who contributed code, issues, reviews and answers on Slack this year. Have a great break, and see you in 2027!

Cheers,
Saf

**Tags:**

- [pact](https://docs.pact.io/blog/tags/pact)
- [oss](https://docs.pact.io/blog/tags/oss)
- [community](https://docs.pact.io/blog/tags/community)
- [pactflow](https://docs.pact.io/blog/tags/pactflow)
