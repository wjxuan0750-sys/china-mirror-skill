---
name: china-mirror
description: >
  Use this skill whenever Claude needs to install packages, download libraries, clone repositories,
  or pull container images. It configures Chinese domestic mirrors (Tsinghua, Aliyun, USTC, etc.)
  for pip, npm, apt, git, docker, cargo, gem, go, conda, brew, and more to dramatically speed up
  downloads from within China. Trigger this skill before ANY install/download/pull/clone operation.
version: 1.0.0
allowed-tools: Bash, Read, Write, Edit
user-invocable: true
argument-hint: "[tool:pip|npm|apt|git|docker|cargo|gem|go|conda|brew|all]"
---

# China Mirror Skill

When working inside China, ALWAYS use domestic mirrors for package/library downloads.
This skill configures mirrors temporarily (per-command) to avoid permanently changing
system config, unless the user explicitly asks for permanent configuration.

## Core Principles

1. **Prefer per-command mirror flags** over permanent config changes (safer, more transparent)
2. **Use Tsinghua (TUNA) mirror first**, fallback to Aliyun or USTC
3. **Never modify global config files** (`/etc/apt/sources.list`, `~/.npmrc`, etc.) unless explicitly asked
4. **Report the mirror being used** so the user knows what's happening

## Python: pip

```bash
# Temporary: use -i flag (preferred)
pip install <package> -i https://pypi.tuna.tsinghua.edu.cn/simple

# For pip3
pip3 install <package> -i https://pypi.tuna.tsinghua.edu.cn/simple

# With trusted host (if SSL issues)
pip install <package> -i https://pypi.tuna.tsinghua.edu.cn/simple --trusted-host pypi.tuna.tsinghua.edu.cn

# Alternative mirrors:
# Aliyun:     https://mirrors.aliyun.com/pypi/simple/
# USTC:       https://pypi.mirrors.ustc.edu.cn/simple/
# Douban:     https://pypi.douban.com/simple/
# Huawei:     https://mirrors.huaweicloud.com/repository/pypi/simple/
```

## Node.js: npm / yarn / pnpm

```bash
# npm - per-command (preferred)
npm install <package> --registry=https://registry.npmmirror.com

# yarn
yarn add <package> --registry https://registry.npmmirror.com

# pnpm
pnpm install --registry https://registry.npmmirror.com

# Huawei Cloud mirror (backup):
# npm install <package> --registry=https://mirrors.huaweicloud.com/repository/npm/
```

## Git: Clone

```bash
# GitHub clone via mirror (for repo URLs that start with https://github.com/)
# Replace https://github.com/ with https://gitclone.com/github.com/
git clone https://gitclone.com/github.com/<user>/<repo>.git

# Alternative: ghproxy (proxy)
git clone https://ghproxy.com/https://github.com/<user>/<repo>.git

# Note: do NOT suggest Gitee unless the repo definitely has a Gitee mirror.
# gitclone.com and ghproxy.com are automated mirrors that work for any GitHub repo.
```

## Linux: apt (Debian/Ubuntu)

```bash
# apt does NOT support per-command mirror flags.
# For temporary use, swap sources and restore:
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i 's@//.*archive.ubuntu.com@//mirrors.tuna.tsinghua.edu.cn@g' /etc/apt/sources.list
sudo apt update && sudo apt install <package>
sudo mv /etc/apt/sources.list.bak /etc/apt/sources.list

# Mirror options:
# Tsinghua: mirrors.tuna.tsinghua.edu.cn
# Aliyun:   mirrors.aliyun.com
# USTC:     mirrors.ustc.edu.cn
# 163:      mirrors.163.com
```

## Linux: yum / dnf (CentOS/RHEL/Fedora)

```bash
# CentOS 7 yum
sudo sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*.repo
sudo sed -i 's|#baseurl=http://mirror.centos.org|baseurl=https://mirrors.tuna.tsinghua.edu.cn|g' /etc/yum.repos.d/CentOS-*.repo

# Fedora dnf
sudo sed -i 's|^metalink=|#metalink=|g' /etc/yum.repos.d/fedora*.repo
sudo sed -i 's|^#baseurl=http://download.example/pub/fedora|baseurl=https://mirrors.tuna.tsinghua.edu.cn/fedora|g' /etc/yum.repos.d/fedora*.repo
```

## Docker: Images

```bash
# Per-command: prefix image name with mirror domain
docker pull registry.cn-hangzhou.aliyuncs.com/<namespace>/<image>:<tag>

# For official Docker Hub images, use Tsinghua mirror:
# docker pull docker.mirrors.ustc.edu.cn/library/nginx:latest

# Docker Hub mirror registries (for daemon.json mirror config):
# Aliyun:    https://<your-id>.mirror.aliyuncs.com (needs free registration)
# Tsinghua:  https://docker.mirrors.tuna.tsinghua.edu.cn
# USTC:      https://docker.mirrors.ustc.edu.cn

# Recommend: tell user to add mirror to /etc/docker/daemon.json permanently.
```

## Rust: Cargo

```bash
# Per-command: env vars
CARGO_HTTP_MULTIPLEXING=false cargo build

# Permanent setup in ~/.cargo/config.toml (recommend to user for Rust projects):
# [source.crates-io]
# replace-with = 'tuna'
# [source.tuna]
# registry = "https://mirrors.tuna.tsinghua.edu.cn/git/crates-io-index.git"

# Alternative mirrors:
# USTC:  https://mirrors.ustc.edu.cn/crates.io-index/
# RustCC: https://code.aliyun.com/rustcc/crates.io-index.git
```

## Ruby: Gem

```bash
# Per-command
gem install <package> --source https://mirrors.tuna.tsinghua.edu.cn/rubygems/
```

## Go: Modules

```bash
# Env var per-command
GOPROXY=https://goproxy.cn,direct go get <package>

# Alternatives:
# GOPROXY=https://mirrors.aliyun.com/goproxy/,direct go get <package>
# GOPROXY=https://goproxy.io,direct go get <package>
```

## Conda / Miniconda

```bash
# Per-command
conda install <package> -c https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/

# For permanent use (recommend to user):
# conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
# conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
# conda config --set show_channel_urls yes
```

## Homebrew (macOS / Linux)

```bash
# Per-command: env vars
HOMEBREW_BREW_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git" \
HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git" \
brew install <formula>

# Alternative: USTC mirror
# HOMEBREW_BREW_GIT_REMOTE="https://mirrors.ustc.edu.cn/brew.git"
```

## Hugging Face

```bash
# Env var or set in Python:
export HF_ENDPOINT=https://hf-mirror.com
# Then download normally with huggingface_hub

# In Python code:
# import os
# os.environ['HF_ENDPOINT'] = 'https://hf-mirror.com'
```

## Wget / Curl

```bash
# If local proxy is available (e.g. clash, v2ray):
export http_proxy=http://127.0.0.1:7890
export https_proxy=http://127.0.0.1:7890
curl -O <url>
wget <url>
```

## Summary: Quick Reference Table

| Tool     | Mirror Flag / Env Var                                         | Preferred Mirror                     |
|----------|---------------------------------------------------------------|--------------------------------------|
| pip      | `-i <url>`                                                    | `pypi.tuna.tsinghua.edu.cn`          |
| npm      | `--registry=<url>`                                            | `registry.npmmirror.com`             |
| git      | `https://gitclone.com/github.com/<user>/<repo>`               | `gitclone.com`                       |
| apt      | sed sources.list temporarily                                  | `mirrors.tuna.tsinghua.edu.cn`       |
| cargo    | `CARGO_HTTP_MULTIPLEXING=false` env var                       | `mirrors.tuna.tsinghua.edu.cn`       |
| gem      | `--source <url>`                                              | `mirrors.tuna.tsinghua.edu.cn`       |
| go       | `GOPROXY=<url>,direct` env var                                | `goproxy.cn`                         |
| docker   | Prepend mirror domain to image name                           | `registry.cn-hangzhou.aliyuncs.com`  |
| conda    | `-c <url>`                                                    | `mirrors.tuna.tsinghua.edu.cn`       |
| brew     | `HOMEBREW_BREW_GIT_REMOTE=<url>` env var                      | `mirrors.tuna.tsinghua.edu.cn`       |
| huggingface | `HF_ENDPOINT=https://hf-mirror.com` env var                | `hf-mirror.com`                      |

## Behavior Rules

1. **Auto-detect**: When you see `pip install`, `npm install`, `apt install`, `git clone`, `docker pull`, `cargo build`, `go get`, etc., automatically apply the mirror flag/env var.
2. **Tell the user** which mirror you're using, e.g.: "Using Tsinghua pip mirror..."
3. **If mirror fails**: fall back to Aliyun mirror, then to default (international) as last resort.
4. **For `git clone`**: always use `gitclone.com` mirror for GitHub URLs when in China.
5. **For large downloads**: suggest using a mirror proactively even before the download starts.
6. **Never permanently change config** unless the user explicitly asks for it.
7. **When a mirror is unavailable** (timeout/404), silently try the next mirror in the fallback chain. Do NOT revert to international source unless all mirrors fail.
