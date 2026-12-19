# SecLang

SecLang is the rule language of web application firewalls: the `SecRule`,
`SecAction` and other directives that [ModSecurity](https://github.com/owasp-modsecurity/ModSecurity)
(v2 and libmodsecurity v3) and [Coraza](https://github.com/corazawaf/coraza) implement,
and that rule sets such as the [OWASP CRS](https://github.com/coreruleset/coreruleset)
are written in. Until now, the language was defined only by what those engines happen
to do, and they don't always agree.

This organization holds an engine-neutral **specification** of SecLang, the
**conformance tests** that make it checkable, and the **decisions** taken where the
engines diverge.

📖 Read the specification at **<https://seclang.org>**.

## Repositories

| Repository | What you'll find |
| --- | --- |
| [**seclang-spec**](https://github.com/seclang-org/seclang-spec) | The specification and everything around it (below). |

Inside `seclang-spec`:

| Path | What |
| --- | --- |
| [`spec/`](https://github.com/seclang-org/seclang-spec/tree/main/spec) | The specification, one chapter per topic: conventions, lexical structure, grammar, processing model, directives, variables, operators, transformations, actions, body processors and logging. Every feature is labelled `Core`, `Extended`, `Deprecated` or `Engine-specific`. |
| [`adr/`](https://github.com/seclang-org/seclang-spec/tree/main/adr) | Architecture Decision Records. Where the engines behave differently, an ADR picks one behaviour and names the test that encodes it. |
| [`tests/`](https://github.com/seclang-org/seclang-spec/tree/main/tests) | Conformance test data, with no runner: a `unit` tier for single operators and transformations, and an `engine` tier of "rules + request → expected result" profiles. |
| [`compat/`](https://github.com/seclang-org/seclang-spec/tree/main/compat) | A feature matrix of ModSecurity v2, libmodsecurity v3 and Coraza, and `known-gaps.md`, the tests each engine is known to fail today. |
| [`adapters/`](https://github.com/seclang-org/seclang-spec/tree/main/adapters) | Reference adapters that run the tests against Coraza, libmodsecurity v3 and ModSecurity v2. |
| [`formal/`](https://github.com/seclang-org/seclang-spec/tree/main/formal) | A Lean 4 model of the specification, checked in CI against the same test corpus. |
| [`action.yml`](https://github.com/seclang-org/seclang-spec/blob/main/action.yml) | A GitHub Action that runs the conformance suite in an engine's own CI. |

## Who this is for

- **Engine developers:** run the conformance suite against your engine, or add
  the GitHub Action to your CI. A failure not listed in `compat/known-gaps.md` is
  either a bug in your engine or a bug in the specification.
- **Rule authors:** use the specification to see what a directive, operator or
  action does, and where engines still differ, before relying on it.
- **Researchers and tool builders:** use the grammar, the test corpus and the
  formal model as a reference for parsers, linters and analysers.

## Contributing

Issues and pull requests are welcome in
[seclang-spec](https://github.com/seclang-org/seclang-spec). A change in behaviour comes
with an ADR, and the tests are updated in the same pull request. The repository's
README explains how to run the validator.

The specification is dedicated to the public domain under
[CC0 1.0](https://github.com/seclang-org/seclang-spec/blob/main/LICENSE).
