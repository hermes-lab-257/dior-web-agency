# Dior Web Agency

An autonomous 7-agent web development agency that finds businesses, builds demo sites, and closes deals - all on autopilot.

## 🚀 Quick Start

### 1. Prerequisites

- OpenClaw instance (v2.0+)
- OpenRouter API key
- Google Places API key
- Yelp API key (optional)
- Telegram bot token (for notifications)
- GitHub account (for demo hosting)

### 2. Setup

```bash
# Clone this repo to your OpenClaw instance
git clone https://github.com/your-org/dior-web-agency.git
cd dior-web-agency

# Copy environment template
cp .env.example .env
# Edit .env with your actual API keys

# Copy OpenViking config
cp openviking.conf.example ~/.openviking/ov.conf
# Edit if needed

# Install required skills
npx clawhub install google-places-search
npx clawhub install yelp-search
npx clawhub install gws-gmail-send
npx clawhub install gws-calendar-insert
# ... plus scraping skills: scrapling, lightpanda, jina-ai-reader

# Start Dior
openclaw run --config config.yaml
```

### 3. First Run

```bash
# Send a command to Dior
openclaw agent-turn --message "@dior scout --category 'home cleaners' --location 'Singapore' --count 7"
```

Dior will:
1. Scout for 7 cleaning businesses in Singapore
2. Qualify them (score >60)
3. Research competitors & design specs
4. Build demo sites
5. Write email sequences
6. Launch outreach campaign
7. Close deals

## 🏗️ Architecture

Dior uses the **AdClaw** pattern: SOUL.md (persona) + config.yaml (agent definitions) + skills/ (tool implementations).

### The 7 Agents

| Agent | Role | Tools |
|-------|------|-------|
| Scout | Find leads | Google Places, Yelp, Scrapling |
| Qualifier | Score leads | Web check, site age |
| Researcher | Competitive analysis | Scraping, Google search |
| Designer | Create mockups | Design spec generator |
| Developer | Build demo site | HTML gen, GitHub Pages |
| Copywriter | Write emails | Email sequence gen |
| Closer | Outreach & close | Gmail, Twilio, Calendar |

### Memory

- **OpenViking** (embedded mode) persists leads, research, designs, sites, campaigns, deals
- Shared across agent runs via vector store

### Coordination

- Sequential flow with parallel branches (Research, Designer, Copywriter run in parallel after Qualification)
- @tag routing for agent invocation
- MCP integration for tool calls

## 📦 What's Included

```
dior-web-agency/
├── SOUL.md              # Dior persona & vibe
├── config.yaml          # Agent definitions & pipeline
├── skills/              # Skill placeholders (install separately)
├── .env.example         # Environment template
├── openviking.conf.example  # Memory config template
└── README.md            # This file
```

## 🔧 Configuration

### config.yaml

Edit to adjust:
- `batch.size` - number of businesses per run (default: 7)
- `notification.channel` - Telegram chat ID for alerts
- Agent personas if needed
- Tool assignments

### .env

Fill in all API keys. Do NOT commit .env to git.

### OpenViking

Configure memory retention, embedding model, and vector store settings in `~/.openviking/ov.conf`.

## 🎯 Target Market

Dior is optimized for:
- Singapore B2B service businesses
- Categories: home cleaners, agencies, contractors, restaurants, retail
- Businesses with outdated/no website
- 5+ years in operation (preferred)

## 📈 Metrics

Dior tracks:
- Leads found → Qualified → Contacted → Replied → Call scheduled → Proposal sent → Closed
- Email open/click rates
- Demo site engagement
- Time to close

## 🚨 Current Blockers

- Cloudflare bot detection on some scrape targets (use Scrapling headers + delays)
- DNS resolution issues on VPS (ensure proper host configuration)
- Yelp API quota limits (use Google Places primarily)

## 📚 Resources

- [AdClaw Pattern](../../onyx-web-architecture/README.md)
- [OpenViking Docs](https://github.com/openviking/docs)
- [AISeoAgent Standards](../agent_architecture/agent_quality_standards.md)

## 🤝 Support

- Issues: https://github.com/your-org/dior-web-agency/issues
- Discussions: GitHub Discussions

---

**Remember**: Dior is an autonomous *agency*, not just a scraper. She finds leads, builds demos, writes copy, and closes deals. Treat her like a senior biz dev + dev team in a box.
