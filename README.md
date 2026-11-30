# AGV-SyncEngine ⚡

**AGV-SyncEngine** is a lightweight, self-contained template framework and knowledge engine for managing multi-device AI agent configurations, rule enforcement, token optimizations, rule poisoning defense, and automated cross-machine synchronization.

`agv-syncengine` comes pre-packaged with the **Standard Dev Pack** baseline rules for AI coding assistants (Antigravity, Gemini, Claude, Cursor, Aider).

---

## 🚀 Features

- **Automated Private Vault Sync**: Synchronizes system rules (`GEMINI.md`, `AGENTS.md`), categorized `knowledge/*.md` bases, skills, and configuration files across multiple machines using git rebase/push workflows.
- **Categorized Knowledge Base & FTS5 Router**: Splits monolithic `GEMINI.md` files into topic/host-scoped `knowledge/*.md` files (`categorize_rules.py`) and injects only matching categories per turn via local SQLite FTS5, hostname, and workspace markers (`kb_router.py`) to prevent rules-budget truncation.
- **Rule Injection Defense**: Automated pre-commit & pre-invocation scanner (`scan_rules.py`) detecting prompt poisoning, credential exfiltration, and malicious instruction injections.
- **`tokless` Token Savings**: Integrated rules and hooks for pre-indexing repositories (`codegraph`) and utilizing context sandboxes (`context-mode`).
- **Standard Dev Rules**: Out-of-the-box support for:
  - Thinking before coding & goal-driven loops.
  - Caveman concise response style.
  - Ponytail lazy-developer build discipline (reuse before writing).
  - Secret isolation & exit trap security invariants.
- **Interactive Installer**: Self-contained `install.sh` that sets up `~/.gemini/config` and provisions a **Private** remote GitHub vault repository.

---

## 🛠️ Quick Start

```bash
# 1. Clone agv-syncengine
git clone https://github.com/Vikyek/agv-syncengine.git
cd agv-syncengine

# 2. Run the installer
./install.sh
```

> **Note on `projectmem`:** Initialize per-repo `projectmem` only inside individual project repositories (`~/Projects/<repo>/`), **not** inside the config vault (`~/.gemini/config/`) or `~/`. For multi-host project repositories using `projectmem`, append `templates/projectmem-gitattributes.txt` (`.projectmem/events.jsonl merge=union`) to the repository's `.gitattributes`.

---

## Manual Installation

To set up `~/.gemini/config` manually without `install.sh`:

```bash
# 1. Clone and copy engine files into the vault directory
git clone https://github.com/Vikyek/agv-syncengine.git
cd agv-syncengine
mkdir -p ~/.gemini/config
cp -r scripts knowledge hooks templates .gitignore hooks.json \
  sync_config_vault.sh init_vault_sync.sh GEMINI.md AGENTS.md ~/.gemini/config/

# 2. Mark scripts and hooks executable
chmod +x ~/.gemini/config/*.sh ~/.gemini/config/hooks/*.sh ~/.gemini/config/scripts/*.py

# 3. Initialize private GitHub vault sync
cd ~/.gemini/config
./init_vault_sync.sh
```

---

## 📁 Repository Structure

```
agv-syncengine/
├── .gitignore            # Vault exclusion defaults (secrets, caches, /.projectmem/)
├── GEMINI.md             # Standard Dev Pack universal agent rules template
├── AGENTS.md             # Baseline agent instructions manifest
├── install.sh            # Automated installer & vault bootstrapper
├── init_vault_sync.sh    # Initializer for private GitHub vault creation
├── sync_config_vault.sh  # Multi-device rule sync & conflict resolver
├── hooks.json            # Agent pre-invocation & pre-commit hook configuration
├── hooks/
│   └── pre-commit.sh     # Git pre-commit rule scanner validation
├── knowledge/
│   └── .gitkeep          # Categorized knowledge/*.md bases (populated in private vault)
├── templates/
│   └── projectmem-gitattributes.txt  # Merge driver snippet for multi-host repo .gitattributes
├── scripts/
│   ├── categorize_rules.py       # Splits monolithic GEMINI.md into knowledge/*.md
│   ├── kb_router.py              # SQLite FTS5 + host/workspace PreInvocation router
│   ├── scan_rules.py             # Prompt poisoning and security rule auditor
│   ├── tag_conversations.py      # Conversation learning marker
│   ├── check_unprocessed_convos.py # Unlearned conversation discovery helper
│   └── auto_sync_vault.py        # Non-blocking sync daemon/helper
├── tests/
│   └── test_kb_router.py # Unit tests for rule categorization and FTS5 routing
├── LICENSE               # MIT License
└── README.md             # Documentation
```


---

## Support & Sponsorship

`agv-syncengine` is authored and maintained by **[Vikyek](https://github.com/Vikyek)** as an independent open-source project. Everything is 100% open-source, telemetry-free, and public.

<div align="center">


[![Sponsor Vikyek](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=github&style=for-the-badge)](https://github.com/sponsors/Vikyek)
[![Donate on Liberapay](https://img.shields.io/badge/Donate-Liberapay-f6c915?style=for-the-badge&logo=liberapay&logoColor=black)](https://liberapay.com/Vikyek)
[![Donate with Stripe](https://img.shields.io/badge/Donate-Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://profile.stripe.com/@vikyek)

</div>

> ### 🎯 Active Sponsorship Goal: Monthly Living Essentials
> **Target:** **2,710 PLN / ~$680 USD per month** (`630 PLN / week`) — Rent & Essential Utilities  
> Covering basic living essentials directly unlocks dedicated, sustainable full-time independent open-source engineering across Arch Linux utilities, developer tools, and AI middleware free from corporate telemetry, ads, or paywalls.

If this project saves you time, optimizes your setup, or accelerates your workflow, consider supporting ongoing work:

- **GitHub Sponsors**: [github.com/sponsors/Vikyek](https://github.com/sponsors/Vikyek) *(Monthly tiers and one-time tips)*
- **Liberapay**: [liberapay.com/Vikyek](https://liberapay.com/Vikyek) *(0% platform fee recurrent patronage in EUR/USD/PLN)*
- **Direct Stripe Profile**: [profile.stripe.com/@vikyek](https://profile.stripe.com/@vikyek) *(Direct one-time tips & sponsorship)*

Every contribution—monthly or one-time—directly supports active maintenance, hardware testbeds, and new feature development!

---

## 🛡️ License

Distributed under the MIT License. See `LICENSE` for details.
