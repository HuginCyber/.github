# Hugin Cyber

A power tool for web security testing: proxy, scanner, intruder, repeater and AI
agent in one Rust binary. Local-first.

---

<img src="https://raw.githubusercontent.com/HuginCyber/Hugin/main/assets/og-card.png" alt="Hugin, a power tool for web security testing" width="100%">

<img src="https://raw.githubusercontent.com/HuginCyber/Hugin/main/assets/dashboard.webp" alt="Hugin's HTTP History view: captured flows with status, host, method, path, response size and timing" width="100%">

## What Hugin does

Hugin sits between your browser and a target. It captures the traffic, lets you
change it in flight, scans it for vulnerabilities, and replays or fuzzes anything
you captured. It runs on your machine from one binary.

- **Proxy**: HTTP/1.1, HTTP/2, HTTP/3 and WebSocket, plus WebTransport session
  capture, with TLS fingerprint passthrough and live tampering
- **Scanner**: 64 active checks that confirm a bug before filing it, and 47
  passive checks that read the traffic without sending anything
- **Intruder**: 21 payload generators, 32 processors, sniper through cluster bomb
- **Repeater**: replay and modify a request over HTTP/1.1, HTTP/2 or HTTP/3
- **AI agent**: 176 MCP tools, so opencode, Codex, Cursor or any MCP client can
  drive the proxy, scanner and findings
- **Race conditions**: single-packet and last-byte sync
- **Oastify**: blind callbacks over 8 protocols, with no external collaborator
- **Crawler** and **Mirage**: headless browsing, plus browser TLS and H2
  fingerprints
- **JS bundles**, **Nerve**, **content discovery**, **mobile analysis**, **Lua
  extensions** and **Synaps** WebAssembly modules

### Pricing

- **Community**: free for personal and educational use, no account
- **Pro**: 10 EUR per month, prepaid, for paid client work. Adds the offensive
  toolkit, collaboration, multi-project isolation and the full 176-tool MCP
  surface
- **Students**: 12 months of Pro with the GitHub Student Developer Pack

### Privacy

No telemetry or crash reports, and your traffic stays on your machine. Accounts are anonymous IDs with no email or password. Card payments go
through Stripe, crypto through BTCPay Server (Bitcoin and Monero), with no KYC.

## Repositories

| Repo | Description |
|------|-------------|
| [Hugin](https://github.com/HuginCyber/Hugin) | Community hub: bug reports, feature requests, discussions, releases |
| [synaps-community](https://github.com/HuginCyber/synaps-community) | WASM vulnerability-detection modules for the Hugin scanner |
| [homebrew-tap](https://github.com/HuginCyber/homebrew-tap) | Homebrew cask: `brew install --cask hugin` |

## Links

- **Website:** [hugin.nu](https://hugin.nu)
- **Documentation:** [docs.hugin.nu](https://docs.hugin.nu/docs/)
- **Download:** [hugin.nu/download](https://hugin.nu/download)
- **X / Twitter:** [@HuginCyber](https://x.com/HuginCyber)
- **LinkedIn:** [Hugin Cyber](https://www.linkedin.com/company/hugin-cyber)
- **Built by:** [Dodu Security](https://dodu.se), the studio behind Hugin, for
  fixed-fee smart contract and web application audits

## License

Hugin is proprietary software. Community is free for personal and educational
use; paid work needs a Pro licence. See
[hugin.nu/pricing](https://hugin.nu/pricing).
