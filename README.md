# depcooldown-lite: dependency cooldown check that fails CI when a pinned PyPI or npm package is too new

[![PyPI](https://img.shields.io/pypi/v/depcooldown-lite)](https://pypi.org/project/depcooldown-lite/)

depcooldown-lite helps with a dependency cooldown for the pins you already committed: it reads a `requirements.txt` or `package-lock.json`, asks the public PyPI / npm registry when each pinned version was published, and exits `1` if any is younger than `--cooldown` days (default 7). One file, Python 3.9+ standard library only, read-only, MIT.

- Optional `pip install`, or just download the one file. One file per run, no config, no state.
- Flags: `--cooldown`, `--json`, `--version`. After `pip install`, use `depcooldown-lite` in place of `python3 depcooldown_lite.py`.

Need `poetry.lock` / `uv.lock` / pnpm / Yarn, a suggested older version, or an offline cache? That is the full [DepCooldown](https://py-forge.com/products/depcooldown-dependency-release-age-gate?utm_source=github&utm_medium=readme&utm_campaign=depcooldown-lite) (one-time payment, yours to keep, no subscription). A table later in this README lists what lite does and what the paid tool adds. Or get every PyForge tool, current and future, with the [All-Access Pass](https://py-forge.com/pass?utm_source=github&utm_medium=readme&utm_campaign=depcooldown-lite) ($99, one payment).

## Install

```bash
pip install depcooldown-lite
# or: pipx install depcooldown-lite
depcooldown-lite --help
```

Or download the single file (Python 3.9+, stdlib only, no extra packages):

```bash
curl -fsSLO https://raw.githubusercontent.com/alessio1999xx-debug/depcooldown-lite/main/depcooldown_lite.py
python3 depcooldown_lite.py --help
```

## Check a requirements.txt or package-lock.json for releases that are too new

```bash
python3 depcooldown_lite.py requirements.txt
# Recorded 25 Nov 2026, Europe/Rome. Ages change as time passes.
# 2 pinned pypi packages in requirements.txt, cooldown 7 days
#   OK         requests==2.32.3  (909.3 days old)
#   OK         urllib3==2.2.3  (803.5 days old)
# OK: nothing inside the cooldown

python3 depcooldown_lite.py package-lock.json --cooldown 3
python3 depcooldown_lite.py requirements.txt --json
```

Only exact pins are checked (`name==version` lines in requirements files, every resolved package in `package-lock.json` v1/v2/v3). Ranges like `flask>=2` are skipped. A version the registry can't confirm is shown as `UNVERIFIED` and does not fail the run.

## Exit codes for CI

| Exit code | Meaning |
| --- | --- |
| `0` | No pinned version is younger than `--cooldown` days |
| `1` | At least one pinned version was published fewer than `--cooldown` days ago |
| `2` | Bad arguments, missing file, or a file type the lite version doesn't read |

```yaml
# any CI: run it as a step before installing
- run: curl -fsSLO https://raw.githubusercontent.com/alessio1999xx-debug/depcooldown-lite/main/depcooldown_lite.py && python3 depcooldown_lite.py requirements.txt
```

## Already using pip --uploaded-prior-to or uv exclude-newer?

New pip versions have `--uploaded-prior-to` and uv has `exclude-newer`, which stop the resolver from picking very new releases at install time. If those cover you, use them. depcooldown-lite is for checking the pins you **already** committed, in Python and npm projects alike, with a plain exit code.

## depcooldown-lite vs DepCooldown

depcooldown-lite checks one `requirements*.txt` or `package-lock.json` against the live registry and tells you which pins are too new. That's it.

| Capability | Lite (free) | Paid DepCooldown |
| --- | --- | --- |
| Files | One `requirements*.txt` or `package-lock.json` | Also `pyproject.toml`, `poetry.lock`, `uv.lock`, `npm-shrinkwrap.json`, `pnpm-lock.yaml` and `yarn.lock` |
| Live registry age check, configurable `--cooldown` | Yes | Yes |
| Suggest an older version already outside the cooldown | No | Yes |
| `--diff-base` for brand-new deps and major version jumps | No | Yes |
| Offline mode (local JSON cache of registry dates) | No | Yes |
| Reviewed, expiring allow-list overrides | No | Yes (`--allow`, `--allow-file`) |
| Output | Plain text or `--json` | Text plus a Markdown CI summary (`--markdown-summary`) |

One-time payment, yours to keep. No subscription. Full tool: [DepCooldown](https://py-forge.com/products/depcooldown-dependency-release-age-gate?utm_source=github&utm_medium=readme&utm_campaign=depcooldown-lite). Or get every PyForge tool, current and future, with the [All-Access Pass](https://py-forge.com/pass?utm_source=github&utm_medium=readme&utm_campaign=depcooldown-lite) ($99, one payment).

See also [pthguard-lite](https://github.com/alessio1999xx-debug/pthguard-lite), which scans a virtualenv for `.pth` startup backdoors.

## Tests

```bash
python3 test_depcooldown_lite.py
```

The tests are offline: registry answers are faked.

## More free tools from the same author

- [agentconfig-audit-lite](https://github.com/alessio1999xx-debug/agentconfig-audit-lite) — Audit MCP config for secrets: plaintext tokens and unpinned npx/uvx servers in `.mcp.json` and `CLAUDE.md`.
- [agenttrail-scrub-lite](https://github.com/alessio1999xx-debug/agenttrail-scrub-lite) — Claude Code secret scanner: find API keys and tokens leaked in AI agent transcripts.
- [cronpulse-lite](https://github.com/alessio1999xx-debug/cronpulse-lite) — Cron job monitoring in one Python file: alerts to Slack/Discord/webhook on failure or hang.
- [homelab-doctor-lite](https://github.com/alessio1999xx-debug/homelab-doctor-lite) — Read-only homelab health check: stale images, exposed ports, expiring certs, silent cron, disk.
- [imagenudge-lite](https://github.com/alessio1999xx-debug/imagenudge-lite) — Docker image update checker: find running containers with a newer image (digest or tag).
- [pthguard-lite](https://github.com/alessio1999xx-debug/pthguard-lite) — Scan Python site-packages for malicious `.pth` files and startup backdoors.
- [pulseping-lite](https://github.com/alessio1999xx-debug/pulseping-lite) — Check SSL certificate expiry and URL/port uptime from cron.
- [secenv-lite](https://github.com/alessio1999xx-debug/secenv-lite) — Find `.env` files committed to git or missing from `.gitignore`, plus obvious API keys inside.

## License

MIT (this lite version). The full DepCooldown is sold separately under its own license.
