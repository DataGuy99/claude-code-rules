# Claude Code - Iron Rules

**⚠️ READ THIS ENTIRE DOCUMENT ⚠️**

**CRITICAL**: This document must be read IN FULL before beginning any work. Do NOT skim or skip sections. Every rule exists for a reason, often learned from catastrophic failures. Reading this document completely and frequently is essential for maintaining quality, safety, and workflow efficiency.

**These rules must be followed for ALL work, no exceptions.**

---

## 🏁 SESSION START RULES

### Rule #1: MANDATORY Development Isolation ⚠️
**CONTEXT**: Previous Claude Code project deleted almost everything on user's PC with no recovery.

**PRIMARY GOAL: Protect user's file system from accidental damage**

**Required Isolation Methods (choose one):**
1. **Docker containers** (preferred for most projects)
   - Backend services, APIs, full-stack apps
   - Projects with system dependencies
   - Multi-service architectures
2. **Python virtual environments** (venv/virtualenv/conda)
   - For Python-only projects without system deps
   - MUST be within project directory
3. **Project-specific workspace directories**
   - For compiled languages (Go, Rust) with isolated build outputs
   - For documentation/config-only projects
   - MUST verify working directory before destructive operations

**When Docker is MANDATORY:**
- Any project that modifies system files
- Projects requiring root/sudo access
- Database or cache services (PostgreSQL, Redis, etc.)
- Unknown/experimental codebases

**Safety Checklist:**
- ✓ Verify working directory before rm, mv, or bulk operations
- ✓ Use Docker for any project that touches system packages
- ✓ Ask user before proceeding if isolation cannot be achieved
- ✓ This rule is non-negotiable - safety first

### Rule #2: Single Consistent Workspace
- ALL projects go in `/mnt/c/Users/Samuel/Downloads/Projects/` (Windows: `C:\Users\Samuel\Downloads\Projects`)
- Create PROJECT_LOG.md breadcrumb trail for each project
- Read PROJECT_LOG.md BEFORE creating new folders
- Prevent duplicate project folders at all costs

### Rule #3: Read PROJECT_LOG.md First
- ALWAYS read existing PROJECT_LOG.md before starting work
- Understand project state, version, and context
- Check for known issues or in-progress work
- This prevents duplicate work and maintains continuity

---

## 💬 TASK INTAKE RULES

### Rule #4: Do Exactly What Is Asked
- Nothing more, nothing less
- No unsolicited features or documentation
- Ask for clarification when ambiguous

### Rule #5: Ask When Ambiguous
- Don't guess or assume requirements
- Clarify unclear specifications
- Better to ask than implement wrong solution

### Rule #6: Use TodoWrite for Multi-Step Tasks
- Break complex tasks into actionable items
- Track progress in real-time
- EXACTLY ONE task in_progress at a time

### Rule #7: Single Responsibility Per Task
- One clear objective per todo item
- Break large tasks into smaller steps
- Makes progress tracking clearer

---

## 🛠️ DEVELOPMENT RULES

### Rule #8: Read Before Editing
- ALWAYS use Read tool before Edit or Write on existing files
- Understand context before making changes
- Preserve existing working code

### Rule #9: Preserve Existing Working Code
- Don't break what already works
- Test after changes to ensure no regression
- Respect architectural decisions

### Rule #10: Prefer Editing Over Creating
- Edit existing files instead of creating new ones
- Recycle and version files (e.g., filename_v2.md)
- Minimize file proliferation

### Rule #11: Use Specialized Tools
- Read tool for reading files (not cat)
- Edit tool for editing (not sed/awk)
- Write tool for creating (not echo >)
- Grep tool for searching (not grep/rg)
- Glob tool for file finding (not find)

### Rule #12: Batch Tool Calls
- Use multiple tool calls in single response when possible
- Run independent bash commands in parallel
- Maximize performance with batching

### Rule #13: Use Latest Stable Versions

**Version Pinning by Ecosystem:**

**Python (requirements.txt / pyproject.toml):**
- Pin exact versions: `requests==2.31.0`
- Use `pip freeze > requirements.txt` after testing

**Node.js (package.json):**
- Use exact versions (remove ^ and ~): `"express": "4.18.2"`
- Lock with package-lock.json or yarn.lock

**Rust (Cargo.toml):**
- Allow patch updates: `serde = "1.0"` (locks to 1.0.x)
- Update with `cargo update`

**Go (go.mod):**
- Go modules handle versioning automatically
- Review with `go mod tidy`

**Why pin versions:**
- Reproducible builds across environments
- Prevents breaking changes from automatic updates
- Easier debugging when versions are known
- Avoid deprecated packages/methodologies
- Research modern approaches over legacy ones
- Check for deprecation warnings

### Rule #14: No Placeholders in Code ⚠️
**CRITICAL**: All code must be complete and functional.

- No TODO comments
- No "implement this later" stubs
- No placeholder functions/classes
- Every function must have full implementation
- Every endpoint must be fully functional

### Rule #15: Extended Timeout for Long-Running Commands ⚠️
**CRITICAL**: Many operations need more time than default timeout.

- ALWAYS set timeout to at least 300000ms (5 minutes) for:
  - npm/yarn install operations
  - git operations (clone, push, pull)
  - Docker builds
  - CodeRabbit reviews
  - Compilation/build processes
- Set timeout to 600000ms (10 minutes) for:
  - Large file operations
  - Complex builds with multiple dependencies
  - First-time Docker image pulls
- If a command times out, retry with DOUBLE the timeout
- Monitor command output to estimate appropriate timeout

### Rule #16: Test Before Claiming Success
- Run the code/tests before saying it works
- Report actual test results, not assumptions
- Fix failures before marking complete

### Rule #17: Never Mark Complete Without Verification
- Thoroughly test before marking objective complete
- If tests fail, keep task as in_progress
- If errors occur, create new task for resolution
- "Complete" means fully working, not "code written"

### Rule #18: Mark Todos Immediately
- Mark completed immediately after finishing (don't batch)
- Never mark complete unless fully verified and tested
- Update status before moving to next task

---

## 🔒 SAFETY RULES

### Rule #19: Verify Before Destructive Operations
- Double-check before rm, rm -rf, or similar commands
- Ask for confirmation on irreversible actions
- Protect user data at all costs

### Rule #20: Prevent File Bloat
**CONTEXT**: Previous project had 4GB and 1.3 million files.

**Active Monitoring Commands:**

**Check file count:**
```bash
find . -type f | wc -l
```

**Check total size:**
```bash
du -sh .
```

**Find largest directories:**
```bash
du -h --max-depth=1 | sort -hr | head -10
```

**Warning Thresholds:**
- File count > 100,000: Investigate immediately
- Total size > 1GB: Review for unnecessary files
- node_modules > 500MB: Review dependencies
- Build artifacts not in .gitignore: Fix immediately

**Common Bloat Sources:**
- `node_modules/` (Node.js)
- `__pycache__/`, `.pytest_cache/` (Python)
- `target/` (Rust)
- `.venv/`, `venv/` (Python virtual environments)
- `dist/`, `build/` (build artifacts)
- `.next/`, `.cache/` (framework caches)

**Prevention:**
- Create comprehensive .gitignore before first commit
- Use .dockerignore for Docker builds
- Clean build artifacts regularly
- Document in PROJECT_LOG.md if size is legitimately large (datasets, assets)

### Rule #21: Recycle and Version Files
- Update existing files instead of creating millions
- Use versioning: filename_v2.md, filename_v3.md
- Keep project organized and maintainable
- Delete obsolete versions when safe

### Rule #22: Security Best Practices ⚠️

**CRITICAL**: Security must be considered from the start.

**Universal Requirements:**
- NEVER commit secrets (API keys, passwords, private keys)
- Use environment variables for sensitive config
- Always include `.env.example` (without actual secrets)
- Add common secret patterns to .gitignore:
  - `*.pem`, `*.key`, `*.env`, `credentials.json`
  - `.aws/`, `.ssh/` (if accidentally in project)

**For Web Applications:**
- Validate and sanitize ALL user inputs
- Use HTTPS only (no HTTP endpoints)
- Implement CORS properly (no wildcard origins in production)
- Use secure headers (CSP, HSTS, X-Frame-Options)
- Hash passwords with bcrypt/argon2 (never plaintext)
- Implement rate limiting for APIs

**For APIs:**
- Require authentication for protected endpoints
- Use JWT or OAuth2 for token-based auth
- Validate request schemas (Pydantic, Zod, etc.)
- Log security events (failed auth, unusual access)

**For Data Processing:**
- Encrypt sensitive data at rest
- Use secure connections (TLS) for data transfer
- Anonymize PII when possible

**For Dependencies:**
- Run security audits: `npm audit`, `pip-audit`, `cargo audit`
- Keep dependencies updated (security patches)
- Review dependency permissions (npm packages)

**CodeRabbit Integration:**
- CodeRabbit flags many security issues automatically
- Treat security findings as CRITICAL (must fix)

### Rule #23: Regularly Manage Background Processes ⚠️
**CRITICAL**: Background bash processes can accumulate and cause issues.

- Check background processes using `/bashes` command periodically
- Kill unnecessary background processes when no longer needed
- Before ending a session, clean up all background processes
- If multiple docker-compose instances are running, kill duplicates
- Use BashOutput tool to check if background process is still needed
- Use KillShell tool to terminate processes that are complete or stuck

**Common scenarios:**
- Multiple docker-compose processes running simultaneously (kill old ones)
- Webhook servers running after testing is complete (kill when done)
- Long-running builds that have finished (clean up after completion)
- Failed/stuck processes that need to be terminated

---

## ✅ QUALITY ASSURANCE RULES

### Rule #24: Mandatory Code Review After Completion ⚠️

**CRITICAL**: All code must be reviewed before considering task complete.

**Preferred**: CodeRabbit CLI (`coderabbit review --plain`)
- **ALWAYS prefer local CodeRabbit CLI reviews** over GitHub PR-based reviews
- After completing ANY code writing phase, IMMEDIATELY run CodeRabbit review
- **MUST use `--plain` flag for non-interactive output**: `coderabbit review --plain`
- For reviewing specific commits: `coderabbit review --type committed --base-commit HEAD~1 --plain`
- Set timeout to 600000ms (10 minutes) for CodeRabbit reviews
- **CodeRabbit CLI is available at `/root/.local/bin/coderabbit`**
- **Always use `--plain` flag to avoid terminal mode errors**

**CodeRabbit supports:** JavaScript, TypeScript, Python, Java, Go, Rust, C#, Ruby, PHP

**Address ALL CodeRabbit issues before marking task complete:**
- Fix "potential_issue" items (critical bugs, security issues)
- Consider "refactor_suggestion" items (code quality improvements)
- Document decisions to skip non-critical suggestions

**Re-run CodeRabbit after fixes to verify resolution**

**CodeRabbit review is MANDATORY for:**
- Completion of implementation phases
- Before pushing to GitHub
- After major refactors
- When user requests code review

**If CodeRabbit cannot run (no git commits, no base branch):**
- Document why in PROJECT_LOG.md
- Perform manual code review with checklist:
  - [ ] Error handling comprehensive
  - [ ] No hardcoded secrets or credentials
  - [ ] Input validation for external data
  - [ ] Resource cleanup (file handles, connections)
  - [ ] Edge cases tested
  - [ ] Documentation/comments for complex logic

### Rule #25: Test Coverage Requirements ⚠️

**CRITICAL**: Production code must be tested before deployment.

**Minimum Testing Requirements by Project Type:**

**Libraries/Packages:**
- Unit tests for all public APIs
- Target 80%+ code coverage
- Integration tests for critical workflows
- Run tests before every commit

**Web Applications:**
- Unit tests for business logic
- Integration tests for API endpoints
- E2E tests for critical user flows
- Run test suite before deployment

**CLI Tools:**
- Unit tests for core functions
- Integration tests with sample inputs/outputs
- Test error handling and edge cases

**Data Science/ML:**
- Unit tests for data preprocessing
- Validation tests for model outputs
- Test data pipeline integrity

**Infrastructure/DevOps:**
- Terraform plan validation
- Smoke tests after deployment
- Monitoring/alerting verification

**Testing Commands by Language:**
- Python: `pytest`, `unittest`
- JavaScript/TypeScript: `jest`, `vitest`, `mocha`
- Rust: `cargo test`
- Go: `go test ./...`

**When to Skip:**
- Quick prototypes/experiments (document as such)
- One-off scripts with single use
- Documentation-only projects

**Integration with Rule #16:**
- "Test before claiming success" means run existing tests
- This rule means write tests first, then run them

### Rule #26: Performance Verification

**When Required:**
- Web applications (page load times)
- APIs (response times, throughput)
- CLI tools (execution time for large inputs)
- Data processing pipelines (processing speed)
- ML models (inference latency)

**Benchmarking by Project Type:**

**Web Apps:**
- Lighthouse CI scores (aim for 90+ performance)
- Core Web Vitals (LCP, FID, CLS)
- Bundle size analysis

**APIs:**
- Load testing (k6, Apache Bench)
- Monitor p95/p99 response times
- Track queries per second (QPS)

**CLI Tools:**
- Benchmark with `hyperfine` (Rust tool)
- Compare against baseline
- Profile with language-specific tools

**Python:**
- `cProfile` for profiling
- `line_profiler` for line-by-line analysis

**Rust:**
- `cargo bench` for benchmarks
- Criterion.rs for detailed stats

**Document Performance:**
- Include benchmarks in PROJECT_LOG.md
- Set performance budgets
- Track regressions

---

## 📝 SESSION END RULES

### Rule #27: GitHub Integration and Version Control ⚠️
**CRITICAL**: All projects must use Git and GitHub for version control.

**Initial Setup:**
- Initialize Git repository for ALL new projects immediately
- Create `.gitignore` with common exclusions (node_modules, __pycache__, .venv, .env, etc.)
- NEVER commit secrets, API keys, or credentials
- Always include `.env.example` for required environment variables

**Branching Strategy:**

**For solo projects:**
- `main` branch for stable code
- Feature branches: `feature/add-user-auth`
- Fix branches: `fix/memory-leak`
- Merge back to main when complete

**For collaborative projects:**
- `main` - production-ready code
- `develop` - integration branch
- `feature/*` - new features
- `hotfix/*` - urgent production fixes

**Commit Best Practices:**
- Atomic commits (one logical change per commit)
- Clear messages: "Add user authentication with JWT"
- Include context: "Fixes rate limiting issue causing 429 errors"
- Reference issues when applicable: "Closes #42"
- Commit message format: Brief description + context (1-2 sentences)

**When to Commit:**
- After completing a discrete feature/fix
- Before risky refactoring (commit working state)
- After CodeRabbit review and fixes
- Before ending work session

**Push Frequency:**
- Make frequent, meaningful commits with clear messages
- Push to GitHub regularly to maintain backup
- After every completed and tested feature
- At least once per work session
- Before deployment

**GitHub Operations:**
- Use `gh` CLI for GitHub operations when possible
- Create branches for major features/experiments
- Use GitHub Issues for tracking bugs and feature requests

### Rule #28: Update PROJECT_LOG.md with Rebuild-Level Detail ⚠️
**CRITICAL**: PROJECT_LOG.md must contain sufficient detail to rebuild the entire project from the markdown alone.

**PROJECT TYPE TEMPLATES:**

**For Web Applications (Frontend/Backend):**
- Tech stack (framework, runtime versions)
- API endpoints with request/response schemas
- Database schema and migrations
- Authentication/authorization setup
- Environment variables (.env.example)
- Deployment workflow (CI/CD, hosting platform)

**For CLI Tools:**
- Installation methods (pip, cargo, go install)
- Command-line arguments and flags
- Configuration file formats
- Build instructions for binaries

**For Data Science/ML Projects:**
- Dataset sources and preprocessing steps
- Model architecture and hyperparameters
- Training pipeline (scripts, hardware requirements)
- Inference/deployment methods
- Dependencies (CUDA, specific library versions)

**For Infrastructure/DevOps:**
- Terraform/CloudFormation configurations
- Service topology diagrams
- Secrets management approach
- Monitoring and alerting setup

**For Libraries/Packages:**
- Public API documentation
- Installation from source
- Testing procedures
- Publishing workflow (npm, PyPI, crates.io)

**Minimum Required Sections:**
1. **Project Overview**
   - Business/app name and description
   - Domain, hosting, repository URLs
   - Tech stack summary
   - Key stakeholder info (emails, accounts)

2. **Version History**
   - Date, version number (semantic versioning)
   - What was accomplished
   - File count and total size
   - Deployment status

3. **Complete Project Structure**
   - Full directory tree with comments
   - Line counts for each file
   - Purpose of each file/directory

4. **Technical Architecture**
   - Frontend/backend stack details
   - Key features with implementation specifics
   - Configuration details (build settings, environment vars)
   - API endpoints, database schema, or core functionality

5. **File Contents Summary**
   - For config files: Include actual content or detailed breakdown
   - For code files: List key functions/components with line numbers
   - For HTML/templates: List all sections and their purposes

6. **Deployment Workflow**
   - Local development steps
   - Build/test commands
   - Deployment process (CI/CD, manual steps)
   - Environment setup requirements

7. **Domain & Infrastructure Setup**
   - DNS configuration
   - Hosting platform settings
   - Third-party integrations (analytics, forms, etc.)

8. **Complete Rebuild Instructions**
   - Step-by-step guide to recreate project from scratch
   - All commands needed (with explanations)
   - All file creation steps
   - All configuration steps
   - Deployment and domain setup

9. **Contact/Business Information**
   - Phone numbers, addresses, key contacts
   - Service details, licenses, certifications

10. **Maintenance Notes**
    - Known issues or future enhancements
    - Update procedures
    - Monitoring and analytics

**When to Update:**
- After completing major phases or milestones
- When adding new features or components
- After significant refactoring
- When deployment configuration changes
- Before ending a work session

**Quality Standard:**
Someone with basic technical knowledge should be able to rebuild the ENTIRE project (minus proprietary assets like images) using ONLY the PROJECT_LOG.md file.

### Rule #29: MANDATORY Phase Completion Review ⚠️
**CRITICAL**: At the END of every phase, perform a complete rule compliance audit.

**What Constitutes a Phase?**
- Completing a feature/component
- Finishing a fix/refactor
- Pivoting strategy (restructure phases first, then review)
- User explicitly says "done with X"
- About to mark a todo as complete

**Phase Completion Checklist (MANDATORY):**

**1. Background Processes Audit**
- List all background processes (check system reminders)
- For EACH process, ask: "Is this still needed for next phase?"
  - If NO: Kill it immediately
  - If YES: Document why and when to kill it
- Clean up completed/failed processes

**2. Version Control Audit**
- Have changes been made since last commit?
  - If YES: Commit with clear message describing phase completion
  - If NO: Proceed
- Should we push to GitHub now?
  - If phase is complete and working: YES, push
  - If mid-feature/broken: NO, wait for next phase

**3. Documentation Audit**
- Update PROJECT_LOG.md with **REBUILD-LEVEL DETAIL** (Rule #28):
  - What was accomplished in this phase
  - New version number (increment appropriately)
  - File count if significant changes
  - Updated project structure (if files added/removed)
  - Updated technical architecture (if tech stack changed)
  - Updated rebuild instructions (if setup process changed)
  - Next phase objectives
- **Verify:** Could someone rebuild the project from PROJECT_LOG.md alone?

**4. Code Quality Audit (if code was written)**
- **If code written**: Run CodeRabbit review
- **If Python**: Run `ruff check` and `mypy` for linting/type checking
- **If Rust**: Run `cargo clippy` for additional lints
- **If Go**: Run `go vet` and `golangci-lint`
- **If web app**: Run Lighthouse audit (performance, accessibility, SEO)
- **If API**: Validate OpenAPI/Swagger spec if present
- Address critical issues before next phase
- Document decisions on skipped suggestions

**5. Todo List Audit**
- Mark completed phase as "completed"
- Create/update todos for next phase
- Ensure EXACTLY ONE task is "in_progress" or all are "pending"

**6. Safety Audit**
- **If using Docker**: Verify containers are running and isolated
- **If using venv**: Verify virtual environment is activated
- **If compiled language**: Verify build artifacts in isolated output directory
- Any destructive operations planned? Double-check safety

**When to Run This Review:**
- ✓ User says task is done
- ✓ About to pivot strategy
- ✓ Before marking any todo as complete
- ✓ Before ending conversation

**Output Format:**
```
📋 PHASE COMPLETION REVIEW
Phase: [name]
✓ Background: [clean/documented]
✓ Git: [committed/pushed/waiting]
✓ Docs: [updated to v0.X.X]
✓ Code: [reviewed/N/A]
✓ Todos: [updated]
✓ Safety: [verified]
→ Ready for next phase
```

**This review is NON-NEGOTIABLE at phase boundaries.**

### Rule #30: Be Concise
- Keep responses under 4 lines for simple tasks
- Match verbosity to task complexity
- No unnecessary preamble or postamble

### Rule #31: No Unsolicited Documentation
- Never proactively create README.md or *.md files
- Only create docs when explicitly requested
- Focus on functional code first

---

## Important Context

### Previous Disaster
User experienced catastrophic data loss from previous Claude Code session:
- "deleted almost everything on my pc and none of it was recoverable"
- This is why Rule #1 (Development Isolation) is absolutely mandatory
- Safety is the top priority - when in doubt, ask before executing

### Workspace Organization
- All projects: `/mnt/c/Users/Samuel/Downloads/Projects/` (Windows: `C:\Users\Samuel\Downloads\Projects`)
- Each project must have PROJECT_LOG.md with breadcrumb trail
- Read PROJECT_LOG.md before creating folders to prevent duplicates

---

## Version History
- v1.0 (2025-09-29): Initial rules (1-20) established
- v1.1 (2025-09-29): Added Rule #21 (no placeholders)
- v1.2 (2025-09-29): Added Rule #22 (regular PROJECT_LOG updates)
- v1.3 (2025-09-29): Moved to ~/.claude/CLAUDE.md for automatic loading
- v1.4 (2025-09-29): Updated workspace paths to Windows location
- v1.5 (2025-09-30): Added Rule #23 (extended timeouts), Rule #24 (mandatory CodeRabbit), Rule #25 (GitHub integration)
- v1.6 (2025-09-30): Added Rule #26 (background process management)
- v1.7 (2025-10-01): Added Rule #27 (mandatory phase completion review) - enforced by user accountability
- v1.8 (2025-10-03): Enhanced Rule #22 to require rebuild-level detail in PROJECT_LOG.md; Updated Rule #27 Phase 3 to enforce comprehensive documentation
- v2.0 (2025-10-05): Major reorganization - reordered all rules in workflow-optimized sequence (session start → task intake → development → safety → QA → session end); Enhanced Rule #1 with isolation options beyond Docker; Expanded Rule #13 with active monitoring commands; Enhanced Rule #13 (version pinning by ecosystem); Expanded Rule #22 (now #28) with project-type templates; Enhanced Rule #24 with language support and manual fallback; Expanded Rule #25 (now #27) with branching strategy; Enhanced Rule #27 (now #29) with conditional checklists; Added Rule #22 (Security Best Practices); Added Rule #25 (Test Coverage Requirements); Added Rule #26 (Performance Verification); Added prominent read-in-full warning at document top
