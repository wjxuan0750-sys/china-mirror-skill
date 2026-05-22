# china-mirror

Claude Code skill that automatically uses Chinese domestic mirrors for faster package/library downloads.

## What it does

When Claude needs to install packages, download libraries, clone repositories, or pull container images, this skill ensures it uses Chinese domestic mirrors (Tsinghua, Aliyun, USTC, NPMMirror, etc.) instead of slow international sources.

## Supported Tools

| Tool     | Mirror                                        |
|----------|-----------------------------------------------|
| pip      | Tsinghua / Aliyun / USTC                      |
| npm/yarn/pnpm | NPMMirror / Huawei                       |
| git clone | gitclone.com / ghproxy.com                    |
| apt      | Tsinghua / Aliyun / USTC / 163               |
| cargo    | Tsinghua / USTC / RustCC                      |
| gem      | Tsinghua                                      |
| go       | goproxy.cn / Aliyun                           |
| docker   | Aliyun / USTC                                 |
| conda    | Tsinghua                                      |
| brew     | Tsinghua / USTC                               |
| huggingface | hf-mirror.com                              |

## Install

### Method 1: Project-level (single project)

```bash
# Copy to your project
cp -r .claude/skills/china-mirror /path/to/your-project/.claude/skills/
```

Or create the file manually:

```bash
mkdir -p .claude/skills/china-mirror
# Copy SKILL.md to .claude/skills/china-mirror/SKILL.md
```

### Method 2: User-level (all projects)

```bash
mkdir -p ~/.claude/skills/china-mirror
cp SKILL.md ~/.claude/skills/china-mirror/SKILL.md
```

### Method 3: Clone from GitHub

```bash
git clone https://gitclone.com/github.com/wjxuan0750-sys/china-mirror-skill.git /tmp/china-mirror-skill
mkdir -p ~/.claude/skills/china-mirror
cp /tmp/china-mirror-skill/SKILL.md ~/.claude/skills/china-mirror/SKILL.md
```

### Method 4: One-liner (recommended)

```bash
mkdir -p ~/.claude/skills/china-mirror && curl -fsSL https://raw.githubusercontent.com/wjxuan0750-sys/china-mirror-skill/main/SKILL.md -o ~/.claude/skills/china-mirror/SKILL.md
```

## How it works

This skill follows the [SKILL.md open standard](https://github.com/PaulKinlan/Co-do/issues/156). Claude Code auto-discovers skills in `.claude/skills/` and loads them when relevant.

When you type `pip install xxx` or `npm install xxx`, Claude reads this skill and automatically appends the appropriate mirror flag (e.g., `-i https://pypi.tuna.tsinghua.edu.cn/simple`).

## Behavior Rules

- **Temporary by default**: Uses per-command flags, never modifies global config unless you ask
- **Tsinghua first**: Falls back to Aliyun → USTC → international if mirror fails
- **Transparent**: Always tells you which mirror is being used
- **Safe**: Doesn't touch `/etc/apt/sources.list`, `~/.npmrc`, etc. without permission

## License

MIT
