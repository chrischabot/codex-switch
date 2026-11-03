# Codex Switch

This is Chris Chabot's fork of [Codex Switch](https://github.com/joshp123/codex-switch), a local proxy and macOS menu bar app by [joshp123](https://github.com/joshp123) that lets Codex, Claude Code and Pi use several ChatGPT or Claude subscriptions as one pool.

The project is for people who run enough agent work on one Mac to exhaust a subscription's limits and who pay for more than one account to keep going. joshp123 built it when one or two Codex threads could use up a five-hour limit in an hour or two and balancing work between two accounts by hand was no longer enough. The ChatGPT app holds one account at a time, and changing accounts means logging out, which breaks Codex Remote and memory and makes running tasks lose their place. With Codex Switch you stay signed in to your main account everywhere while the proxy spreads the work across all of your accounts.

<img src="docs/images/menu-demo.png" alt="The Codex Switch menu cycling through Today, 7 Days and 30 Days, in API-equivalent cost and then in tokens, with account emails hidden" width="344">

A proxy in this position has to take failure seriously. It holds the refresh tokens for every account, runs permanently under launchd, sits in the path of every model request and shares its files with a second copy of itself during each update. One damaged file could take every account out of service, a stalled client could hold a connection open indefinitely, and a badly timed crash could cost an account its sign-in. This fork keeps upstream's product and works on those failures. Upstream has pull requests switched off, so the changes live here.

That makes this the version to build if you want those safeguards and are comfortable installing from source. It has no releases of its own, and it last merged upstream on 24 October 2026, at [703b9cf](https://github.com/joshp123/codex-switch/commit/703b9cff1e740981dea44119381f37d4a17e2426), so it lacks upstream's later work, such as its two-slot update path, Claude throttle handling, stored Codex resets and T3 Code usage. If you'd rather have a signed, notarised app that updates itself, install [upstream's latest release](https://github.com/joshp123/codex-switch/releases/latest), which doesn't include the changes described here.

Either way, use it at your own risk: it relies on ChatGPT endpoints that OpenAI doesn't document, and pooling accounts may go against the providers' terms.

## How it works

Codex lets you set a different API address, the same setting companies use to put a gateway in front of OpenAI, so one line of configuration points it at the proxy on `127.0.0.1:2455` with nothing patched. Claude Code reaches the same process through `HTTPS_PROXY`. The proxy decrypts only Claude Code's connections to `api.anthropic.com`, using a local certificate authority that Claude Code alone trusts through `NODE_EXTRA_CA_CERTS`, and it sends only `POST /v1/messages` through the pool. Other Anthropic requests keep your own sign-in, and every other host passes through as an encrypted tunnel. A private key in the proxy's URL means that a web page or another program that can merely reach the loopback port can't use your accounts.

New independent tasks normally go to the eligible account with the most weekly allowance left and stay pinned to it to preserve prompt-cache reuse. Forked tasks can inherit their parent's account, and Claude sessions are reconsidered after an hour without model requests. When a provider reports that the account has run out, the task's next request goes to another account. The proxy never resends anything itself, so no model work is replayed and the agent carries on with its next turn. If no account can serve the model you asked for, the request waits until one can rather than running on a different model.

The menu bar shows the weekly allowance left on each account, and its panel adds cost at API prices or tokens for Today, 7 Days and 30 Days, reset times, usage trends and the tasks that used the most. ChatGPT totals come from OpenAI's daily usage report, so they include work done on other machines, while Claude totals come from completed replies through the proxy.

## What this fork changes

That design is upstream's. These changes, by Chris Chabot, sit on top of it:

- **One damaged account no longer stops the pool.** A malformed `auth.json` or reserve file used to fail the whole pool read. Now only that account is marked unavailable and it never receives work, `codex-switch accounts` shows the reason, and `codex-switch remove account-N` clears it.
- **Credential failures are recoverable.** A request waiting on another process's credential lock now gives up at its deadline rather than blocking, and a refresh rejected with `invalid_grant` or `invalid_client` now marks the account as needing a new sign-in instead of a temporary fault. `codex-switch status` prints the command to run.
- **Rotated tokens survive a crash.** Refresh tokens rotate, so a rename lost to a power failure can leave an account holding a token the provider has already replaced. Token refreshes and repeat sign-ins now sync the account directory after the atomic rename, and they report a failed sync as an error rather than a log warning.
- **Secrets stay out of places other software can read.** Claude sign-in uses separate random values for the OAuth `state` and the PKCE verifier, which keeps the verifier out of the browser URL. The deploy scripts give the private URL key to `curl` on standard input, which keeps it out of process arguments. Provider errors are logged only as known classifications, because their bodies and headers can echo credentials or prompt text.
- **Slow clients have time limits that model streams don't.** Client connections get a 10-second header timeout, a one-minute idle timeout and a two-minute upload deadline that clears when the request body ends. No write deadline applies, so long model replies, server-sent events and WebSockets are left alone.
- **`proxy.log` is bounded.** It rotates at 10 MiB and keeps three older files, all owner-only. Old and new proxy processes share it during an update, so rotation runs under a lock and each write reopens the current file.
- **Uninstalling checks Claude too.** `deploy/uninstall.sh` refuses to run while Claude settings files or shell proxy variables still point at the proxy, because those clients would fail every request once it is gone. It also asks you to confirm that Claude Desktop is disconnected, since it can't read Desktop's private overrides.
- **Smaller changes.** Pool reads reuse decoded account identities, never tokens, while checking every file's version on each read, so a change made by another proxy process shows up immediately. The menu panel keeps a fixed width and wraps long account status text, and it falls back to polling every 30 seconds when it talks to an older proxy. Benchmarks cover pool reads and large Claude contexts.

## Install

You need macOS 14 or later, Go 1.25 or later, Xcode 16 or later, your coding client, and at least two subscriptions for the provider you use. This fork and upstream use the same port, app path and data folder, so if upstream's app is already installed, follow [its uninstall steps](https://github.com/joshp123/codex-switch#uninstall) first. Your sign-ins stay in the data folder.

```sh
git clone https://github.com/chrischabot/codex-switch.git
cd codex-switch
deploy/install.sh
```

This builds the proxy and menu app, runs the proxy under launchd on `127.0.0.1:2455` so that it starts at login and restarts if it stops, and installs the app in `/Applications`, where it also opens at login. The `codex-switch` command goes in `~/.local/bin`, so make sure that's on your `PATH`.

### Codex and Pi

```sh
codex-switch login
codex-switch login
codex-switch print-codex-config
```

Each `login` runs Codex's own browser sign-in, so use a different account each time. `print-codex-config` prints one line:

```toml
openai_base_url = "http://127.0.0.1:2455/client/<private key>/backend-api/codex"
```

Put it at the top of `~/.codex/config.toml`, above any `[section]`, and restart Codex. To go back to OpenAI directly, delete the line and restart Codex.

For [Pi](https://github.com/badlogic/pi-mono), put the same URL in `~/.pi/agent/models.json`. Pi won't start without an `apiKey`, so this placeholder stands in for one, and the proxy swaps in the real account's sign-in:

```json
{
  "providers": {
    "openai-codex": {
      "baseUrl": "<the URL from print-codex-config>",
      "apiKey": "eyJhbGciOiJub25lIn0.eyJodHRwczovL2FwaS5vcGVuYWkuY29tL2F1dGgiOnsiY2hhdGdwdF9hY2NvdW50X2lkIjoiY29kZXgtc3dpdGNoIn19.codex-switch"
    }
  }
}
```

### Claude subscriptions

```sh
codex-switch login --claude
codex-switch login --claude
codex-switch print-claude-config
```

Claude sign-in opens Anthropic's subscription login in your browser. Codex Switch stores and refreshes the tokens in its own data folder and leaves Claude Code's login and keychain alone. Merge the printed `env` entries into `~/.claude/settings.json`, keeping your other settings:

```json
{
  "env": {
    "HTTPS_PROXY": "http://codex-switch:<private key>@127.0.0.1:2455",
    "NODE_EXTRA_CA_CERTS": "<data directory>/claude-proxy-ca.pem"
  }
}
```

New Claude Code sessions, including those in the Claude app's Code tab, pick this up straight away. Keep Claude signed in to your normal account, because settings, plugins and Remote Control still use your own sign-in.

For Pi, run `codex-switch print-claude-config --pi` and merge the printed `anthropic` provider into `~/.pi/agent/models.json`. A saved Anthropic login in Pi takes precedence over that entry, so use Pi's `/logout` for Anthropic, and keep any Claude system-prompt extension you normally use enabled. [Pi's model settings](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/models.md) cover the format.

### Check it works

```sh
codex-switch status
```

This shows each account's allowance, whether it can take new work and why not, and which accounts recent tasks went to. `~/Library/Application Support/codex-switch/proxy.log` records every assignment, move, wait and rejected request.

## Day to day

Add an account at any time with `codex-switch login` or `login --claude`, and remove one with `codex-switch remove "Codex 2"`, without restarting anything. `codex-switch accounts` lists their names.

To keep allowance for an account you also use directly, run `codex-switch reserve "Claude 1" 15 10`. When any current allowance window has 15% or less left, new tasks prefer another account while pinned tasks stay. At 10% or less, new work and the next turn of pinned tasks go elsewhere. `codex-switch reserve "Claude 1" off` clears both.

To update, pull and install again:

```sh
git pull
deploy/install.sh
```

The handover is designed not to interrupt model work. The new build starts on the same port and reads every account before taking any requests; if it can't, it exits and the old process carries on. The old process then finishes the model work it has already accepted, other connections get a fixed grace period, and launchd runs the new build. By default the build is ad hoc signed, and macOS can refuse launchd's first restart of an ad hoc binary after an update. Setting `CODEX_SWITCH_SIGN_IDENTITY` to a Developer ID Application identity avoids that.

To go back to the previous proxy:

```sh
deploy/deploy.sh back \
  --stable ~/.local/lib/codex-switch/codex-switch \
  --data ~/Library/Application\ Support/codex-switch \
  --listen 127.0.0.1:2455
```

To uninstall, first point your clients back at their providers: delete `openai_base_url` from `~/.codex/config.toml`, remove the proxy and CA variables from Claude user settings and Desktop local environments, remove the `openai-codex` and `anthropic` pool entries from Pi's `models.json`, and restart those clients. Then run:

```sh
CODEX_SWITCH_CLAUDE_DISCONNECTED=1 deploy/uninstall.sh
```

The variable is your confirmation that no Claude session still uses the proxy's certificate authority, since the script can't read Desktop's private overrides. The proxy finishes the requests it has already accepted and stops, and the script moves its launchd job, the command and the menu app to the Trash.

## Local data

Everything lives in `~/Library/Application Support/codex-switch`: account sign-ins, the private URL key, the Claude proxy's certificate authority, which task is on which account, and token counts. Prompt and response content isn't stored. The folder stays in place when you uninstall, so move it to the Trash to remove your sign-ins and usage history. [SECURITY.md](SECURITY.md) lists what to treat as credentials.

## Development

The build uses a pinned [devenv](https://devenv.sh) environment:

```sh
devenv tasks run dev:build
devenv tasks run dev:test
```

`dev:test` runs `go test -race ./...` and the menu app's Swift tests. There is no CI, so `scripts/dev/system-test` is the check before a deploy. It builds the proxy from your working tree and runs the whole system in isolation against real OpenAI, using about 30 model requests over about four minutes and copies of your installed accounts' access tokens. [docs/system-test.md](docs/system-test.md) explains what it proves and what it simulates.

[AGENTS.md](AGENTS.md) maps the code, [CONTRIBUTING.md](CONTRIBUTING.md) has upstream's notes on running a second isolated installation, and [docs/releases.md](docs/releases.md) covers signing and publishing a release.

## Project background

- [codex-switch fork project overview](https://chabot.dev/projects/#codex-switch) on Chris Chabot’s site.

## Credits and licence

joshp123 created Codex Switch and built the proxy, routing, menu app and deployment path that this fork builds on. The OpenAI and Claude marks in the menu and much of the menu's design come from [OpenUsage](https://github.com/robinebers/openusage) by Robin Ebers, used under the MIT licence (copyright 2026 Robin Ebers).

Codex Switch is not affiliated with OpenAI or Anthropic. OpenAI, ChatGPT and Codex are trademarks of OpenAI. Claude is a trademark of Anthropic.

MIT. See [LICENSE](LICENSE).
