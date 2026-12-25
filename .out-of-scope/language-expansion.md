# Python, TypeScript and Go support

The scope PRD (`tethys-l6nt`) gates expansion beyond Rust and C# on the correctness of the existing dead-code analysis.

## Why this is out of scope

A grammar can identify declarations without reliably identifying their uses. Each language also needs import resolution, visibility rules and test detection. Missing a use can turn live code into a dead-code finding. Adding three languages before validating the existing two would multiply the cases where maintainers cannot trust the result.

Reconsider once dead-code analysis has shipped with a clean self-index oracle for **both Rust and C#**. Passing the Rust check alone does not meet that condition. At that point, assess each language independently.

## Prior requests

- `tethys-8mze`: Expand language support: Python, TypeScript, Go
