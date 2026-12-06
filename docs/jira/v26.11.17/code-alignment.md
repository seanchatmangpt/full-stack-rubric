# code-alignment — full-stack-rubric v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/full-stack-rubric`
- Branch at generation: main
- HEAD: 80acead54c42f27806a4e9e6c2f11a4f186a6148
- Tracked files: 790
- Tracked docs markdown: 47

## Build manifests (tracked at the commit above)
- `package.json`
- `Dockerfile`
- `CLAUDE.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 20
- `.claude`: 153
- `.claude-flow`: 4
- `.github`: 2
- `.hive-mind`: 9
- `.swarm`: 1
- `app`: 23
- `content`: 66
- `docs`: 47
- `memory`: 2
- `monitoring`: 1
- `my-app`: 140
- `nginx`: 1
- `public`: 1
- `scripts`: 2
- `server`: 7
- `tests`: 202
- `tools`: 1
- `vendors`: 108

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/full-stack-rubric
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
