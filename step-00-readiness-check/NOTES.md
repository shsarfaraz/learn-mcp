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
| 1. Git and GitHub | Yes | Step 00 README - Git/GitHub section |
| 2. Terminal | Yes | Step 00 README - Terminal section |
| 3. Reading TypeScript | Yes | Step 00 README - TypeScript section |
| 4. HTTP, JSON and APIs | Yes | Step 00 README - HTTP/API section |
| 5. SQL basics | Yes | Step 00 README - SQL section |
| 6. Keeping secrets safe | Yes | Step 00 README - Secrets section |
| 7. Working with Claude in a Claude project | Yes (with OpenCode) | Step 00 README - Claude Project section |

## Learner progress

### 1. Git and GitHub

- Fork: https://github.com/shsarfaraz/learn-mcp
- Original repository: https://github.com/panaversity/learn-mcp
- Verified `origin` (my fork) and `upstream` remotes.
- Committed with GitHub Desktop (`7970081`, `3b901ae`) and pushed to my fork.
- Tag `step-00-done` is on my fork and points to `7970081`, the first notes commit. I have asked my instructor about it.

### 2. Terminal

- Ran the version commands for Node.js, npm, Git and cf (`npx cf --version`).
- Navigated project directories using CMD and PowerShell.
- CMD: `set STOCKROOM_ENV=dev`, then `echo %STOCKROOM_ENV%`.
- PowerShell: `$env:STOCKROOM_ENV = "dev"` printed `dev`; a new independent window printed nothing.
- My instructor confirmed that the Node.js version does not matter (I have v26.15.1).
- The versions above are from Windows. WSL has Git but no Node.js or npm yet.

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

My instructor suggested OpenCode for this check. I used it in WSL (v2.6.7).

- Set global permission rules: file edits and shell commands require approval, while the tested direct commit and push commands were denied.
- `git commit --dry-run` and `git push --dry-run` were both denied.
- A file edit asked for approval. I rejected it and no file was created.
- `AGENTS.md` was loaded and says not to commit or push.
- In Plan mode, the `build-mcp-server` skill loaded and recommended a remote streamable HTTP server, because Claude and ChatGPT both reach it at a hosted URL.
- Access report: the working folder is my repo; no accounts were accessed. It listed `/tmp/opencode` as approved for external access. Saved GitHub sign-ins in WSL are not verified.
- Limit: the deny rules match command text, so a script could still run Git.
- GitHub Desktop History shows no commit of mine that I did not make.
- Self-tests: `practice-questions` 37 of 37 passed; `work-checker` 36 of 36 passed (npm is missing in WSL).

## Reflection

**What I learned:** Git and GitHub basics, terminal commands, environment variables, TypeScript fundamentals, HTTP and JSON, basic SQL and secrets management. I also learned how to set Claude project instructions that protect my repository.

**What was hard:** The difference between PowerShell and CMD, especially how environment variables are set and read.

**What I will learn next:** Set up Node.js in WSL and start Step 01.
