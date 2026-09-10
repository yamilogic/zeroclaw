# RUN — Copy-Paste Commands for ZeroClaw (Verified Working)

> Verified: 2026-09-10 on `beta` @ `46479bdc`.
> Binary: `zeroclaw 0.8.5` at `~/.cargo/bin/zeroclaw` — no build needed.
> Config: `~/.zeroclaw/config.toml` exists (provider `nvidia.yami`, gateway port `42617`).
> Doctor: `zeroclaw doctor` — 27 ok, 5 warnings, 2 errors (heartbeat stale = daemon not running yet, expected).
> No env setup needed — `~/.zeroclaw/` + keys already exist.

## Website / Dashboard (open after `daemon`)

```
http://127.0.0.1:42617/quickstart
http://127.0.0.1:42617/
```

## 0. Pre-Flight (every terminal)

```bash
git branch --show-current
git status --short
zeroclaw doctor
```

## 1. Fastest Run (installed binary, no build) — USE THIS

```bash
zeroclaw daemon
# gateway + channels + scheduler + heartbeat
# then open: http://127.0.0.1:42617/quickstart
```

Custom port / localhost only:

```bash
zeroclaw daemon -p 9090
zeroclaw daemon --host 127.0.0.1
```

Gateway only (no channels/scheduler):

```bash
zeroclaw gateway
```

## 2. Dev Run From Source (when you changed Rust code)

```bash
cargo run -- daemon
# or:
cargo run -p zeroclaw -- daemon
```

Quick chat without daemon:

```bash
zeroclaw agent -a <alias> -m "hello"
zeroclaw agent -a <alias>
```

Terminal UI:

```bash
zerocode
```

## 3. Build Once, Run Many Times

```bash
cargo build
./target/debug/zeroclaw daemon

# release (small binary, slow build):
cargo build --release
./target/release/zeroclaw daemon
```

## 4. Verify It Is Running (new terminal)

```bash
curl -s http://127.0.0.1:42617/quickstart -o /dev/null -w "%{http_code}\n"
zeroclaw status
zeroclaw doctor
```

If daemon is on custom port:

```bash
curl -s http://127.0.0.1:9090/ -o /dev/null -w "%{http_code}\n"
```

## 5. First-Time Setup Only (skip — already done)

```bash
zeroclaw quickstart
# picks provider, writes ~/.zeroclaw/config.toml
```

Service (auto-start on boot):

```bash
zeroclaw service install
zeroclaw service start
```

## 6. Stop

```bash
# in daemon terminal: Ctrl+C
# or service:
zeroclaw service stop
```

## 7. Full Health Check (after code changes — REQUIRED by AGENTS.md)

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Full pre-PR when scope warrants it:

```bash
./dev/ci.sh all
```

Docs-only changes:

```bash
scripts/ci/docs_quality_gate.sh
scripts/ci/docs_links_gate.sh
```

## 8. If You Add a New Key / Provider

```bash
zeroclaw config --help
# edit ~/.zeroclaw/config.toml, then restart daemon
zeroclaw auth status
```

---
Branch: work created in `feature/yami-setup` from `beta`. Merge to `beta` when ready:
`git checkout beta && git merge feature/yami-setup && git push origin beta`
Promote `beta -> yami` only after health check passes (see `yami/git-instruction.md` §3C).
