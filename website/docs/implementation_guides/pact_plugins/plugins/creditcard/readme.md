---
title: Credit card plugin (written in Lua)
sidebar_label: Credit card plugin (written in Lua)
custom_edit_url: https://github.com/pact-foundation/pact-plugins/edit/main/plugins/creditcard/README.md
---
<!-- This file has been synced from the pact-foundation/pact-plugins repository. Please do not edit it directly. The URL of the source file can be found in the custom_edit_url value above -->

## Source Code

https://github.com/pact-foundation/pact-plugins/tree/main/plugins


An example plugin providing a **field-level** matching rule and generator for credit card numbers. Unlike the
[CSV](/implementation_guides/pact_plugins/plugins/csv), [Protobuf](/implementation_guides/pact_plugins/plugins/protobuf) and [JWT](/implementation_guides/pact_plugins/plugins/jwt) plugins, it does not own a content type at all - it
contributes one rule that applies to a single value inside somebody else's content: a field in a JSON body, a
header, a message metadata value, and so on.

It is the reference implementation for
[proposal 006, Field-level matchers and generators](https://github.com/pact-foundation/pact-plugins/blob/main/docs/proposals/006_Field_level_matchers_and_generators.md),
and was written alongside that design to keep it honest. Like the [JWT plugin](/implementation_guides/pact_plugins/plugins/jwt), it is written in Lua and
runs embedded in the driver's own process rather than as a separate gRPC server - see
[Writing plugins in Lua](https://github.com/pact-foundation/pact-plugins/blob/main/docs/writing-plugin-guide.md#writing-plugins-in-lua).

See [`examples/creditcard`](https://github.com/pact-foundation/pact-plugins/blob/main/examples/creditcard) for consumer tests in Rust and Java, and a provider that
both verify against. [`test.lua`](https://github.com/pact-foundation/pact-plugins/blob/main/test.lua) also exercises the plugin standalone, with no driver involved.

## What it does

The plugin registers two catalogue entries, both named `creditcard`:

| Entry type | What it does |
|---|---|
| `MATCHER` | Asserts the actual value is a plausible credit card number |
| `GENERATOR` | Produces a fresh, valid credit card number on each test run |

The matcher checks, in order:

1. The value is text (or an integer) - binary data and other types are a mismatch.
2. After removing spaces and dashes, it is all digits.
3. Its last digit is a valid [Luhn](https://en.wikipedia.org/wiki/Luhn_algorithm) check digit. This is the part no
   core Pact matching rule can express: `regex` can check the shape of a card number, but not its checksum.
4. If the rule is configured with a `brand`, the number starts with an issuer identification number used by that
   brand and has a length that brand issues. If no `brand` is configured, any well-formed number of 12 to 19 digits
   is accepted, whichever issuer it belongs to.

Known brands: `amex`, `diners`, `discover`, `jcb`, `mastercard`, `visa`. Configuring a brand the plugin doesn't know
is reported as an *error* rather than a mismatch - it's a mistake in the test, not in the provider's response.

The generator produces a number for the configured `brand`; with no brand configured it uses whichever brand the
example value in the Pact file looks like, falling back to Visa. It is a pure function of the request - the brand,
the example value, and the test context are all it reads.

## Using it in a test

Set the rule up on a field the same way as any core matching rule, by name:

```json
{
  "card": {
    "number": "matching(creditcard, 'visa', '4111111111111111')",
    "expiry": "matching(regex, '\\d{2}/\\d{2}', '04/28')"
  }
}
```

The optional middle argument is the brand - the plugin declares `config-key = "brand"` on its catalogue entries,
which is what maps that positional argument onto the rule's `brand` value. The equivalent JSON form, which can carry
any number of configuration values and can attach the generator too, is:

```json
{
  "pact:matcher:type": "creditcard",
  "pact:generator:type": "creditcard",
  "brand": "visa",
  "value": "4111111111111111"
}
```

Either way it is persisted into the Pact file as an ordinary matching rule whose name happens to come from a plugin:

```json
"matchingRules": {
  "body": {
    "$.card.number": {
      "combine": "AND",
      "matchers": [ { "match": "creditcard", "brand": "visa" } ]
    }
  }
}
```

The consumer test has to load the plugin (`usingPlugin("creditcard")` or your framework's equivalent) before the
rule can be resolved.

## Files

- [`plugin.lua`](https://github.com/pact-foundation/pact-plugins/blob/main/plugin.lua) - the entry point (see `entryPoint` in [`pact-plugin.json`](https://github.com/pact-foundation/pact-plugins/blob/main/pact-plugin.json)).
  Defines `init`, `match_field` and `generate_field`.
- [`creditcard.lua`](https://github.com/pact-foundation/pact-plugins/blob/main/creditcard.lua) - the card number logic itself: normalisation, the Luhn checksum, per-brand IIN
  prefixes and lengths, brand detection and number generation. Knows nothing about Pact.
- [`test.lua`](https://github.com/pact-foundation/pact-plugins/blob/main/test.lua) - a standalone test harness that stands in for the driver.

There are no vendored third-party libraries - everything the plugin needs is in Lua's standard library.

## Testing

```console
$ lua5.4 test.lua
ok   - init returns two catalogue entries
...
All checks passed
```

The harness stubs the `logger` host function, loads `plugin.lua`, and calls its global functions with the same table
shapes the driver builds. It covers each scheme's published test numbers, the mismatch cases, and round-trips every
generated number back through the matcher.

## Installing the plugin

There's no build step - it's plain Lua files. Run [`install-local.sh`](https://github.com/pact-foundation/pact-plugins/blob/main/install-local.sh), which copies the plugin
into `$PACT_PLUGIN_DIR/creditcard-0.0.0/` (or `~/.pact/plugins/creditcard-0.0.0/` if `PACT_PLUGIN_DIR` isn't set):

```console
$ ./install-local.sh
Installed the creditcard plugin into /home/you/.pact/plugins/creditcard-0.0.0
```

## Compatibility

Requires a driver that implements field-level matchers and generators
([proposal 006](https://github.com/pact-foundation/pact-plugins/blob/main/docs/proposals/006_Field_level_matchers_and_generators.md)), built with Lua plugin support
enabled, and a host Pact framework that can carry a plugin-provided matching rule:

- `pact-plugin-driver` 1.2.0 / `io.pact.plugin.driver:core` 1.2.0 or later, for the `GENERATOR` catalogue entry
  type, the `MatchField`/`GenerateField` operations and the Lua `match_field`/`generate_field` entry points this
  plugin defines;
- on the Rust side, `pact_models`/`pact_matching`/`pact_consumer` with the `Plugin` carrier variants; on the JVM
  side, `core:model` and `core:matchers` with `PluginMatcher`/`PluginGenerator`.

`pact_verifier_cli` needs the driver's `lua` feature turned on to load this plugin at all - see the
[JWT example README](https://github.com/pact-foundation/pact-plugins/blob/main/examples/jwt/README.md#using-a-lua-plugin-capable-driver-build) for how to build one
from a local checkout.
