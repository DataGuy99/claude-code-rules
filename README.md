# Claude Code - Iron Rules

**Comprehensive workflow rules for Claude Code development across all project types**

## Overview

This repository contains the complete Iron Rules documentation for Claude Code - a comprehensive set of 31 workflow-optimized rules designed to ensure quality, safety, and efficiency across all development projects.

These rules were developed through real-world experience, including learning from catastrophic failures, and are organized to follow the natural development workflow from session start to completion.

## Quick Start

1. **Copy to your Claude Code configuration:**
   ```bash
   cp CLAUDE.md ~/.claude/CLAUDE.md
   ```

2. **Read the entire document** - This is non-negotiable. Every rule exists for a reason.

3. **Follow the workflow sequence:**
   - 🏁 Session Start Rules (1-3)
   - 💬 Task Intake Rules (4-7)
   - 🛠️ Development Rules (8-18)
   - 🔒 Safety Rules (19-23)
   - ✅ Quality Assurance Rules (24-26)
   - 📝 Session End Rules (27-31)

## Key Features

### Safety-First Approach
- **Rule #1**: Mandatory development isolation (learned from catastrophic data loss)
- **Rule #19**: Verify before destructive operations
- **Rule #20**: Prevent file bloat (learned from 1.3M file disaster)
- **Rule #22**: Security best practices across all project types

### Quality Assurance
- **Rule #24**: Mandatory CodeRabbit review after code completion
- **Rule #25**: Test coverage requirements by project type
- **Rule #26**: Performance verification and benchmarking
- **Rule #29**: Comprehensive phase completion review

### Workflow Optimization
- **Rule #6**: TodoWrite for multi-step task tracking
- **Rule #12**: Batch tool calls for performance
- **Rule #15**: Extended timeouts for long-running commands
- **Rule #27**: GitHub integration and version control strategy

### Documentation Excellence
- **Rule #28**: PROJECT_LOG.md with rebuild-level detail
- Includes project-type templates for:
  - Web Applications (Frontend/Backend)
  - CLI Tools
  - Data Science/ML Projects
  - Infrastructure/DevOps
  - Libraries/Packages

## Rule Categories

### 🏁 Session Start (Rules 1-3)
- Development isolation and safety
- Workspace organization
- Reading existing project context

### 💬 Task Intake (Rules 4-7)
- Understanding requirements
- Task planning and breakdown
- Todo list management

### 🛠️ Development (Rules 8-18)
- Code editing best practices
- Tool usage optimization
- Version management
- Testing and verification

### 🔒 Safety (Rules 19-23)
- File system protection
- Security best practices
- Process management

### ✅ Quality Assurance (Rules 24-26)
- Code review requirements
- Test coverage standards
- Performance benchmarking

### 📝 Session End (Rules 27-31)
- Version control and commits
- Documentation updates
- Phase completion review
- Communication standards

## Version History

- **v2.0 (2025-10-05)**: Major reorganization with workflow-optimized sequence, added security/testing/performance rules
- **v1.8 (2025-10-03)**: Enhanced PROJECT_LOG.md requirements
- **v1.7 (2025-10-01)**: Added phase completion review
- **v1.6 (2025-09-30)**: Added background process management
- **v1.5 (2025-09-30)**: Added extended timeouts, CodeRabbit, GitHub integration
- **v1.0-1.4 (2025-09-29)**: Initial rules and workspace setup

## Contributing

These rules are based on real-world experience with Claude Code. If you have suggestions for improvements or new rules based on lessons learned, please open an issue or pull request.

## License

MIT License - Feel free to use and adapt these rules for your own Claude Code workflows.

## Important Context

### Previous Disaster
The mandatory isolation rule (Rule #1) exists because a previous Claude Code session "deleted almost everything on my pc and none of it was recoverable." Safety is the absolute top priority.

### Philosophy
- **Do exactly what is asked** - nothing more, nothing less
- **Safety first** - when in doubt, ask before executing
- **Quality over speed** - complete means fully working and tested
- **Document for rebuilding** - PROJECT_LOG.md should enable complete reconstruction

---

**⚠️ READ THE ENTIRE CLAUDE.md FILE ⚠️**

Do not skim. Every rule exists for a reason, often learned from catastrophic failures.
