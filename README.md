# Crane Plugin

Development tools and guidance for the Crane Diamond framework. Available for both Claude Code and OpenCode.

## Features

### Skills

- **crane-architecture** - Core patterns: Facet-Target-Repo, Storage Slots, Guard Functions, DFPkg
- **crane-testing** - TestBase pattern, Behavior libraries, Handler pattern, invariant testing
- **crane-deployment** - CREATE3, DiamondPackageCallBackFactory, FactoryService
- **crane-code-style** - Section headers, imports, naming conventions, viaIR prohibition
- **crane-natspec** - NatSpec standards, AsciiDoc include-tags, custom tags, cast commands

### Commands

- `/crane:new-facet <name>` - Generate Facet + Target + Repo + Interface scaffold
- `/crane:new-test <name>` - Generate TestBase + Behavior library + test spec
- `/crane:new-dfpkg <name>` - Generate Diamond Factory Package
- `/crane:check-natspec [file]` - Validate NatSpec documentation
- `/crane:check-style [file]` - Validate code style conventions

### Agents

- **crane-reviewer** - Review code for Crane conventions
- **crane-test-generator** - Generate tests following Crane patterns

## Installation

### Claude Code

If you have Crane as a submodule at `lib/crane/`:

```bash
/plugin marketplace add ./lib/crane
/plugin install crane@crane-plugins
```

### OpenCode

Use the installation script to add the plugin to your OpenCode configuration:

```bash
# Global installation (symlinks to ~/.config/opencode/)
./lib/crane/scripts/install-opencode-plugin.sh

# Project-local installation (copies to .opencode/)
./lib/crane/scripts/install-opencode-plugin.sh --local

# Uninstall
./lib/crane/scripts/install-opencode-plugin.sh --uninstall
```

Options:
- `--global` - Install to `~/.config/opencode/` (user-wide, default)
- `--local` - Install to `.opencode/` in current directory (project-local)
- `--link` - Create symlinks instead of copying (default for --global)
- `--copy` - Copy files instead of symlinking
- `--uninstall` - Remove the installed plugin

## Usage

Skills activate automatically when you ask about relevant topics:

- "How do I create a new facet?"
- "What's the storage slot pattern?"
- "How do I write a TestBase?"

Commands are invoked explicitly:

**Claude Code:**
```
/crane:new-facet MyFeature
/crane:check-natspec contracts/MyContract.sol
```

**OpenCode:**
```
/new-facet MyFeature
/check-natspec contracts/MyContract.sol
```

## Requirements

- Claude Code CLI or OpenCode CLI
- Foundry (for generated code compilation)
- Solidity 0.8.30+

## License

MIT
