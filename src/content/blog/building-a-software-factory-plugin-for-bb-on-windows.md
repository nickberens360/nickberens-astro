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

## What I took away

The agents weren't the weak link. The weak link was every place where my pipeline quietly assumed a Unix-style filesystem and shell. Mapping out what each worker needs to touch, and giving it exactly that, did more for reliability than any prompt change.

Here's the config and the checklist I use. Paths are placeholders, and Codex's config options change often, so check them against the current Codex docs before you copy them.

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

6. If it's still fighting you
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
