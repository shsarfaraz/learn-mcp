
# Step 00 - Readiness Check

## Tool versions (27 December 2026)

| Tool | Version |
| --- | --- |
| Node.js | v26.15.1 |
| npm | 11.21.3 |
| Git | 2.56.1.windows.2 |
| Cloudflare CLI (cf) | 1.4.0 |

## Check results

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Partial | Step 00 README - Git/GitHub section |
| 2. Terminal | Partial | Step 00 README - Terminal section |
| 3. Reading TypeScript | Yes | Step 00 README - TypeScript section |
| 4. HTTP, JSON and APIs | Yes | Step 00 README - HTTP/API section |
| 5. SQL basics | Yes | Step 00 README - SQL section |
| 6. Keeping secrets safe | Yes | Step 00 README - Secrets section |
| 7. Working with Claude in a Claude project | No, in progress | Step 00 README - Claude Project section |

## Learner progress

### 1. Git and GitHub

- Fork: https://github.com/shsarfaraz/learn-mcp
- Original repository: https://github.com/panaversity/learn-mcp
- Verified origin and upstream remotes, and ran `git status`.
- Committed and pushed an earlier version of NOTES.md using the CLI.
- Verified that commit in GitHub Desktop History.
- Pending: commit, tag (`step-00-done`) and push using GitHub Desktop.

### 2. Terminal

- Ran the version commands for Node.js, npm, Git and cf (`npx cf --version`).
- Navigated project directories using CMD and PowerShell.
- CMD: `set STOCKROOM_ENV=dev`, then `echo %STOCKROOM_ENV%`.
- PowerShell: `$env:STOCKROOM_ENV = "dev"` printed `dev`; a new independent window printed nothing.
- Open: Step 00 asks for Node.js 24 LTS (24.22.1 or later). I have v26.15.1.

### 3. Reading TypeScript

- Completed the `checkStock` quiz: 3/3.
- Practised function types, Zod validation, async/await and HTTP error handling.

### 4. HTTP, JSON and APIs

- Ran `curl.exe -i https://api.github.com/repos/panaversity/learn-mcp`.
- An earlier request returned 403 (rate limit). A retry returned 200 OK.
- `Content-Type: application/json; charset=utf-8`
- `default_branch`: `main`
- A repository that does not exist returns 404 Not Found.

### 5. SQL basics

- Official JOIN, WHERE and GROUP BY test: 3/3 (Karachi Foods, 500).
- Primary key: `customers.id`. Foreign key: `orders.customer_id`.

### 6. Keeping secrets safe

- Verified the `.dev.vars` and `.env` entries in `.gitignore`.
- Official test: 3/4 on the first try. Corrected the production command to `cf workers secrets update NEON_URL`.
- `.gitignore` does not remove an already committed secret. Rotate the key first.

### 7. Working with Claude in a Claude project

- Done: created the project and saved instructions (never commit or push; ask before modifying files or settings).
- Pending: local repository connection, GitHub fork connection, bootcamp skills installation, `work-checker` and `practice-questions` self-tests, permission and plan verification.

## Reflection

**What I learned:** Git and GitHub basics, terminal commands, environment variables, TypeScript fundamentals, HTTP and JSON, basic SQL and secrets management. I also learned how to set Claude project instructions that protect my repository.

**What was hard:** The difference between PowerShell and CMD, especially how environment variables are set and read.

**What I will learn next:** Finish the Claude project setup, verify the bootcamp skills, complete the GitHub Desktop commit and tag, and start practical MCP development.
