# 🪙 Startup Credits & Perks Wiki (`Perkus`)

```mermaid
flowchart LR
  C["catalog/programs.json\nFirst-Party Credits & Perks"] -->|"Weekly Check"| F["freshness.yml\nStatus + Content Hash"]
  C --> W["coloradostartups.org\n/perks/ · /guides/startup-credits/"]
  C --> M["Perkus MCP\n/mcp/perkus"]
  classDef cat fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef out fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class C,F cat
  class W out
  class M mcp
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Coverage | Cloud, GPU, AI, Dev Tools, Analytics, Finance/Legal, Design, Security |
| Verification | First-party `source`, `checked` date, and trap flags |
| Freshness check | Weekly Monday run (`freshness.yml`) |
| Web hubs | `https://coloradostartups.org/perks/` & `/guides/startup-credits/` |
| Named MCP | `https://coloradostartups.org/mcp/perkus` |
| Discovery | `https://coloradostartups.org/mcp/perkus/server-card` · `https://coloradostartups.org/.well-known/ai-catalog.json` |

## 🤖 Perkus MCP (`READ_ONLY`)

| Tool | Purpose |
| --- | --- |
| `match_perks` | Match programs by incorporated, funded, and partner status |
| `search_perks` | Filter by words, category, bucket, or cover |
| `compare_credits` | Side-by-side amounts, terms, and trap flags |
| `check_traps` | Inspect card-required, overage, and data-training terms |
| `perk_details` | Full record for one perk by id |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#16` | Startup Credits Project Board | https://github.com/orgs/Colorado-Startups/projects/16 |
| `Done` | `#24` Perkus MCP + perk categories + freshness monitor · `#26` Visual Wiki | https://github.com/Colorado-Startups/startup-credits/issues/24 |
| `Doing / Next` | `#8`, `#9`, `PR #14`, `#19`, `#27` Board `#16` auto-routing, `PR #28` Dependabot | https://github.com/Colorado-Startups/startup-credits/issues |

## 🔄 2026-12-10 Master Plan Sync

| Surface | State | Trackers |
| --- | --- | --- |
| Live Hub Integration | Consolidated onto canonical `/perks/` route with `301` redirect from `/guides/startup-credits` and trap-badged Perkus MCP. | [`Project #16`](https://github.com/orgs/Colorado-Startups/projects/16) · [Issues](https://github.com/Colorado-Startups/startup-credits/issues) |
| Community Integration | Connected with open-source [`Colorado-Startups/communitas`](https://github.com/Colorado-Startups/communitas) | [`Project #30`](https://github.com/orgs/Colorado-Startups/projects/30) |
