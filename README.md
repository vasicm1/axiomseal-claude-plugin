# AxiomSeal — Claude Code Plugin

**Verified AI memory with cryptographic integrity.** Every memory Claude stores is validated
by 15 quality tests, ethically scored, and sealed into a per-tenant **SHA-512 hash chain** —
tamper-evident, auditable, bi-temporal. EU/Swiss hosted, GDPR-compliant.

## Install

```bash
# From the community marketplace (after approval):
/plugin marketplace add anthropics/claude-plugins-community
/plugin install axiomseal@claude-community

# Or directly from this repo:
/plugin marketplace add vasicm1/axiomseal-claude-plugin
/plugin install axiomseal@axiomseal-claude-plugin
```

## Setup (2 minutes)

1. Get an API key: [axiomseal.com](https://axiomseal.com) → Dashboard → Settings → API
2. Export it before starting Claude Code:

```bash
export AXIOMSEAL_API_KEY="eon_..."
claude
```

Claude Code now has 30 memory tools (`eon_create`, `eon_search`, `eon_verify_integrity`, …)
plus the `/axiomseal:remember` skill.

## Try it

```
/axiomseal:remember our staging cluster moved to eu-west on July 1st
> What do my memories say about staging infrastructure?
> Verify the integrity of my memory chain.
> What did we believe about staging as of June 1st?   # bi-temporal
```

## What makes AxiomSeal different

| Feature | What it means |
|---|---|
| 15 validation tests | No junk memories — completeness, actionability, technical depth scored on every write |
| SHA-512 integrity chain | Every memory is sealed; tampering is detectable (`eon_verify_integrity`) |
| Bi-temporal queries | "What did we believe on date X?" (`eon_as_of`) |
| Ethics scoring | Every write gets a coherence score (proprietary black box) |
| Tenant isolation | Your data in its own database, EU/Swiss hosted, GDPR-compliant |

## Links

Website: https://axiomseal.com · Docs: https://axiomseal.com/docs · All tools: https://axiomseal.com/mcp
Privacy: https://axiomseal.com/privacy · Support: https://axiomseal.com/support

## License

Plugin manifest and docs: MIT. The AxiomSeal service is a commercial SaaS ([terms](https://axiomseal.com/terms)).
