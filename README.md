# env.setup-skills.sh

Complete portable bundle of **180 Antigravity standalone skills** plus the compiled plugin manifest (6 plugins).

## Contents
- `skills/` — Full unpacked directory of all 180 skills (`SKILL.md`, `references/`, `scripts/`, `assets/`).
- `skills-bundle.tar.gz` — Portable compressed archive generated via `./env.setup-skills.sh --pack`.
- `env.setup-skills.sh` — Installer & manifest utility.

## Install All 180 Skills on Any Machine

```bash
git clone https://github.com/MesomaMadu/env.setup-skills.sh.git
cd env.setup-skills.sh
chmod +x env.setup-skills.sh

# Install into ~/.gemini/config/skills (default):
./env.setup-skills.sh

# Or install into a project's .agents/skills folder:
SKILLS_TARGET_DIR=./.agents/skills ./env.setup-skills.sh

# Or unpack directly from the archive:
./env.setup-skills.sh --unpack skills-bundle.tar.gz

# View full manifest:
./env.setup-skills.sh --list
```