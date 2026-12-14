# Text NPM audit parser

## What the project does
CLI tool that analyzes npm audit logs, specifically npm audit logs in text mode.
Can produce different structured outputs.

## Problem it solves
Data in npm audit logs in text mode are not structured. This CLI tool makes this data structured.

## Tech stack
- **Go (standard library only):** a single self-contained binary for Windows, Linux and macOS, with no runtime or external dependencies.
- **`flag` + `bufio`:** built-in argument parsing and line-by-line reading of the audit log from a file or stdin.
- **`regexp` + `strings`:** parses the npm audit text output into a normalized list of vulnerabilities.
- **`html/template` + `embed`:** a self-contained HTML report with inline CSS, automatic escaping and no CDN links, so it works offline and can be emailed or archived.
- **`encoding/csv`:** RFC 4180-compliant, UTF-8 CSV with one row per finding, ready for database import.
- **`encoding/json`:** a stable, normalized JSON format, independent of npm version, for integrations and further analysis.
- **`go test`:** built-in testing against realistic, anonymized audit logs from different npm versions.
- **`go build` cross-compilation:** one command per target platform; no installer needed.
- **GitHub Releases:** simple, free distribution of prebuilt binaries.

## Architecture principles
- Each package does one thing: parsing, modeling and output are kept separate.
- The parser produces a normalized model; every output format is generated from that model and never from the raw log.
- No global variables; configuration and data are passed explicitly as arguments.
- Standard library only; no external dependencies.
- Fail loudly, never silently: if the parsed result does not match the audit summary line, warn and exit with a non-zero code.
- Output is deterministic: the same input always produces the same report, with stable sorting.
- New output formats are added by implementing a single `Writer` interface, without changing the parser.
- Generated output is safe by default: HTML is escaped and CSV fields are properly quoted.
- Every parser change is covered by tests against realistic, anonymized audit logs.
- A simple command-line interface is more important than more features.

## Rules, the agent must NOT
- Add external dependencies without asking first.
- Add a backend, database, accounts or login.
- Do not change the CLI interface (command line syntax)
- Send user data to any external service.
- Change the tech stack without asking first.
