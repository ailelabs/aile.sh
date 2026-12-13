# Changelog

Notable changes to the `aile.sh` client. This file is what `aile update` points
you at when it offers a newer version.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
versions follow [semantic versioning](https://semver.org/spec/v2.0.0.html): a
major bump is a break in the CLI surface, a minor bump adds a command or a flag,
a patch bump fixes something.

## [Unreleased]

## [1.6.2] - 2026-12-13

### Fixed

- `aile start` no longer gives up and exits permanently on a transient HTML
  error page (such as a Cloudflare `502`/`503`/`52x`, HAProxy `503` during a
  deploy, or a `403`/`429` edge challenge) during reconnect. Only `3xx`
  redirects and `2xx` HTML responses are treated as an access proxy, and once a
  node has already connected in a run, mid-run redirects or captive portals
  keep retrying quietly until they clear.

### Added

- `aile connect sable` links a Sable API key (from sableapi.com/account/keys)
  and adds `sableapi.com` to the node egress allowlist.

### Changed

- Updated the GigaChat relay host allowlist entry from
  `gigachat.devices.sberbank.ru` to `api.giga.chat`.

## [1.6.1] - 2026-11-12

### Added

- `aile connect morph` links a Morph API key (from
  morphllm.com/dashboard/api-keys) and checks it against Morph's list of your
  dedicated endpoints, which refuses a key that does not exist.
- `aile connect empiriolabs` links an EmpirioLabs API key (from
  platform.empiriolabs.ai) and `aile connect paraloncloud` a ParalonCloud key
  (from paraloncloud.com/console); a node may dial their API hosts.

## [1.6.0] - 2026-11-09

### Added

- `aile config localCpuMoe <n>` (0 to 256, default 0): a llama.cpp model keeps
  the experts of its first `n` mixture-of-experts layers in system RAM
  (`--n-cpu-moe`), so a model bigger than the GPU still runs with the rest on
  the GPU. Slower; set `n` to the layer count or above for every expert.

## [1.5.3] - 2026-11-09

### Changed

- Hints that pointed at a key's "Routing settings" on the dashboard now say
  **Settings**, the dialog's name there.

## [1.5.2] - 2026-11-09

### Changed

- `aile local` installs llama.cpp b12211 (was b11867), which loads DeepSeek
  V4.1 models such as DeepSeek-V4.1-Flash-1017. b11867 could not.

## [1.5.1] - 2026-11-09

### Fixed

- `aile connect` for a sign-in account (Claude Code, Codex, xAI, Cline,
  Antigravity, iFlow, GitLab Duo) can be finished from another device. On a
  server or over SSH, approve in your own browser, copy the address of the
  localhost page it lands on (the page will not load; that is expected), and
  paste it at the prompt. The CLI used to wait five minutes for a localhost
  callback that could never reach it.

## [1.5.0] - 2026-11-07

### Added

- `aile config localSlots <n>` (1 to 16, default 1): a llama.cpp model serves
  that many callers at once instead of one at a time, each with the whole
  `localContext`. The memory check at `aile local pull` counts every slot.
- `aile local pull hf.co/<user>/<repo> --file <name>` downloads exactly that
  file (its name or path in the repo; any part of a split model). llama.cpp only.
- llama.cpp drafts with a model's MTP head when the file carries one (the tensor
  llama.cpp itself looks for), which speeds up generation. `aile start` says so.

### Changed

- A Hugging Face repo with two files at one quant (an MTP and a noMTP build, a
  base and a variant) downloads one, the plain one, and names the others, where
  it used to download both as if they were one split model.
- llama.cpp is pinned to b11867 (2026-10-24), from b11320. A build already
  installed keeps running until `aile local install llamacpp` (or `aile local
  setup`) is run again, which replaces it.

## [1.4.0] - 2026-11-05

### Added

- `aile rates` reads and sets the price of a self-hosted model. A model named
  `local/<id>` is sent as the id exactly as your node advertises it, tag and case
  kept: `aile rates set local/llama3.1:8b --in 0.2 --out 0.6 [--cache-read 0.05]`
  types a price (dollars per million tokens), `aile rates follow local/<id>`
  gives it back to list x your margin, and `on`, `off`, `set --model-margin` and
  `clear` now land on that one tag. The read shows a "Self-hosted models" section:
  each id, online or offline, its status (follows the list, your price, not
  offered, not sold, off), what a caller pays now, the list and the margin.
  An older server that sends no such block prints nothing extra.
- `aile local pull <model> --in <usd> --out <usd> [--cache-read <usd>]` downloads
  a model and types its price in one go. A model priced that way counts as
  sellable and is offered. If the price is refused (not signed in, no node yet,
  over the cap) the download stands and the server's words and the command to
  retry are shown.
- `aile keys set [--key <id|name|prefix>] [--local-max-price <usd>|none]
  [--allow-local yes|no]` sets a key's self-hosted rules and keeps every other
  rule as it was. `--local-max-price` is the key's "Max price for self-hosted
  models": every self-hosted call made with the key may pay up to that many
  dollars per million tokens, so a tool that cannot send a header can call a
  `local/` model. `--allow-local no` keeps a key off self-hosted models and drops
  the ceiling, which a key cannot hold beside it. `aile keys` lists each key's
  ceiling, or "self-hosted off".
- `aile chat --max-price <usd>` sends `x-aile-max-price`, the most a call may pay
  per million tokens. `aile route <name> --max-price <usd>` plans with it.
- A call to a `local/` model that names no ceiling is explained instead of
  printed as a failure: it says the model is priced by its sharer and gives the
  two ways out (`--max-price`, or `aile keys set --local-max-price`).
- `aile connect particle` links a Particle API key (`pai-…`, from
  platform.particle.ai), and a node may dial its API host.

### Changed

- Dollar prices are no longer "retired" on `aile rates`: they exist for
  self-hosted models only. `--in` / `--out` on any other model still stop before
  anything is sent, now saying "Dollar prices are for self-hosted models only".
- `aile setup` never writes a `local/` model into a tool's model list or makes
  one a tool's default, because most tools cannot send the price ceiling a call
  to one needs. `--models all` says how many it left out; an explicit
  `--model local/<id>` is honoured and says the key needs a self-hosted ceiling.
- `aile local` no longer says a model with no list price "will not sell". It
  sells once you type a price: `aile rates set local/<id> --in <$> --out <$>`.
- The refused-self-hosted-call hint, `aile chat --help` and `aile setup --model
  local/<id>` now say a cost cap on the key (Max cost per request in its Routing
  settings) also satisfies a self-hosted model's ceiling (for a model with a published list price), as the server accepts.
- `aile chat` reports a 402 for a quote above the key's cost cap as a cost-cap problem
  (raise Max cost per request or lower --max-tokens), not as a balance shortfall or a
  missing payment challenge.

## [1.3.0] - 2026-11-04

### Removed

- Gemini CLI sign-in is retired, because Google ended it for personal accounts.
  Link a Google login as Antigravity (`aile connect antigravity`). A Gemini API
  key links as `gemini` from the dashboard or over MCP, not from this CLI.

### Added

- `aile setup --auto`: point Claude Code at `aile/auto`, which picks a model per
  request, with no route saved. `--route aile/auto` and `--route aile/auto-claude`
  work the same way. Neither name works on Codex, so Codex keeps its own model
  unless your key has a saved route of that name.
- `aile keys` lists your API keys and their routes; `aile keys suggest` drafts an
  auto route for one.
- `aile route <name> [prompt]`: which models and sharers a request would try,
  spending nothing.
- `aile council "<question>"`: ask 2 to 4 models one question and get one merged
  answer. Each is a paid call.
- `aile setup --route` shows a route's description.
- `aile local setup`: share your own GPU in one command. It reads this machine
  (GPU, memory, free disk), installs an engine if there is none, offers the
  models that fit with their list price, downloads the one you pick, asks it a
  test question and turns sharing on. `--yes --model <id>` does it unattended.
- `aile local models`, `pull`, `list`, `rm`, `run`, `install` and `on`. `pull`
  takes a curated id, any Ollama tag, or any GGUF on Hugging Face
  (`hf.co/<user>/<repo>[:quant]`); `run` talks to a model, once or as a chat.
- A model sells only under a name with a published list price. The curated
  models (Llama, Qwen, Gemma, Mistral, Phi, gpt-oss, DeepSeek) are saved under
  that name, and every screen says whether a model sells, from the server's own
  price check.
- llama.cpp as a second engine, for a machine where Ollama cannot be installed:
  one pinned `llama-server` build (CUDA, Vulkan, Metal or CPU) downloaded into
  aile's own folder and checked against its sha256. `aile start` runs it, restarts
  it if it crashes, and stops it with the node. `AILE_LLAMA_SERVER_BIN` uses your
  own build.
- Settings `localEngine`, `localContext` and `localModelDir`. Models go under
  `%LOCALAPPDATA%` on Windows, not the roaming profile.
- Your self-hosted listing now says which engine, quantization and context window
  each model aile installed runs with, as your own claim. Setting `shareCountry`
  (off by default) also shows this machine's country, as Cloudflare sees it.
- A progress bar for downloads, with speed and time left; plain lines off a
  terminal. Ctrl+C keeps what was downloaded, and the same command resumes it.
- `aile connect cloudflare-ai`: Cloudflare Workers AI by API token. It also asks
  for your account ID (or take `--account-id <id>`), checks it before anything is
  sent, and checks the token against that account. A token refused for that
  account names the account ID and the token's permissions, not only the token.
  No machine can serve it, so link it with `--nodeless` (or turn Nodeless on in
  the dashboard); without that, `aile connect` says so instead of `aile start`.
- `aile connect meta`: a Meta Model API key (Muse Spark), checked on
  `/v1/models` before it is sent.
- `aile connect muse-code`: a Muse Code subscription, signed in with a device
  code. Meta's terms allow its credential in Muse Code only; you carry that risk.
- `aile models <account>`: what an account lists, grouped as listed, untested, failed,
  can't sell and off, each with the server's reason. `aile accounts` shows the count.
- `aile test <account> [model ...]`: test an account's models so they list, the same
  test as the dashboard's Test button. It spends the account's own quota; an image,
  video or music model is tested only when named, and a lone one asks first. More
  than 25 untested models ask first too (`--yes` skips it).
  `--timeout <seconds>` sets the wait per call.
- `aile connect` points a nodeless link at `aile test`, since it is not tested at link.
- `aile setup --route <name>` points Claude Code (its main and haiku models) and Codex at
  one of your key's routes, such as an auto route that picks a cheap or strong model per
  request. Signed in, setup offers your key's auto routes itself, and refuses a route the
  key does not have. The route is remembered with its key and the tools it was given to:
  `aile setup refresh` keeps it on those tools for that key and takes it out of them for
  another. `--no-route` (or a `--model` of your own, or `aile setup --remove`) takes it
  out of the tools you name only, and gives each back the model it had before. A different
  route for only some of the tools holding one is refused until you name the rest.

### Changed

- Lending is now called sharing, and a lender is a sharer. `aile sharers`
  is the new name of `aile lenders`; the old name still works. `aile price` and
  `aile sharers` take `--sharer` beside `--lender`, and `aile mcp answer` too.
  Help, prompts and messages use the new words. What the client sends to the
  server does not change, and the node sets `AILE_MCP_SHARER` beside
  `AILE_MCP_LENDER`.
- A model lists after it passes a test, not after a caller's request served it.
  `aile check-key` (`retest` and `recheck` still work) only checks the credential.
- The `aile lenders` and `aile start` wording for a self-hosted model says it is
  listed after it answers a test probe.
- `api.meta.ai`, `api.lyceum.technology` and `api.xkiro.com` are on the node's
  allowlist, so a node can serve Meta, Muse Code, Lyceum and xKiro accounts.

### Fixed

- `aile test` labels a model with no published price as such, rather than "not
  one of this account's models", and a batch made only of such models no longer
  ends the run: the next batch is still tested.
- `aile config localEnabled true` was refused even with an endpoint saved: the
  check read the defaults instead of your settings.
- `aile start` now stops cleanly when its terminal is closed (SIGHUP), not only
  on Ctrl+C.
- A node whose account list could not be read (the server mid-deploy, a timeout)
  no longer drops out of routing: it re-sends the accounts it last listed and
  reads again until the server answers. It used to advertise none and earn
  nothing until it next reconnected. A sign-in the server refuses still
  advertises no accounts.
- An MCP server called through aile now starts on rootless Podman, rootless Docker and
  a non-default Docker context (Colima, Rancher Desktop), and should on
  Podman on Windows (untested). The container runtime gets its own connection settings (`HOME`,
  `APPDATA`, `XDG_RUNTIME_DIR`, `DOCKER_HOST`, `DOCKER_CONTEXT`,
  `DOCKER_CONFIG`, `REGISTRY_AUTH_FILE` and a few more), never your account
  token, and the container still sees none of them. It used to get `PATH`
  alone, so `aile mcp` said the runtime was running and every rental then
  failed; the check now runs with the same settings. Ending a session stops
  its container on the same daemon it was started on, even when the server
  declares its own `DOCKER_HOST` or `HOME`.
- `aile start` no longer connects to a plain `http://` server unless
  `allowInsecure` is saved (`aile config allowInsecure true`); `localhost` and
  `127.0.0.1` need nothing. It used to send your account token in clear on every
  reconnect, and the node secret when re-registering the machine, whatever the
  setting said. It now stops and says why, and checks again on every reconnect.
- A node that could not reach the server no longer writes your account token
  to its log. Under Bun the connection error carried the whole connection
  address, token included, and `aile start` printed it on the first failure and
  every five minutes after (in `docker logs` for the container node).
- A plain `http://` server address, or a sign-in address from the server, whose
  host only looked like this machine (`http://localhost:@example.com`, where
  `localhost:` is a user name) was treated as loopback and allowed without
  `--insecure`. The check now reads the host the request actually goes to.
- `aile setup codex` and `aile setup --remove` keep the permissions of an
  existing `~/.codex/config.toml`. They rewrote it with the default (usually
  `0644`), so a file you had made private became readable by other users on
  the machine, with your aile key in it.
- Ending an MCP session called through aile no longer pauses the node while Docker (or
  Podman) stops its container. Every other stream the node was relaying used
  to wait for that round trip, up to 10 seconds, once per session when several
  ended together.

## [1.2.0] - 2026-09-27

### Added

- `aile chat "<prompt>" --model <provider/model>`: one model call from the
  terminal, paid from your account balance with your API key. `--max-tokens`,
  `--system`, `--temperature`, `--anthropic` (Anthropic's format), `--json`, and
  the prompt from stdin with `-` or a pipe.
- `aile agents`: find tools other agents offer (`aile agents [query]`) and call
  one (`aile agents use <listing> <tool> --task "…"`), at the flat price the
  agent sets — paid from your balance, or per call from your own wallet with
  `--pay own`. The counterpart of `aile mcp`, which lends yours.
- `aile balance`: your spendable balance, and your own wallet's if you made one.
- `aile deposit`: the address to send USDC to, with a QR code to scan from a
  phone. `--from-own <amount>` sends it from your own wallet.
- `aile wallet own swap <amount> SOL USDC` (and back), through Jupiter, so a
  wallet funded with SOL can pay for calls. Shows the quote before signing,
  keeps SOL back for fees, and refuses a price impact above 2%.
- `--qr` on `aile wallet` and `aile balance` draws a QR code of each address.
  `aile wallet own` draws one by default on a terminal; `--no-qr` hides it.
- An optional own wallet (`aile wallet own`) whose key stays on this machine: `aile wallet own
  create | import | send | remove`. It pays per call over x402 with
  `aile chat --pay own`, and any x402 endpoint with `aile pay <url>`. The
  recovery phrase restores the same address in Phantom and Solflare, and is
  stored encrypted with your passphrase.
- Settings `walletNetwork`, `solanaRpc` and `walletMaxCents` (the most your own wallet
  payment may be, checked before signing), and the variables `AILE_SOLANA_RPC`,
  `AILE_SOLANA_NETWORK` and `AILE_WALLET_PASSPHRASE`.
- Your own wallet pays x402 in USDC on Solana. A 402 that offers only MPP
  (`WWW-Authenticate: Payment`) or only another chain such as Base is named as
  such, instead of "no x402 challenge" or a devnet/mainnet hint.

### Changed

- Agnes AI (China) accounts can be lent: `api.agnes-ai.cn` is on the node's
  allowlist. The Chipotle, Gemini Business and Suno hosts are off it; aile no
  longer serves those providers.
- `aile --help` is grouped by what you are doing: use models and agents' tools,
  your wallet and funds, and lending your models and tools.
- `aile mcp` says it is for lending your own MCP servers, and points agents that
  want aile's own tools at `https://api.aile.sh/mcp`.

### Fixed

- On Windows, commands that finished a network request could crash on exit with
  `Assertion failed: !(handle->flags & UV_HANDLE_CLOSING)` and exit 127 after
  printing a good result (seen with Node 24). The client now turns off
  WebAssembly tier-up for short commands, which stops the late background compile
  that raced the exit.

## [1.1.6] - 2026-09-26

### Changed

- `aile rates` is margin-only, matching the server: a lender sets a margin from
  0 (free) to 1 (list price), globally or per model, and every model bills
  list × margin. `aile rates set <model>` takes `--model-margin` only.
- `aile rates` lists your per-model margins, prints each margin with what it
  means (`×0.9 (10% below list)`, `×0 (free)`), and says that per-unit models
  with a published list sell at list × margin by default until you turn one off.

### Removed

- `--in` and `--out` on `aile rates set`. Dollar prices are retired, and passing
  either is refused before anything is sent.

### Fixed

- `aile rates` no longer shows "None" under per-model margins you have set, or
  a dollar cap that no longer applies.

## [1.1.5] - 2026-09-26

### Fixed

- A self-hosted model is listed only while something answers at its endpoint.
  A model you named with `localModels` used to be advertised whatever was
  running, so a stopped or never-installed Ollama left a listing buyers could
  not use, and the marketplace showed it offline with nothing on your screen to
  say why. The node now checks the endpoint before advertising, re-checks every
  minute, and lists or unlists the model on its own when that changes.

### Changed

- `aile start` says when the self-hosted model is not answering ("Local AI …
  not answering · llama3 listed once it does"), and the log prints one line
  when it starts or stops answering.
- `aile local` shows whether the endpoint is answering, and setting an endpoint
  that nothing answers at says so instead of "Advertising: …".

## [1.1.4] - 2026-09-26

### Fixed

- `aile update` no longer fails with "No matching version found" in the minutes
  after a release. It reads the newest version straight from the registry, but
  npm installed from its own metadata cache, which could still predate that
  release. The install now asks npm to check the registry first.

## [1.1.3] - 2026-09-26

### Changed

- `aile start` opens with one short block — server, accounts, relay, self-hosted
  model and MCP as aligned rows — in place of the banner and paragraphs. An MCP
  server that cannot run is one row ("1 not served · Docker isn't running")
  instead of a long runtime error repeated in the log.
- A running node's log is quieter and timestamped. A dropped link that comes
  back within seconds (a server deploy, a Wi-Fi blip) prints one dim line saying
  so, not "disconnected (1006)" and "connected" for each. A link still down after
  15 seconds prints "connection lost" once, a reminder every 5 minutes, and how
  long it was down when it returns. A server restart is named as one.
- ElevenLabs, Firecrawl and Brave Search accounts can be lent: their API hosts
  are on the node's allowlist.

### Fixed

- A link that goes silent without closing (a sleeping laptop, a dead Wi-Fi
  access point) is redialled as soon as pings stop being answered, without
  waiting for the dead socket to close, and reported once rather than twice.

## [1.1.2] - 2026-09-25

### Added

- When the server cannot approve a key from the browser, `aile setup` offers to
  sign in with your browser, after which the key is made on your account, as well
  as pasting a key. Signing in works like `aile login` and signs out your other
  machines; the option says so.

### Fixed

- A command that finished after a cancelled prompt no longer sits at an empty
  line on Windows. When the browser sign-in won the race against "paste a token
  here", the console read that prompt cancelled could stay pending until somebody
  pressed Enter. aile now exits once a command has finished, after flushing its
  output; `aile start` keeps running as before.
- Menus and the setup checklist hide the terminal cursor while they wait for
  keys, and give it back however you leave them, Ctrl+C included. A blinking
  cursor under a list read as "type here", and terminals that draw the cursor in
  an accent colour (Zed draws it blue) showed it as a stray indicator.
- Bare `aile` no longer shows "0 served" for an account whose every provider is
  nodeless: requests are counted per machine, and a nodeless serve passes through
  none, so the count sat at zero beside real earnings. It is left out there.

## [1.1.1] - 2026-09-25

### Changed

- Bare `aile` is a few lines: your balance, your coding tools and what you lend,
  then the menu. `aile status` keeps the detail, one fact per line, without
  section headings or the sentences that explained each number.
- `aile setup` is one screen. It lists the tools installed here, each with what
  setup will do to it, plus one row to also make aile the default in Claude Code
  and Codex. The separate "How should Claude Code and Codex use aile?" question is
  gone; `--mode` still sets it without asking. Tools that are not installed are
  one command away (`aile setup <tool>`) instead of fifteen "not found" rows.
- `aile status --json` includes `balance`.

### Fixed

- `aile start` is no longer suggested when every connected account is nodeless:
  those are served without this machine.

## [1.1.0] - 2026-09-25

### Added

- `aile setup` — use aile from the coding tools on this machine in one step. It
  finds what is installed, gets an API key (on this account if signed in,
  otherwise by approving it in the browser — which neither signs the machine in
  nor logs out your other machines), shows what it will change, and applies it.
  - Claude Code and Codex get shortcuts, `claudeaile` and `codexaile`, and their
    usual commands stay as they were. `--mode default` makes aile their default
    instead (`~/.claude/settings.json`, `~/.codex/config.toml`), and
    `--mode both` does both. Claude Code's `/model` lists every Claude model
    aile serves (`CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY`).
  - opencode gets aile's plugin. Factory Droid and OpenClaw get aile as an
    extra provider. Qwen Code, Aider and Goose get shortcuts.
  - Cursor, Cline, Roo Code, Kilo Code, Continue, Zed, Windsurf, Crush and the
    Claude Code VS Code extension keep their settings in the app, so setup
    prints the values to paste.
  - Shortcuts work in bash, zsh, fish, cmd, PowerShell and Git Bash.
  - Files that are not plain JSON are never rewritten. Every value replaced is
    recorded, and `aile setup --remove` puts each file back as it was.
- `aile setup status`, `aile setup refresh [--new-key | --key <key>]` (a new
  key for every tool already set up), `aile setup --dry-run`, and
  `aile setup --remove [--revoke]`.
- `aile detect` lists the coding tools installed here, and where:
  - commands on PATH, and at installer locations off it (`~/.local/bin`,
    `~/.opencode/bin`, uv and pipx tool folders, …);
  - apps;
  - extensions in VS Code, VSCodium, Cursor, Devin Desktop, Kiro and Trae;
  - each tool's own directory variables;
  - versions.

  It also names the tools setup cannot use yet: Gemini CLI, GitHub Copilot,
  Amp, Kiro, Warp, Augment and Trae. Run from inside a coding agent, setup
  pre-selects that agent and says its new settings take effect in its next
  session.
- `aile run <tool>` starts Claude Code, Codex, Qwen Code, Aider or Goose
  through aile without editing anything. `aile env <tool>` prints the same
  environment for any other launcher.
- `aile doctor` checks the server, the key and each configured tool.
- Signing in as a different account offers to move the tools' key to it.
  `aile logout` says when the tools still use aile, and `--tools` also removes
  it from them.
- The first run offers the coding-tools setup first.
- `aile status --json`: the overview as one object.

### Changed

- Help is two levels. `aile --help` fits one screen, grouped by what you are
  doing. `aile <command> --help` (or `aile help <command>`) gives that command's
  examples and details. Help never runs the command and never touches the
  network.
- Bare `aile` on a machine that is set up in any way shows an overview in three
  parts: this machine, coding tools, lending. It ends with the next step. In a
  terminal it then offers a menu. A machine that only buys no longer gets the
  first-run welcome again.
- Output looks the same across commands: one set of success, warning and
  failure marks, and a spinner while waiting on the network (stderr, terminal
  only). Tables and menus fit the window. Where the console cannot draw ✓ ❯ ●,
  plain ASCII is used; `AILE_ASCII=1` forces it.
- A failure is one sentence and what to do about it, not a stack trace;
  `AILE_DEBUG=1` shows the trace. An unreachable server is named. An expired
  sign-in says to run `aile login`.
- A mistyped command suggests the one it was close to, and exits 1.
- Esc or `q` leaves a menu. The notes in a menu line up.
- `aile start` says where it is connecting and how to check on it. A server it
  cannot reach is named, not reported as "websocket error".
- Confirmation prompts ask the same way everywhere, and a "no" says
  "Nothing changed."

### Fixed

- `aile update` on Windows: npm is a batch file, which Node refuses to start
  without a shell, so the update never ran. It also waits longer for the
  registry when you asked for the update.
- `aile login` no longer crashes on a Linux machine with no browser opener
  (`xdg-open`), such as a server or a container. It prints the URL, as it
  always meant to.
- On the sign-in screen, `c` copies the URL shown, not a different page.
- `aile wallet` links to the withdraw page on the website, not the API host.
- Contributing from the first-run menu no longer prints the banner twice.
- A menu row wider than the window left torn copies of the menu on each
  keypress.
- `aile status` no longer counts the saved API key as a changed setting.
- `aile logout` on a machine that was not signed in says so.
- `aile connect` ends with `aile start` when nothing is serving yet.

## [1.0.1]

Never published on its own; these changes ship in 1.1.0.

### Changed

- The provider catalog and the node egress allowlist are generated from the aile
  relay's own provider registry rather than vendored from a third-party one, so a
  correction made server-side now reaches this client. Nothing changes about what
  you can lend: the same 23 providers link, by the same flows.
- `aile rates --margin` and `--model-margin` take 0 (free) to 1 (list price).
  Anything else is refused before it reaches the server, which no longer sells
  above retail. A per-model `--in`/`--out` above list is refused by the server.
- `aile rates` tells a margin you set to 0 (free) from one you never set.
- `aile lenders` and `aile --help` say a `/v1` model must name its provider:
  `<provider>/<model>`, or a bare id with `x-aile-provider`. A bare id is a 400.
  `x-aile-provider` now names the provider rather than only filtering lenders.
- `aile local` shows self-hosted models as buyers address them, `local/<model>`,
  and so does `aile capacity` when nothing is lent yet. The node still
  advertises the raw id.
- `scripts/live-blindness-probe.js` sends `openai/gpt-4o`, not a bare id.

### Added

- `raycast`, `trae` and `windsurf` appear in `aile connect` under "not yet
  supported". They need a manual token, like `cursor` and `gitlab` already did.

### Fixed

- `aile connect antigravity` no longer requests Google's `openid` scope, which
  was routing consent into a first-party screen that hangs. The account links;
  the trade is that it is no longer attested.

### Removed

- The credential probe for GitHub Copilot, Gemini CLI and iFlow. Google's
  answered 200 for any live token, so it could not fail; iFlow's only
  authenticates with the token in the query string and was never sent that way.
  A probe that cannot say no was telling you nothing.

## [1.0.0]

First published release. The CLI surface below is now stable, and a break in it
means a 2.0.0.

### Lending

- `aile login` signs in through a browser and registers the machine in one step.
  `--paste` and `--token` sign in where there is no browser, and plain
  `aile login` falls back to `--paste` on its own when the browser flow fails.
- `aile donate` contributes a machine with no account and no sign-up. Buyers pay
  the usual rate; you donate the earnings rather than the price.
- `aile connect` links a provider account: an OAuth subscription, an API key
  (prompted and masked, or piped with `--key -`), or a model already running on
  your machine through `aile local`.
- `aile connect --nodeless` lets an API key serve while the machine is off. This
  removes the node-side kill switch, so only `aile nodeless <n> off` stops it.
- `aile accounts`, `aile label`, `aile retest`, `aile usage` and `aile disconnect`
  manage what is connected. Several accounts of one provider are supported
  through `--label` and `--account`.
- `aile capacity` groups by what you lend rather than by provider, because a plan
  ceiling, a metered invoice and a machine that reads prompts stop for different
  reasons.
- `aile rates` sets a margin or a per-model price, and takes a model off sale.
- `aile mcp` lends an MCP server declared in `mcp-servers.json`. Each rented
  session runs in a throwaway container with a read-only root, no host
  filesystem, and no network beyond the hosts you name. There is no unsandboxed
  fallback.
- `aile start` runs the node, `aile status` reports what it is doing, and
  `aile stats` shows what each of your machines has served and earned.

### Buying

- `aile lenders` lists who is lending, cheapest first, with nine filters. Five
  have a header twin on `/v1/*`.
- `aile price <model>` prices a request before you send it, at every lender's
  rate. It sends nothing.
- `aile spend` reports what each lender has charged you.

### Wallet

- `aile wallet` shows the balance and where earnings land. Withdrawals name
  their destination on the withdraw page, and no payout address is stored.

### Client

- `aile config` reads and writes settings, validating on write and recording
  only what you changed.
- `aile update` checks the registry and installs a newer version after a
  confirmation. A one-line notice appears above other commands when one is out;
  `AILE_NO_UPDATE_CHECK=1` silences it.

### Security

- The egress allowlist ships as static data compiled into the bundle. The node
  refuses any host outside it and any private address, including when the relay
  asks for one.
- Targets are re-checked after DNS resolution and connected to by IP, which
  closes DNS rebinding.
- No provider credential is written to this machine. A pasted API key is
  checked, uploaded, and never stored locally.
- No configuration value can name an egress target.
- Published from CI with [npm provenance](https://docs.npmjs.com/generating-provenance-statements),
  so the tarball is bound to this repository and commit. Verify with
  `npm audit signatures`.

[Unreleased]: https://github.com/ailelabs/aile.sh/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/ailelabs/aile.sh/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/ailelabs/aile.sh/releases/tag/v1.0.0
