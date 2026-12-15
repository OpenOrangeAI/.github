# OpenOrange

**The private cloud for AI agents.** Every agent gets its own computer, every model shares one API, and every dollar is traced.

- **Website:** [openorange.ai](https://openorange.ai)
- **Documentation:** [docs.openorange.ai](https://docs.openorange.ai)
- **Console / Start a Sunport:** [app.openorange.ai](https://app.openorange.ai)
- **X:** [@OpenOrangeAI](https://x.com/OpenOrangeAI)

## Packages

| Project | Install | Description |
| --- | --- | --- |
| [**`OpenOrangeAI/openorange`**](https://github.com/OpenOrangeAI/openorange) | `uv tool install openorange` · `pip install openorange` · `npm install -g @openorangeai/openorange` | Official OpenOrange CLI (`oo`) & Agent Skill (`SKILL.md`) for people and coding agents |
| [**`OpenOrangeAI/homebrew-tap`**](https://github.com/OpenOrangeAI/homebrew-tap) | `brew install openorangeai/tap/openorange` | Official Homebrew tap for macOS & Linux |

## Quick Start

To try the CLI without a global install, run `npx @openorangeai/openorange --help` (Node.js 18+ and Python 3.11+).

```bash
# Install the OpenOrange CLI (oo)
uv tool install openorange

# Sign in (for a trial Sunport, run oo start instead)
oo login
oo skill install
oo agents list
```
