<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/boltpin-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/boltpin-lockup-light.svg" />
    <img alt="Boltpin Security" src="assets/boltpin-lockup-light.svg" height="44" />
  </picture>
</p>

# Boltpin Security

**Deterministic runtime security for Model Context Protocol (`MCP`) agents and non-human identities.**

Inspect arguments inline with SQL AST / path / egress SSRF validators, pin `tools/list` schemas and `SKILL.md` manifests with RFC 8785 digests, evaluate Cedar v4 policies sub-millisecond, and verify OAuth 2.1 / RFC 8693 OBO delegations fail-closed.

## Quick Links

- **Open-Core Repository:** [boltpin-security/boltpin](https://github.com/boltpin-security/boltpin) (Apache-2.0)
- **Website:** [https://boltpin.tech](https://boltpin.tech)
- **Empirical Research:** [100-Server MCP Ecosystem Security Study](https://github.com/boltpin-security/boltpin/tree/main/research/mcp-100-study) (`1,890` tools across `100` public MCP servers)
- **Attack Benchmark:** [`43/43` attacks blocked, `18/18` benign (`0` FP), `<15 ms` inline p99](https://github.com/boltpin-security/boltpin/blob/main/tests/benchmarks/mcp-attack-report.md)

## Quickstart (`boltpin` CLI · Zero DB)

```bash
# 1. Passively discover shadow MCP configs & exposed secret env keys
npx -y boltpin scan

# 2. Observe live MCP traffic & capture schemas
npx -y boltpin --mode observe --server postgres --audit-log ./audit.jsonl --capture-tools ./tools.json -- \
  npx -y @modelcontextprotocol/server-postgres postgres://localhost/mydb

# 3. Auto-synthesize RFC 8785 boltpin-pins.json + Cedar v4 policy.cedar
npx -y boltpin learn --input ./audit.jsonl --tools ./tools.json --server postgres --out-dir ./boltpin

# 4. Enforce schema pins, inline guardrails & response DLP redaction
npx -y boltpin --mode enforce --pins ./boltpin/boltpin-pins.json --server postgres --response-mode redact -- \
  npx -y @modelcontextprotocol/server-postgres postgres://localhost/mydb
```

## Security & Disclosure

Report suspected vulnerabilities privately via GitHub Private Vulnerability Reporting in the target repository (or see [SECURITY.md](../SECURITY.md)).
