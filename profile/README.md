# CitrusGlaze

**See every secret your AI is leaking.**

We build tools that give developers and security teams visibility into AI traffic — what's being sent, what's leaking, and what to do about it.

### 🔍 [citrusglaze-scan](https://github.com/citrusglaze/citrusglaze-scan)

Free CLI that scans your AI chat history for leaked secrets. 200+ patterns. Zero dependencies. 100% local.

```bash
pip install citrusglaze-scan && citrusglaze-scan
```

### 🛡️ [CitrusGlaze Proxy](https://citrusglaze.dev)

Local MITM proxy that catches secrets *before* they reach AI providers. Real-time scanning of every AI request. Works with 39+ tools including Claude Code, Cursor, Copilot, ChatGPT, and all major SDKs.

- 210+ secret detection patterns (Rust engine, wire-speed)
- Blocks critical secrets, redacts the rest
- Prompt injection scoring
- Cost tracking across all providers
- 100% local — your prompts never leave your machine

### 📊 [State of AI Traffic Report](https://citrusglaze.dev/go/report)

What 26,000+ intercepted AI requests reveal about how teams use AI — and what they're leaking.

---

[Website](https://citrusglaze.dev) · [Report](https://citrusglaze.dev/go/report) · [Contact](mailto:hello@citrusglaze.dev)
