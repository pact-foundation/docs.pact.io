---
title: "Pact Janus: a deep dive, and how to try it"
author: Yousaf Nabi
authorURL: https://twitter.com/you54f
tags: [pact, oss, community, pactflow]
keywords: [pact, oss, community, pactflow, janus, mkii, contract testing]
date: 2026-12-17
draft: false
hide_table_of_contents: false
---

# Pact Janus: a deep dive, and how to try it

👋 Hello folks,

In the [December update](https://docs.pact.io/blog/2026/12/08/pact-open-source-update-dec-2026#pact-mkii---we-want-your-eyes-on-this-one-) I asked you to take a look at Pact MkII, the proposal for a redesigned Pact. This time I want to show you the working code behind it, and help you try it yourself.

It's called **Pact Janus**, and it's being built by [Ron Holshausen](https://github.com/rholshausen). You can point it at the pacts you already have, without changing a single test.

Let's get into it.

## What is Pact Janus?

**Pact MkII** is the proposal, and it's still [open for comments](https://github.com/pact-foundation/roadmap/pull/146). **Pact Janus** is an implementation of it: a new engine, a command line tool, and SDKs for **TypeScript**, the **JVM** and, as of this week, **Rust**.

Before you get too excited, some expectations:

- **It's early.** The project says itself that it isn't production software. Keep using today's Pact libraries for real work.
- **It isn't "Pact 6".** Janus is a codename. The final name and version are still up for discussion.
- **It isn't on npm, Maven Central or crates.io yet.** You install it from GitHub releases.

## The problem it solves

"Why can't I say a field is optional?" is such a common question that it has its own [FAQ entry](https://docs.pact.io/faq#why-is-there-no-support-for-specifying-optional-attributes).

The answer has always been about trust. If a contract says `nickname` might be missing, and your test only ever sees a response that includes it, nobody has checked that your code copes without it. The contract would be promising something untested.

Janus lets you say the field is optional, and then makes you prove it. It runs your test once with the field and once without. If your code breaks either way, you don't get a contract.

## See it catch a bug

You'll need Node 22.6 or newer. Create a project and install the SDK:

```bash
mkdir janus-taster && cd janus-taster
npm init -y
npm pkg set type=module
npm install --save-dev vitest
npm install --save-dev https://github.com/rholshausen/pact-janus/releases/download/typescript-sdk/v0.2.8/pact-janus-0.2.8.tgz
```

The SDK downloads the matching Janus engine the first time you use it.

Here's a small client, saved as `client.ts`. It has a bug, which you may already have spotted:

```ts
export interface User { id: number; name: string; nickname: string; roles: string[] }

export async function greeting(baseUrl: string): Promise<string> {
  const res = await fetch(`${baseUrl}/users/1`, { headers: { Accept: "application/json" } });
  const user = (await res.json()) as User;
  return `Hello ${user.nickname.toUpperCase()} (${user.roles.join(", ")})`;
}
```

And here's the test, saved as `user.test.ts`:

```ts
import { expect, it } from "vitest";
import { eachLike, integer, json, optional, string, variantCases, whenVariant } from "pact-janus";
import { useJanus } from "pact-janus/vitest";
import { greeting } from "./client.ts";

const janus = useJanus({ consumer: "web-app", provider: "users", contractDir: "contracts" });

const getUser = janus
  .interaction("a request for a user")
  .given("a user", {
    nickname: whenVariant("nickname", "present"),
    roles: variantCases("roles", { min: 1, "min+1": 2 }),
  })
  .request({ method: "GET", path: "/users/1", headers: { Accept: "application/json" } })
  .response({
    status: 200,
    body: json({
      id: integer(1),
      name: string("Saf"),
      nickname: optional(string("YOU54F")),
      roles: eachLike(string("dev")),
    }),
  });

it("greets a user", async () => {
  await janus.execute(getUser, async (mock) => {
    expect(await greeting(mock.url)).toMatch(/^Hello .+ \(dev/);
  });
}, 30_000);
```

If you've used Pact before, most of this will look familiar. The new parts are:

- **`optional(...)`** says the provider may leave `nickname` out.
- **`eachLike(...)`** says `roles` is a list with at least one item. Janus tries it with one and with two.
- **The values passed to `given(...)`** tell the provider which situation to set up. We'll come back to those.

Run it with `npx vitest run`, and it fails:

```text
VariantsFailedError: 2 of 4 variants failed for 'a request for a user':
  ✗ nickname=absent (response.body.nickname#presence=absent)
      TypeError: Cannot read properties of undefined (reading 'toUpperCase')
  ✗ nickname=absent;roles=min+1 (response.body.nickname#presence=absent;response.body.roles#cardinality=min+1)
      TypeError: Cannot read properties of undefined (reading 'toUpperCase')
```

Janus found two things that can vary, so it ran the test for all four combinations. Both without a nickname broke the client, and no contract was written.

To fix it, make the field optional in the `User` type with `nickname?: string`, and fall back to the name:

```ts
  return `Hello ${(user.nickname ?? user.name).toUpperCase()} (${user.roles.join(", ")})`;
```

Run it again and it passes. Your contract is in `contracts/web-app-users.janus.json`, and it holds all four variants.

### What if there are lots of combinations?

Four is fine, but ten optional fields would give you over a thousand. Janus runs every combination only when there are eight or fewer. Beyond that it picks a smaller set in which every *pair* of options still appears together. If that still needs more than 50 runs, it stops and tells you which fields are responsible.

You can also rule out combinations that can't happen, such as a shipped order with no shipping date. You have to give a reason, and it's recorded in the contract.

## Verify the provider

Now for the other side. Download the Janus CLI into the same folder. This is the Apple silicon build:

```bash
curl -fL -o janus https://github.com/rholshausen/pact-janus/releases/download/v0.8.4/janus-aarch64-apple-darwin
chmod +x janus
```

There are builds for Intel Macs, Linux and Windows on the [release page](https://github.com/rholshausen/pact-janus/releases/tag/v0.8.4), along with checksums.

Save this small provider as `provider.mjs`:

```js
import http from "node:http";

let user;
http.createServer(async (req, res) => {
  let body = "";
  for await (const chunk of req) body += chunk;
  res.setHeader("Content-Type", "application/json");
  if (req.url === "/_states") {
    const { params = {} } = JSON.parse(body);
    user = {
      id: 1,
      name: "Saf",
      ...(params.nickname && { nickname: "YOU54F" }),
      roles: Array(params.roles ?? 1).fill("dev"),
    };
    return res.end("{}");
  }
  res.end(JSON.stringify(user));
}).listen(8080, "127.0.0.1");
```

Start it with `node provider.mjs`, then in another terminal run:

```bash
./janus verify contracts --provider-url http://127.0.0.1:8080 --state-change-url http://127.0.0.1:8080/_states
```

```text
Verifying 1 interaction in 1 document [janus-contract/1] against users

  ok      a request for a user [base]
          given a user
  ok      a request for a user [response.body.nickname#presence=absent]
          given a user
  ok      a request for a user [response.body.roles#cardinality=min+1]
          given a user
  ok      a request for a user [response.body.nickname#presence=absent;response.body.roles#cardinality=min+1]
          given a user

VERIFIED: 4 verified, 0 failed (4 variants across 1 interaction)
```

**This is the part most likely to catch you out.** The provider has to produce each variant exactly, so your provider states need to use the values they're sent. Here, `/_states` adds a nickname only when it's asked for one. A handler that always sets up the same user would fail three of the four.

## Try it on the pacts you already have

You don't have to write anything new to try Janus. It verifies V1 to V4 pacts as they are:

```bash
./janus verify path/to/your/pacts --provider-url http://localhost:8080 --state-change-url http://localhost:8080/_states
```

Use your own provider's address and state change URL. If your verifier setup is more involved, the [verifier migration guide](https://github.com/rholshausen/pact-janus/blob/main/Documentation/verifier-migration.md) covers what's the same and what isn't.

If a result differs from your current verifier, **that's exactly what the team needs to hear about**.

### Plugins

Janus runs existing Pact plugins through a small extra program, `janus-plugin-bridge`. Download it from the same release page, rename it to `janus-plugin-bridge`, make it executable, and put it next to `janus`. Your installed plugins stay where they are.

The project tests against the CSV, Protobuf/gRPC and Matt plugins, plus a Lua example. Plugins that need to call back into Pact aren't supported yet. If you maintain a plugin, please give it a go.

### See what your tests have missed

`janus check` compares what a consumer has tested with everything a provider says it may send. The project includes a sample pact and an OpenAPI document you can try it with:

```bash
git clone https://github.com/rholshausen/pact-janus
./janus derive pact-janus/samples/order-service/openapi.yaml --provider order-service --write order-service.shape.json
./janus check pact-janus/samples/order-service/pacts/web-app-order-service.json --provider-shape order-service.shape.json
```

One of its findings:

```text
interaction 'a request for an order', response body $.status:
  provider may produce: 'PENDING' | 'SHIPPED' | 'CANCELLED'
  consumer has only tested exactly 'SHIPPED'
```

That pact could pass verification today, and the consumer could still fall over on its first cancelled order. By default these are warnings, so they won't break your build unless you ask them to.

## Moving existing tests across

To move a test over, you often only need to change the import. In JavaScript, that's:

```ts
import { Matchers, Pact } from "pact-janus/pact";
```

The same idea works for JUnit 5 on the JVM, and for `pact_consumer` in Rust. The [consumer](https://github.com/rholshausen/pact-janus/blob/main/Documentation/consumer-test-migration.md) and [provider](https://github.com/rholshausen/pact-janus/blob/main/Documentation/provider-test-migration.md) guides list what's supported, what behaves differently and what's missing.

Two things to know first:

- **Your tests will write a Janus contract instead of a pact**, so the provider must verify it with Janus too.
- **Each test still runs once.** To test variants, you need the new style shown above.

For installing the JVM and Rust SDKs, see the [SDK guide](https://github.com/rholshausen/pact-janus/blob/main/sdks/README.md) and the [Rust SDK folder](https://github.com/rholshausen/pact-janus/tree/main/sdks/rust).

## What about the Pact Broker?

A [pull request adding Janus support to the Pact Broker](https://github.com/pact-foundation/pact_broker/pull/1094) has been approved and is about to be merged. It lets the broker recognise Janus contracts as their own type. It's off by default, and you turn it on with `PACT_BROKER_FEATURES=janus`.

This is groundwork. `can-i-deploy` still works from verification results, as it does today. Bringing the `janus check` comparison into the broker comes later.

:::warning[Use a test broker for now]

**Don't publish Janus contracts to a broker where providers still use today's Pact verifier.** That verifier doesn't recognise the new format. It can report a pass without checking your contract, and `can-i-deploy` will believe it.

Stick to local files or a separate test broker, and verify with `janus verify`.

:::

## Do my pacts change format?

Not unless you choose to change them. Neither Janus nor the Pact Broker converts your pacts automatically:

- **Verifying with Janus** reads your V1 to V4 pacts and leaves them as they are.
- **Publishing to the broker** stores whatever you send it, whether that's a pact or a Janus contract.
- **Moving a consumer's tests to Janus** is what changes the format. From then on, those tests write Janus contracts.

You can also convert a pact yourself with `./janus upgrade my-pact.json --write my-contract.janus.json`. It tells you about anything it couldn't carry across, and your original pact stays where it is. You don't need to do this to verify a pact.

There's currently no command to turn a Janus contract back into a pact. If you change your mind, switch your test's import back and it'll write pacts again.

That makes the order important:

1. **Move provider verification to Janus first.** It reads both formats, so your consumers don't have to change anything.
2. **Then move consumers one at a time**, once every provider they talk to verifies with Janus.

## What's under the hood?

Here's the short version for the curious:

- **One engine does the work.** Each SDK starts it as a separate process, so the SDKs stay small and behave the same way. There's no native library to load into your test process.
- **Both sides share the same matching code.** The mock server and the verifier can't disagree about what a contract means.
- **You can see what it's going to check.** Run `./janus explain` on a pact or contract to print the plan.
- **Common credentials stay out of contracts.** Headers such as `Authorization` and `Cookie` are redacted by default.

There's much more in the project's [documentation](https://github.com/rholshausen/pact-janus/tree/main/Documentation), including the reasoning behind each big decision.

## We need your feedback

No real team had used Janus when the prototype was finished. The big unknowns are things only you can tell us:

- **Do your existing pacts give the same results?**
- **How many variants do your real APIs produce?** Is it manageable?
- **How hard is it to update your provider states?**
- **Is `janus check` useful, or just noisy?**
- **What should it be called?** And how should it be versioned?

Here's where to send your answers:

- **Bugs and surprises:** [open an issue](https://github.com/rholshausen/pact-janus/issues) on the Janus repo. A small pact that shows the problem is gold.
- **The design and the name:** comment on the [Pact MkII RFC](https://github.com/pact-foundation/roadmap/pull/146).
- **Questions and first impressions:** come and find us on [Slack](https://slack.pact.io/).

"I tried it and got stuck on step two" is useful feedback too. 🧡

## That's a wrap

A huge thank you to Ron for the enormous amount of work that's gone into this, and to everyone who has reviewed and commented so far.

If you only have ten minutes, point `janus verify` at a pact you already have and tell us what happens.

Cheers,
Saf

**Tags:**

- [pact](https://docs.pact.io/blog/tags/pact)
- [oss](https://docs.pact.io/blog/tags/oss)
- [community](https://docs.pact.io/blog/tags/community)
- [pactflow](https://docs.pact.io/blog/tags/pactflow)
