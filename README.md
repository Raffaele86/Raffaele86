## Hi, I'm Raffaele

Independent developer based in Italy. I build and operate MCP (Model Context Protocol) servers in production.

### What I'm working on

- **[mcp-security-scanner](https://github.com/Raffaele86/mcp-security-scanner)** — CLI tool for auditing MCP server deployments (OAuth, secrets, dependencies, TLS)
- **[rag-brain-mcp](https://github.com/Raffaele86/rag-brain-mcp)** — Production MCP server for knowledge management with semantic search and Obsidian sync

### Production infrastructure

I operate **10 MCP servers** on a self-hosted Proxmox cluster, serving Italian web infrastructure for millions of users:

| Server | Purpose |
|--------|---------|
| GSC MCP | Google Search Console integration |
| WP MCP | WordPress content management |
| GA4 MCP | Google Analytics 4 reporting |
| ImageGen MCP | AI image generation |
| AdSense MCP | Ad revenue monitoring |
| Video MCP | Video generation |
| RAG Brain | Knowledge management (semantic search) |
| Pinterest MCP | Pinterest marketing automation |
| Backlink MCP | Link building and outreach |
| Bing MCP | Bing Webmaster Tools |

All servers: Python 3.12 + FastMCP, OAuth 2.1 auth, exposed via Cloudflare Tunnel.

### Stack

`Python` `FastMCP` `FastAPI` `Proxmox` `LXC` `Cloudflare Tunnel` `Tailscale` `WordPress` `Claude Code`
