# btc-quantum-exposure

**Is your Bitcoin quantum-exposed?** — a free, static, single-file checker that tells you whether a Bitcoin address has already revealed its public key on-chain (the precondition for a quantum attack on secp256k1).

- No backend, no signup, no wallet connection
- Only public API used: mempool.space (`Access-Control-Allow-Origin: *`)
- Runs entirely in the browser; nothing is stored

## Publish on GitHub Pages (5 minutes)

1. Create a new repository (e.g. `btc-quantum-exposure`).
2. Upload `index.html` to the repository root (Add file → Upload files → Commit).
3. Repo **Settings → Pages** → *Build and deployment* → Source: **Deploy from a branch** → Branch: `main`, Folder: `/ (root)` → Save.
4. In 1–2 minutes the site is live at `https://<your-username>.github.io/btc-quantum-exposure/`.

## How the verdicts work

| Situation | Verdict |
|---|---|
| Never spent, holds outputs | Not exposed — pubkey not on-chain yet; spend carefully |
| Spent before, still holds outputs | Exposed remainder — pubkey is public, funds should move to a fresh one-time address |
| Spent, empty | Nothing at risk; keep one-time habit |
| Taproot / P2SH / P2WSH | Script-dependent note |

This is an informational estimate, not financial advice.

## Credit

Built by **@Valdemarvip** — AI + Crypto Security 🕳️
Weekly issues: #AIagentHacks · #QuantumBTC
