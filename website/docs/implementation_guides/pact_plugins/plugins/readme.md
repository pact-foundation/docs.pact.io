---
title: Example/Prototype plugins
sidebar_label: Example/Prototype plugins
custom_edit_url: https://github.com/pact-foundation/pact-plugins/edit/main/plugins/README.md
---
<!-- This file has been synced from the pact-foundation/pact-plugins repository. Please do not edit it directly. The URL of the source file can be found in the custom_edit_url value above -->

## Source Code

https://github.com/pact-foundation/pact-plugins/tree/main/plugins


## Credit card

Plugin providing a field-level matching rule and generator for credit card numbers, written in Lua. The reference
implementation for [proposal 006](https://github.com/pact-foundation/pact-plugins/blob/main/docs/proposals/006_Field_level_matchers_and_generators.md); not runnable until
that lands.

## CSV

Plugin to support comma-separated text payloads, written in Rust.

## JWT

Plugin to support signed JSON Web Tokens as request/response bodies, written in Lua.

## JSON-RPC

Plugin to support JSON-RPC 2.0 over HTTP transports, written in Rust.

## Protobuf

Plugin to support Protobuf messages, written in Kotlin.
