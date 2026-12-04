# gowtree

<p align="center">
  🌍 <b>Readme:</b>
  <a href="README.md"><img src="https://flagcdn.com/20x15/us.png" alt="English"> English</a> ·
  <a href="docs/README_fa.md"><img src="https://flagcdn.com/20x15/ir.png" alt="Persian"> فارسی</a> ·
  <a href="docs/README_zh.md"><img src="https://flagcdn.com/20x15/cn.png" alt="Chinese"> 中文</a> ·
  <a href="docs/README_tr.md"><img src="https://flagcdn.com/20x15/tr.png" alt="Turkish"> Türkçe</a> ·
  <a href="docs/README_ar.md"><img src="https://flagcdn.com/20x15/sa.png" alt="Arabic"> العربية</a> ·
  <a href="docs/README_ru.md"><img src="https://flagcdn.com/20x15/ru.png" alt="Russian"> Русский</a>
</p>


<p align="center">
  <img src="assets/banner.svg" alt="gowtree banner" width="100%">
</p>

<p align="center">
  <b>A modern, fast directory tree viewer built for Windows — with colors, icons, and rich export formats.</b><br/>
  One binary. No servers. No bloat.
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Go 1.25+](https://img.shields.io/badge/go-1.25+-blue.svg)](https://go.dev/dl/)
[![Windows](https://img.shields.io/badge/platform-Windows-0078D6.svg)](https://github.com/hosseinghorbani0/gowtree/releases)
[![GitHub Stars](https://img.shields.io/github/stars/hosseinghorbani0/gowtree?style=social)](https://github.com/hosseinghorbani0/gowtree)

---

## ⚡ Quick Start (30 seconds)

1. Download **`gowtree-setup-1.4.0.exe`** from **[Releases](https://github.com/Hosseinghorbani0/gowtree/releases/latest)**
2. Run the installer → Next → Next → check **Add to PATH** → Install → Finish
3. Open a **new** terminal:

```powershell
gowtree
gowtree -a -s -L 2 --icons
```

> **Windows SmartScreen (first run):** Windows may show a blue warning because the app is new and not yet code-signed. Click **More info** → **Run anyway**. This is normal for open-source releases without a paid certificate.

### Build from source (developers only)

```powershell
git clone https://github.com/Hosseinghorbani0/gowtree.git
cd gowtree
.\scripts\build-installer.ps1
# Output: release\gowtree-setup-1.4.0.exe
```

---

## 🧐 Why gowtree?

Windows ships with `tree`, but it feels stuck in 1995. **gowtree** gives you what modern developers expect:

| Feature | Windows `tree` | **gowtree** |
|---------|:--------------:|:-----------:|
| Colors & Unicode | ❌ | ✅ auto-detect |
| JSON output | ❌ | ✅ `-J` |
| Markdown / HTML | ❌ | ✅ `--markdown` / `--html` |
| Progress bar | ❌ | ✅ `-p` |
| Directory sizes | ❌ | ✅ `--du` |
| Regex filter | ❌ | ✅ `-R` |
| Nerd Font icons | ❌ | ✅ `--icons` |
| Clipboard copy | ❌ | ✅ `--clip` |
| YAML config | ❌ | ✅ `~/.gowtree.yaml` |
| Custom installer | ❌ | ✅ Inno Setup wizard |

---

## 📚 Examples

```powershell
# Basic tree
gowtree

# Hidden files, sizes, depth limit, icons
gowtree -a -s -L 2 --icons

# Only Go files, sorted by size (largest last)
gowtree -R "\.go$" --sort size -r --icons

# JSON for scripting
gowtree -J > tree.json

# Markdown for docs
gowtree --markdown --out TREE.md

# HTML report with folder sizes
gowtree --html --du --out report.html

# Copy to clipboard
gowtree --clip

# Hide files matched by the root .gitignore
gowtree --gitignore -L 3

# Use a custom ignore file
gowtree --ignore-file .\team.ignore

# Omit the trailing directory/file summary
gowtree --no-summary
```

---

## ⚙️ Flags

| Flag | Description |
|------|-------------|
| `-a` | Show hidden files (dot-files + Windows hidden attribute) |
| `-L <n>` | Max depth (0 = unlimited) |
| `-d` / `-f` | Directories only / files only |
| `-s` | Show file sizes |
| `-I <glob>` | Ignore pattern (repeatable) |
| `-R <regex>` | Filter by regular expression |
| `--sort` | `name`, `size`, `time`, or `none` |
| `-r` | Reverse sort |
| `--time` | Show time: `mod`, `change`, `create` |
| `--files-first` | List files before directories |
| `-l` | Follow symbolic links |
| `--icons` | Nerd Font icons |
| `-J` | JSON output |
| `--markdown` / `--html` | Export formats |
| `--du` | Cumulative directory sizes |
| `-p` | Progress bar |
| `--out <file>` | Write to file |
| `--clip` | Copy to clipboard |
| `--gitignore` | Load ignore patterns from `.gitignore` in the root |
| `--ignore-file` | Load additional ignore patterns from a custom file |
| `--no-summary` | Omit the directory/file summary in text output |
| `--color` | `auto`, `always`, `never` |
| `--charset` | `utf8` or `ascii` |
| `--config` | Path to YAML config |
| `--version` / `--author` | Info |
| `--no-credit` | Hide signature line |

---

## 🏗️ Project Structure

```
gowtree/
├── cmd/gowtree/          # Entry point
├── internal/
│   ├── app/              # CLI orchestration
│   ├── config/           # YAML config loader
│   ├── format/           # Size formatting
│   ├── output/           # Markdown, HTML, clipboard
│   ├── platform/         # Windows-specific helpers
│   ├── style/            # Colors, icons, theme
│   └── tree/             # Core tree engine
├── installer/            # Inno Setup wizard (Windows)
├── scripts/              # Build scripts
└── docs/                 # Translated READMEs
```

---

## 🛠️ Build the Windows Installer

Requirements: [Go 1.25+](https://go.dev/dl/) and optionally [Inno Setup 6](https://jrsoftware.org/isinfo.php)

```powershell
.\scripts\build-installer.ps1
# Output: gowtree.exe + installer\output\gowtree-setup-1.4.0.exe
```

---

## 📋 Config File

Save as `%USERPROFILE%\.gowtree.yaml`:

```yaml
color: auto
icons: true
sort: name
max_depth: 3
gitignore: true
no_summary: false
ignore_file: ""
ignore:
  - node_modules
  - .git
```

CLI flags always override config values.

`--gitignore` supports positive patterns from the root `.gitignore`; comments,
blank lines, and leading/trailing slashes are normalized. Git negation patterns
(`!pattern`) are rejected rather than silently misinterpreted.

Ignore patterns can target relative paths (`build/cache`) and recursive paths
(`**/*.tmp`).

---

## 🐛 Troubleshooting

### Windows SmartScreen blue warning

On first run, Windows shows **"Windows protected your PC"** because gowtree is not yet signed with a paid code-signing certificate. This is normal for new open-source apps.

**To install:** click **More info** → **Run anyway**.

We added a proper icon, publisher name, and version info to look professional. A full fix requires [Authenticode code signing](https://learn.microsoft.com/en-us/windows/win32/seccrypto/cryptography-tools) (~$100+/year). That is planned for a future release.

### `gowtree` is not recognized

Open a **new** terminal after install. Or manually add `%USERPROFILE%\bin` to PATH:

```powershell
[Environment]::SetEnvironmentVariable('Path', $env:Path + ';%USERPROFILE%\bin', 'User')
```

### Colors not showing

```powershell
gowtree --color always
```

Use Windows Terminal for best Unicode/icon support.

### Installer won't build

Install [Inno Setup 6](https://jrsoftware.org/isinfo.php), or use `.\install.bat` instead.

---

## 📖 Our Story

> **~20%** of this project was shaped with AI assistance (architecture, docs, installer polish).  
> **~80%** was written by hand — during **internet blackouts in Iran**, amid the conflict between Iran, the United States, and Israel.

This tool exists because when you're offline, you still need to understand your codebase. A fast, beautiful `tree` on Windows shouldn't depend on the network — or on outdated built-ins.

If that story resonates with you, ⭐ star the repo. It helps more than you think.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Ideas welcome: more icons, performance, translations.

---

## 🔗 Links

- **GitHub**: [hosseinghorbani0/gowtree](https://github.com/hosseinghorbani0/gowtree)
- **Releases**: [Download installer](https://github.com/hosseinghorbani0/gowtree/releases)
- **Issues**: [Report a bug](https://github.com/hosseinghorbani0/gowtree/issues)
- **Author**: [Hossein Ghorbani](https://github.com/hosseinghorbani0)

---

## 📄 License

MIT — see [LICENSE](LICENSE).

**Made with ❤️ by [Hossein Ghorbani](https://github.com/hosseinghorbani0)**
