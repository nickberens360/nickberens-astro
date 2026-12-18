---
title: "Building a Software Factory Plugin for bb on Windows"
description: "What broke when I ran parallel Codex workers through a bb plugin on Windows (git locks, PowerShell, and a signed-in company Chrome profile) and the fixes I'm using."
pubDate: 2026-12-18
tags: ["ai", "agents", "bb", "codex", "windows", "automation"]
author: "Nick Berens"
backgroundColor: "#eef4ff"
theme: "light"
---

For the last few weeks I've been building what I think of as a software factory: a plugin for [bb](https://github.com/get-bb/bb), the agentic IDE, that turns a card on our team's board into a merged change. Each stage of the board maps to a stage in the pipeline. Builder agents write the code in their own worktrees, a verification agent checks the work, and the next card starts while the last one is still in review.

On a Mac or in Linux this mostly just works. On my Windows work machine, it didn't. The pipeline kept stalling on the same three things:

1. **Git locks and permission errors** when workers tried to commit.
2. **PowerShell failures** inside the Codex sandbox.
3. **Browser automation** that broke during verification.

They turned out to share one root cause, and once I saw it, the fixes were small.

## The root cause: boundaries outside the worktree

bb gives every worker its own git worktree, which is exactly what you want for parallel agents. Codex, running in `workspace-write` mode, lets each worker write inside its worktree folder and nowhere else.

The problem is that a worktree isn't fully self-contained. `git status` reads from the worktree, but `git add` and `git commit` write to the main repo's shared `.git` directory, under `.git/worktrees/<name>/` and `.git/refs/`. Those paths are outside the sandbox. The same thing happens with PowerShell and the browser: each needs something the sandbox doesn't hand out by default.

So none of these were agent bugs. Each was the sandbox doing its job at a boundary I hadn't thought about.

## 1. Git: let workers write to `.git`, and keep commits in one place

The symptom was `Access is denied` on commits, plus the occasional stale `index.lock` when two workers collided.

Three changes fixed it:

- **Add the shared `.git` folder to Codex's writable roots.** Workers can then stage and commit without hitting the sandbox.
- **Make background status checks lock-free.** Anything in the plugin that polls `git status` uses `git --no-optional-locks status`, so a status poll never races a worker that's mid-commit.
- **Give commits to one role.** Builders only edit files. A single integrator step in the pipeline runs `git add` and `git commit` one card at a time. This was the biggest win: no shared-index races at all, and a clean place to hang logging.

## 2. PowerShell: use the real `pwsh` and the unelevated sandbox

The symptoms were `CreateProcessAsUserW failed: 5 (Access is denied)` and `apply_patch` hanging with no output.

Two causes:

- **The Microsoft Store build of PowerShell.** Run `where.exe pwsh`. If it points into `%LOCALAPPDATA%\Microsoft\WindowsApps\`, that's the Store app alias, and the sandbox can't launch it cleanly. Remove it and install the standard MSI build, so Codex finds `C:\Program Files\PowerShell\7\pwsh.exe`.
- **Elevated sandbox mode.** Switching Codex's Windows sandbox to unelevated, then fully restarting Codex and bb (background processes too), cleared the access errors on patches and child processes.

## 3. Browser checks: fix the runtime, isolate profiles, check less

My verification agent was the one that suffered here. It drives a browser to confirm the UI change actually landed. Browser tools in a Windows pipeline usually break for two reasons: Codex's elevated sandbox blocks the bundled browser runtime (you'll see `spawn setup refresh` errors), or a headless browser like Playwright fails on authenticated pages and Windows security policies.

- **The unelevated sandbox fixed the runtime crashes too.** The bundled browser runtime and `node_repl` had been failing to spawn for the same reason PowerShell had.
- **One browser profile per worker.** Parallel workers sharing a Chromium user-data directory throw profile lock errors. Each worktree now passes its own `--user-data-dir`.
- **Prefer lighter checks.** Driving a full, signed-in desktop browser in every loop is slow and fragile. Where an API call, a DOM assertion or a screenshot proves the change, the verifier uses that, and it saves the full browser run for the final check.

### The hard part: a signed-in company Chrome profile

The real pain came when the verifier needed my signed-in company Chrome profile, the one with SSO, to check pages behind a login. Three things collide there:

- **Chrome's profile lock.** Chrome allows one process per user-data directory. While my everyday browser is open, nothing else can launch or attach to that profile.
- **Remote debugging on the default profile.** Recent Chrome versions refuse `--remote-debugging-port` on the default user-data directory. You have to pass a separate `--user-data-dir`.
- **The sandbox again.** In `workspace-write` mode, workers can't write to `%LOCALAPPDATA%\Google\Chrome\User Data`. Even if you allowed it, parallel workers would fight over the same profile.

What works:

1. **A dedicated automation profile.** Instead of sharing my live profile, I use a separate user-data directory (for example `C:\dev\chrome-agent-profile`). There are two ways to set it up: sign in once inside that directory, or copy your signed-in profile folder (`%LOCALAPPDATA%\Google\Chrome\User Data\Default`) into it, as `C:\dev\chrome-agent-profile\Default`. Either way, SSO cookies stay in it, and it never collides with the browser I'm actually using.
2. **One browser user at a time.** Only the verifier touches the browser, and it runs browser checks one at a time. If you really need parallel browser checks, copy that seed profile to a temp directory per worker instead. Use that with caution: every copy holds your sign-in cookies, so delete the temp copies when the run ends.
3. **Attach over CDP, don't spawn Chrome.** I launch the automation profile once, with remote debugging on, before starting a bb run. Then I point bb and Codex's built-in browser tool at `http://127.0.0.1:9222`, so workers attach to the session that's already signed in, instead of each one trying to create a Chrome process through Windows' process ACLs. Codex needs `network_access = true` in its sandbox config to reach that port.

One caveat: if your company's policy blocks remote debugging or automated access to SSO-protected apps, respect that. Keep the authenticated checks manual, and point the workers at local dev URLs that don't need a login. If copying a corporate profile is against policy, sign in fresh to the dedicated profile instead.

## The escape hatch: WSL2

If WSL2 is available on your machine, running the bb daemon, the Codex CLI and the git worktrees inside it fixes most of the git and PowerShell half of this for good:

- **A native Linux filesystem for git.** Worktrees, `index.lock`, file permissions and shell hooks behave like they do on Linux, with no NTFS file locking or `CreateProcessAsUserW` errors.
- **No PowerShell workarounds.** bb's CLI agent tooling and community pstack ports run in a normal Linux shell, with no `pwsh.exe` fixes needed.
- **The browser can stay on Windows.** With mirrored networking (`networkingMode=mirrored` in `%USERPROFILE%\.wslconfig`), workers in WSL2 can still reach the Windows-hosted Chrome on port 9222 and dev servers on `localhost`.

To see whether you can turn it on, run `wsl --status` in PowerShell. If your company allows it, `wsl --install -d Ubuntu` sets it up in a few minutes. I kept the native setup because some of our tooling expects Windows, but if I were starting fresh, I'd try WSL2 first.

## Making the factory recover on its own

Fixing each error once isn't enough. A software factory runs unattended, so it needs to clean up after itself, catch a broken environment before it starts, and know the difference between a bad machine and bad code. These are the habits that made mine hold up.

### Clean up with bb's worktree scripts

bb runs a repo's `.bb-env-setup.sh` when it creates a managed worktree, and `.bb-env-teardown.sh` before it removes one. That's the right place for per-worker housekeeping:

- **Setup** gives the worker its own browser profile folder and its own dev-server port.
- **Teardown** deletes that profile copy, closes any Chrome still using it, and clears an `index.lock` that's been sitting there with no git process behind it.

Doing this in bb's lifecycle hooks, instead of in an agent's prompt, means it happens every time, even when a worker crashes halfway through.

### Run a preflight check before every run

Most of my wasted runs started on a machine that was already broken: the Store build of `pwsh` came back after an update, Chrome wasn't open on port 9222, or a config change hadn't been picked up. Now a short PowerShell script checks all of that first and stops the run if anything is off. It takes a few seconds and saves agents from spending tokens on the same wall.

### Tell environment failures apart from code failures

This one matters most. When the verifier sees `Access is denied`, it used to send the card back to a builder as if the code were wrong. The builder would then "fix" something no code change could fix, and the card would loop.

Now the verifier sorts every failure into one of two buckets:

- **Code failure:** a test fails, the UI is wrong, the build breaks. The card goes back to a builder.
- **Environment failure:** permission errors, sandbox errors, a locked profile, a port that won't answer, a missing tool. The card stops, gets flagged, and waits for me.

An agent can't fix its own sandbox, so it shouldn't try.

### Set Windows git defaults for worktrees

Two git settings head off a whole class of problems:

- **`core.longpaths`**: deep `node_modules` paths inside worktrees go past Windows' old 260-character limit and fail in confusing ways without it.
- **A `.gitattributes` for line endings**: otherwise agents produce diffs where every line changed from CRLF to LF, and real changes get buried.

### Give every worker its own dev-server port

This is the same idea as separate Chrome profiles. If every worker starts its dev server on `localhost:3000`, they fight over the port, and the verifier can end up checking a different worker's build. My setup script gives each worktree its own port and writes it where the dev server and the verifier can both read it.

### Cap parallel workers, and watch for antivirus

More workers isn't always faster on Windows. Each worktree has its own `node_modules`, and real-time antivirus scanning of every new file slows installs and builds a lot. I cap the number of parallel workers to what the machine actually handles. A Defender exclusion for the worktree folder helps a lot too, but on a work machine that's IT's call, not mine.

### Log every commit through one place

Because one integrator role makes every commit, it's also the natural place to record which agent did what. That ties into the [gateway I use to log every agent write](/blog/one-gateway-to-govern-every-coding-agent), so I can trace any change in a repo or the CMS back to the card and the agent behind it.

## What I took away

The agents weren't the weak link. The weak link was every place where my pipeline quietly assumed a Unix-style filesystem and shell. Mapping out what each worker needs to touch, and giving it exactly that, did more for reliability than any prompt change.

Here's the config, the checklist and the scripts I use. Paths are placeholders, and Codex's config options change often, so check them against the current Codex docs before you copy them.

<details data-copy>
<summary><strong>Codex config: <code>%USERPROFILE%\.codex\config.toml</code></strong></summary>

```toml
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
# Lets worktree agents stage and commit
writable_roots = ["C:\\path\\to\\your-main-repo\\.git"]
# Lets workers reach the Chrome debugging port on 127.0.0.1:9222
network_access = true

[windows]
# Avoids Access is denied on patches, child processes and the browser runtime
sandbox = "unelevated"
```

After changing this, fully quit Codex and bb, including background processes, then start them again.

> **Use with caution.** Each of these settings loosens the sandbox. `writable_roots` lets agents write to your repo's whole `.git` folder (refs, hooks and config included), `network_access` lets them make network calls, and the unelevated sandbox gives weaker isolation than the elevated one. Only use them on repos and agents you trust.

</details>

<details data-copy>
<summary><strong>Windows setup checklist for a bb + Codex pipeline</strong></summary>

```text
1. PowerShell
   - Run: where.exe pwsh
   - If it points to %LOCALAPPDATA%\Microsoft\WindowsApps\pwsh.exe, remove the Store build
   - Install the MSI build: winget install --id Microsoft.PowerShell --source winget --installer-type wix
   - Confirm Codex resolves C:\Program Files\PowerShell\7\pwsh.exe

2. Codex sandbox
   - Add the main repo's .git folder to writable_roots
   - Set [windows] sandbox = "unelevated"
   - Fully restart Codex and bb

3. Git in the plugin
   - Use git --no-optional-locks status for every read-only poll
   - Builders edit files only; one integrator step runs git add / git commit, one card at a time

4. Browser verification
   - Give each worker its own --user-data-dir
   - Prefer API, DOM or screenshot checks; run the full browser check once, at the end

5. Signed-in company Chrome
   - Use a dedicated --user-data-dir, never your live profile
   - Sign in once inside it, or copy %LOCALAPPDATA%\Google\Chrome\User Data\Default into it
     (use with caution: a copied profile carries your SSO cookies and saved passwords; check company policy first)
   - For parallel browser checks, copy that seed profile to a temp directory per worker
   - Launch it once with remote debugging before the bb run (script below)
   - Point bb / Codex's built-in browser tool at http://127.0.0.1:9222 instead of letting workers spawn Chrome
   - Set network_access = true in config.toml
   - If policy blocks remote debugging or automated SSO access, keep those checks manual

6. Factory hygiene
   - Run preflight.ps1 before every bb run
   - Use .bb-env-setup.sh / .bb-env-teardown.sh for per-worker ports, profile copies and stale-lock cleanup
   - Verifier stops on environment failures instead of sending them back to builders
   - git core.longpaths true, plus a .gitattributes for line endings
   - Cap parallel workers; ask IT about a Defender exclusion for the worktree folder
   - Log every commit through the integrator

7. If it's still fighting you
   - Run: wsl --status
   - If allowed: wsl --install -d Ubuntu
   - Move the bb daemon, Codex CLI and worktrees into WSL2
   - Set networkingMode=mirrored in %USERPROFILE%\.wslconfig so WSL2 can reach Chrome on 9222
```

</details>

<details data-copy>
<summary><strong>Launch the automation Chrome profile (PowerShell)</strong></summary>

> **Use with caution.** While this Chrome is running, any process on your machine can control it through port 9222, including your signed-in company sessions. Keep the port on `127.0.0.1`, close this Chrome when the run ends, and check that remote debugging is allowed by your company's policy.

```powershell
Start-Process "C:\Program Files\Google\Chrome\Application\chrome.exe" -ArgumentList `
  "--remote-debugging-port=9222", `
  "--user-data-dir=C:\dev\chrome-agent-profile", `
  "--no-first-run"
```

</details>

<details data-copy>
<summary><strong>WSL2 mirrored networking: <code>%USERPROFILE%\.wslconfig</code></strong></summary>

```ini
[wsl2]
networkingMode=mirrored
```

Run `wsl --shutdown` afterward so the change takes effect.

> **Use with caution.** Mirrored networking shares ports between Windows and WSL2, so anything listening in WSL2 can be reached the same way as a Windows service. Check with IT before changing it on a managed machine.

</details>

<details data-copy>
<summary><strong>Preflight check: <code>preflight.ps1</code></strong></summary>

```powershell
$ok = $true
function Fail($m) { Write-Host "FAIL: $m" -ForegroundColor Red; $script:ok = $false }
function Pass($m) { Write-Host "OK:   $m" -ForegroundColor Green }

# 1. PowerShell: must be the MSI build, not the Microsoft Store alias
$pwsh = (Get-Command pwsh -ErrorAction SilentlyContinue).Source
if (-not $pwsh) { Fail "pwsh not found" }
elseif ($pwsh -like "*\WindowsApps\*") { Fail "pwsh is the Microsoft Store build: $pwsh" }
else { Pass "pwsh: $pwsh" }

# 2. Codex config
$cfg = Join-Path $env:USERPROFILE ".codex\config.toml"
if (-not (Test-Path $cfg)) { Fail "missing $cfg" }
else {
  $t = Get-Content $cfg -Raw
  if ($t -match 'sandbox\s*=\s*"unelevated"') { Pass "unelevated sandbox" } else { Fail 'config.toml: [windows] sandbox is not "unelevated"' }
  if ($t -match 'writable_roots') { Pass "writable_roots set" } else { Fail "config.toml: no writable_roots for .git" }
  if ($t -match 'network_access\s*=\s*true') { Pass "network_access on" } else { Fail "config.toml: network_access is not true" }
}

# 3. Chrome automation profile answering on 9222
try { Invoke-RestMethod "http://127.0.0.1:9222/json/version" -TimeoutSec 3 | Out-Null; Pass "Chrome answering on 9222" }
catch { Fail "nothing on 127.0.0.1:9222 (launch the automation profile first)" }

# 4. Git defaults
if ((git config --global core.longpaths) -eq "true") { Pass "core.longpaths" } else { Fail "git core.longpaths is not true" }

# 5. WSL (information only)
wsl --status *> $null
if ($LASTEXITCODE -eq 0) { Pass "WSL available" } else { Write-Host "INFO: WSL not available" }

if (-not $ok) { Write-Host "Preflight failed. Fix the items above before starting a bb run."; exit 1 }
Write-Host "Preflight passed."
```

Drop any check you don't use, for example the Chrome check if your verifier never needs a signed-in browser.

</details>

<details data-copy>
<summary><strong>Worktree setup and teardown: <code>.bb-env-setup.sh</code> and <code>.bb-env-teardown.sh</code></strong></summary>

```bash
#!/usr/bin/env bash
# .bb-env-setup.sh: runs when bb creates a managed worktree
set -euo pipefail

# A dev-server port for this worktree, derived from its path (3100-3999)
PORT=$((3100 + $(printf '%s' "$PWD" | cksum | cut -d' ' -f1) % 900))
echo "PORT=$PORT" > .env.worker

# This worker's own browser profile, copied from the signed-in seed profile
SEED="/c/dev/chrome-agent-profile"
PROFILE="$PWD/.agent-chrome-profile"
[ -d "$SEED" ] && [ ! -d "$PROFILE" ] && cp -r "$SEED" "$PROFILE"
echo "CHROME_PROFILE=$PROFILE" >> .env.worker
```

```bash
#!/usr/bin/env bash
# .bb-env-teardown.sh: runs before bb removes a managed worktree
set -uo pipefail

PROFILE="$PWD/.agent-chrome-profile"

# Close any Chrome still using this worker's profile, then delete the copy
pkill -f -- "--user-data-dir=$PROFILE" 2>/dev/null || true
rm -rf "$PROFILE"

# Clear a stale index.lock (older than 10 minutes means no commit is still running)
LOCK="$(git rev-parse --git-path index.lock)"
if [ -f "$LOCK" ] && [ -n "$(find "$LOCK" -mmin +10 2>/dev/null)" ]; then
  rm -f "$LOCK"
fi
```

Add `.env.worker` and `.agent-chrome-profile/` to `.gitignore`. Two ports can occasionally collide, so have the dev server fail loudly if its port is taken. On native Windows these run under Git Bash, where `pkill` may not exist; there, close the profile's Chrome from PowerShell instead.

> **Use with caution.** Every profile copy holds your sign-in cookies. Keep them inside the worktree so teardown always deletes them, and never commit them.

</details>

<details data-copy>
<summary><strong>Verifier instructions: environment vs. code failures</strong></summary>

```text
When a check fails, classify the failure before doing anything else.

ENVIRONMENT failure (do NOT send back to a builder):
- Access is denied, permission or sandbox errors, CreateProcessAsUserW failures
- index.lock exists, or git cannot write to .git
- Browser profile lock, nothing listening on the debugging port, browser runtime won't start
- Missing tool or wrong version (pwsh, node, git)
- Dev server port already in use
Action: stop this card, mark it "Blocked: environment", and report the exact error and the command that produced it.

CODE failure (send back to a builder):
- Tests fail, the build fails on a code error, lint errors
- The UI or behavior doesn't match the card's acceptance criteria
Action: send the card back with the failing check, the expected result and the actual result.

If you are not sure which it is, treat it as ENVIRONMENT and stop. Never change code to work around a permission or sandbox error.
```

</details>

<details data-copy>
<summary><strong>Windows git defaults for worktrees</strong></summary>

```powershell
git config --global core.longpaths true
```

```text
# .gitattributes at the repo root
* text=auto eol=lf
*.ps1 text eol=crlf
*.cmd text eol=crlf
*.bat text eol=crlf
```

> **Use with caution.** Adding `.gitattributes` to an existing repo can change the line endings of many files the next time they're touched. Land it in its own PR, run `git add --renormalize .` there, and let the team know before agents start working on top of it. Windows' own long-path setting (`LongPathsEnabled`) is a registry change that needs admin rights, so on a work machine ask IT.

</details>

<details data-copy>
<summary><strong>Defender exclusion for the worktree folder</strong></summary>

```powershell
# Run as administrator
Add-MpPreference -ExclusionPath "C:\path\to\your\worktrees"
```

> **Use with caution.** An exclusion means Defender stops scanning everything in that folder, including packages agents install. On a work machine, ask IT first; many companies manage Defender centrally and will undo or block local changes.

</details>

## Further reading

- [Codex sandboxing docs](https://www.codex-docs.com/en/docs/sandboxing)
- [Agent worktrees and git index.lock permissions](https://parallelcode.app/blog/agent-worktree-git-index-lock-permissions/)
- [Fixing "index.lock file exists" errors](https://support.atlassian.com/bitbucket-cloud/kb/git-error-fatal-unable-to-create-path-git-indexlock-file-exists/)
- [Setting up the Windows native sandbox to reduce auto-review requests](https://community.openai.com/t/codex-tip-setting-up-your-windows-native-sandbox-to-reduce-auto-review-requests/1388800)
- [Fixing the Codex VS Code extension on Windows with PowerShell 7](https://medium.com/@cd_24/how-i-fixed-codex-vs-code-extension-on-windows-createprocesswithlogonw-failed-powershell-7-and-f99ff45a8801)
- [Windows Codex sandbox users thread (r/codex)](https://www.reddit.com/r/codex/comments/1uq88kb/any_other_windows_codex_sandbox_users_here_who/)
- [openai/codex issue #18937](https://github.com/openai/codex/issues/18937) and [issue #24098](https://github.com/openai/codex/issues/24098)
- [Codex desktop WSL sandbox permission fix](https://community.openai.com/t/solved-codex-desktop-wsl-sandbox-permission-error-working-fix-using-linux-native-codex-home/1404928)
- [bb configuration docs](https://github.com/get-bb/bb/blob/main/docs/configuration.md)
- [Video on parallel git status lock contention](https://www.youtube.com/watch?v=CwZXwlbE5lo)
