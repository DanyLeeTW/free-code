# Claude Code CLI Build Guide

A comprehensive guide to building the Claude Code CLI from source.

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Build Commands](#build-commands)
4. [Build System Architecture](#build-system-architecture)
5. [Feature Flags System](#feature-flags-system)
6. [Build Output](#build-output)
7. [Development Workflow](#development-workflow)
8. [Troubleshooting](#troubleshooting)

---

## Overview

Claude Code CLI is built using **Bun's native bundler** with compile-to-binary capability. The build system transforms TypeScript/TSX source code into a standalone executable through a sophisticated feature-flag driven compilation process.

### Key Technologies

- **Runtime**: Bun >= 1.3.11
- **Language**: TypeScript with TSX (React components)
- **Bundler**: Bun's built-in bundler with bytecode compilation
- **Architecture**: ESM modules with tree-shaking

---

## Prerequisites

### Required Software

```bash
# Check Bun version (must be >= 1.3.11)
bun --version

# Install Bun if needed
curl -fsSL https://bun.sh/install | bash
```

### Environment Variables

```bash
# Required for runtime
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

## Build Commands

### Available npm Scripts

| Command | Description | Output |
|---------|-------------|--------|
| `bun run build` | Standard production build | `./cli` |
| `bun run compile` | Production build to dist | `./dist/cli` |
| `bun run build:dev` | Development build | `./cli-dev` |
| `bun run build:dev:full` | Dev build with all experimental features | `./cli-dev` |
| `bun run dev` | Direct development execution | Runs via Bun |

### Quick Start

```bash
# Clone and build in one command
curl -fsSL https://raw.githubusercontent.com/paoloanzn/claude-code/main/install.sh | bash

# Or manual build
git clone https://github.com/paoloanzn/claude-code.git
cd claude-code
bun install
bun run build
```

---

## Build System Architecture

### Build Script Location

```
scripts/build.ts
```

### Build Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                      BUILD PIPELINE                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. PREPARE                                                     │
│     ├── Parse CLI arguments (--compile, --dev, --feature)       │
│     ├── Read package.json for version                           │
│     └── Determine feature flags                                 │
│                                                                 │
│  2. CONFIGURE                                                   │
│     ├── Set output path (./cli or ./dist/cli)                   │
│     ├── Generate version string (with git SHA for dev builds)   │
│     ├── Define compile-time constants (MACRO.*)                 │
│     └── List external packages to exclude                       │
│                                                                 │
│  3. COMPILE                                                     │
│     ├── Bundle all TypeScript/TSX files                         │
│     ├── Apply tree-shaking for unused features                  │
│     ├── Minify and optimize                                     │
│     └── Generate bytecode                                       │
│                                                                 │
│  4. OUTPUT                                                      │
│     ├── Write executable binary                                 │
│     └── Set permissions (chmod 755)                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Core Build Command

The build script constructs and executes this Bun command:

```bash
bun build ./src/entrypoints/cli.tsx \
  --compile \              # Output as standalone binary
  --target bun \           # Target Bun runtime
  --format esm \           # ESM module format
  --outfile ./cli \        # Output path
  --minify \               # Minify code
  --bytecode \             # Compile to bytecode
  --packages bundle \      # Bundle all packages
  --conditions bun \       # Use Bun conditions
  --external @ant/* \      # Exclude @ant/* packages
  --feature=VOICE_MODE \   # Enable feature flags
  --define MACRO.VERSION="2.1.87"
```

### Compile-Time Defines

These values are injected at build time:

| Define | Description | Example Value |
|--------|-------------|---------------|
| `MACRO.VERSION` | CLI version string | `"2.1.87"` or `"2.1.87-dev.20260401.t123456.shaabc123"` |
| `MACRO.BUILD_TIME` | ISO timestamp | `"2026-04-01T12:34:56.789Z"` |
| `MACRO.PACKAGE_URL` | Package name | `"claude-code-source-snapshot"` |
| `MACRO.FEEDBACK_CHANNEL` | Feedback destination | `"github"` |
| `process.env.USER_TYPE` | User classification | `"external"` |

### External Packages (Not Bundled)

These packages are expected to be available at runtime:

```javascript
const externals = [
  '@ant/*',                    // Anthropic internal packages
  'audio-capture-napi',        // Native audio module
  'image-processor-napi',      // Native image processing
  'modifiers-napi',            // Native key modifiers
  'url-handler-napi',          // Native URL handling
]
```

---

## Feature Flags System

The build system uses **compile-time feature flags** for dead code elimination. Features are enabled via `--feature=FLAG_NAME` arguments.

### How Feature Flags Work

```typescript
// In source code
import { feature } from 'bun:bundle';

if (feature('VOICE_MODE')) {
  // This code is included only if VOICE_MODE is enabled
  enableVoiceMode();
}
```

### Default Features

| Flag | Description |
|------|-------------|
| `VOICE_MODE` | Enables voice input/output UI and dictation |

### Working Experimental Features

#### Interaction and UI

| Flag | Description |
|------|-------------|
| `AWAY_SUMMARY` | Away-from-keyboard summaries |
| `HISTORY_PICKER` | Interactive prompt history picker |
| `HOOK_PROMPTS` | Pass prompt text to hooks |
| `KAIROS_BRIEF` | Brief-only transcript layout |
| `MESSAGE_ACTIONS` | Message action entrypoints in UI |
| `TOKEN_BUDGET` | Token budget tracking and warnings |
| `ULTRAPLAN` | Enhanced planning mode |
| `ULTRATHINK` | Extra thinking-depth mode |

#### Agent and Memory

| Flag | Description |
|------|-------------|
| `AGENT_MEMORY_SNAPSHOT` | Custom-agent memory snapshots |
| `AGENT_TRIGGERS` | Local cron/trigger tools |
| `AGENT_TRIGGERS_REMOTE` | Remote trigger tool path |
| `BUILTIN_EXPLORE_PLAN_AGENTS` | Built-in explore/plan agents |
| `TEAMMEM` | Team-memory files support |
| `VERIFICATION_AGENT` | Verification-agent guidance |

#### Tools and Permissions

| Flag | Description |
|------|-------------|
| `BASH_CLASSIFIER` | Classifier-assisted bash permissions |
| `BRIDGE_MODE` | Remote Control / REPL bridge |
| `MCP_RICH_OUTPUT` | Richer MCP UI rendering |
| `TREE_SITTER_BASH` | Tree-sitter bash parser |

### Using Feature Flags in Build

```bash
# Single feature
bun run build --feature=ULTRAPLAN

# Multiple features
bun run build --feature=ULTRAPLAN --feature=TOKEN_BUDGET

# Dev build with all experimental features
bun run build:dev:full
```

### Full Experimental Features List

```javascript
const fullExperimentalFeatures = [
  'AGENT_MEMORY_SNAPSHOT',
  'AGENT_TRIGGERS',
  'AGENT_TRIGGERS_REMOTE',
  'AWAY_SUMMARY',
  'BASH_CLASSIFIER',
  'BRIDGE_MODE',
  'BUILTIN_EXPLORE_PLAN_AGENTS',
  'CACHED_MICROCOMPACT',
  'CCR_AUTO_CONNECT',
  'CCR_MIRROR',
  'CCR_REMOTE_SETUP',
  'COMPACTION_REMINDERS',
  'CONNECTOR_TEXT',
  'EXTRACT_MEMORIES',
  'HISTORY_PICKER',
  'HOOK_PROMPTS',
  'KAIROS_BRIEF',
  'KAIROS_CHANNELS',
  'LODESTONE',
  'MCP_RICH_OUTPUT',
  'MESSAGE_ACTIONS',
  'NATIVE_CLIPBOARD_IMAGE',
  'NEW_INIT',
  'POWERSHELL_AUTO_MODE',
  'PROMPT_CACHE_BREAK_DETECTION',
  'QUICK_SEARCH',
  'SHOT_STATS',
  'SKILL_IMPROVEMENT',
  'TEAMMEM',
  'TOKEN_BUDGET',
  'TREE_SITTER_BASH',
  'TREE_SITTER_BASH_SHADOW',
  'ULTRAPLAN',
  'ULTRATHINK',
  'UNATTENDED_RETRY',
  'VERIFICATION_AGENT',
  'VOICE_MODE',
]
```

---

## Build Output

### File Structure

```
project/
├── cli              # Production binary (standard build)
├── cli-dev          # Development binary (dev build)
└── dist/
    └── cli          # Production binary (compile script)
```

### Binary Properties

- **Format**: Standalone executable (compiled Bun bytecode)
- **Size**: ~800KB - 1MB (minified + bytecode)
- **Permissions**: 755 (executable)
- **Platform**: Matches build platform (macOS/Linux)

### Version Information

```bash
# Production build
./cli --version
# Output: 2.1.87 (Claude Code)

# Development build
./cli-dev --version
# Output: 2.1.87-dev.20260401.t123456.shaabc123 (Claude Code)
```

---

## Development Workflow

### Fast Development Iteration

```bash
# Run directly without compilation
bun run dev

# Or run specific entry point
bun run ./src/entrypoints/cli.tsx
```

### Building for Testing

```bash
# Quick dev build
bun run build:dev

# Test the binary
./cli-dev --version
./cli-dev
```

### Adding New Features

1. **Create feature-gated code**:
```typescript
// src/features/myFeature.ts
import { feature } from 'bun:bundle';

export function myFeature() {
  if (!feature('MY_FEATURE')) {
    throw new Error('MY_FEATURE not enabled');
  }
  // Feature implementation
}
```

2. **Add to feature list** in `scripts/build.ts`:
```typescript
const fullExperimentalFeatures = [
  // ... existing features
  'MY_FEATURE',
]
```

3. **Build with feature**:
```bash
bun run build --feature=MY_FEATURE
```

### Debugging Build Issues

```bash
# Check build script
cat scripts/build.ts

# Run build with verbose output
bun run build 2>&1 | tee build.log

# Check for missing dependencies
bun install
```

---

## Troubleshooting

### Common Issues

#### "Bun version mismatch"

```bash
# Check version
bun --version

# Upgrade Bun
bun upgrade
```

#### "Module not found" errors

```bash
# Reinstall dependencies
rm -rf node_modules bun.lockb
bun install
```

#### "Permission denied"

```bash
# Fix binary permissions
chmod +x ./cli
```

#### Feature flag not working

- Ensure flag is added to `fullExperimentalFeatures` array
- Check that code uses `feature('FLAG_NAME')` syntax
- Verify tree-shaking hasn't removed the code path

### Build Fails with Native Module Errors

Some features require native modules not available in external builds:

```bash
# Build without problematic features
bun run build  # Uses default features only

# Avoid features that require @ant/* packages
```

### Runtime Errors

If the binary crashes at runtime:

1. **Check API key**: `echo $ANTHROPIC_API_KEY`
2. **Check permissions**: `ls -la ./cli`
3. **Run with debug**: `DEBUG=* ./cli`

---

## Quick Reference

### Build Commands

```bash
bun run build              # Standard production build
bun run compile            # Build to ./dist/cli
bun run build:dev          # Dev build with version stamp
bun run build:dev:full     # Dev build with all features
bun run dev                # Run without compilation
```

### Feature Flag Usage

```bash
# Enable single feature
--feature=FLAG_NAME

# Enable multiple features
--feature=FLAG1 --feature=FLAG2

# Use full feature set
--feature-set=dev-full
```

### Environment Setup

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

## See Also

- [FEATURES.md](../FEATURES.md) - Complete feature flag documentation
- [README.md](../README.md) - Project overview and installation
- [scripts/build.ts](../scripts/build.ts) - Build script source
