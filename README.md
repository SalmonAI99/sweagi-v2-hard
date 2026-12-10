# SWE-AGI-v2 hard: deepseek-flash / codex

Submitter: thomas (abc@moonbitlang.com).

This is a custom SWE-AGI-v2 task submission evaluated with a ProgramBench adapter,
not an attempt at the upstream black-box ProgramBench task protocol.
The model/provider are deepseek-flash / deepseek and the scaffold is codex, as
reported by the submitter. Model and scaffold open-source status were confirmed
by the submitter. Exact agent settings and versions are not available in every
source project; they have not been inferred.

## Contents and results

All eight projects labeled `hard` in SWE-AGI-v2's `eval/codex/projects.json`:
c99, cdcl, ecma262, html5, jq, lua, python, and r6rs.
The per-instance evaluation files and `_stats/score.json` are authoritative.
Failures are retained, not filtered out. The headline calculated by ProgramBench
uses its full installed catalog, not only these eight projects.

Trajectories were converted from available JSONL logs for c99, html5, jq, lua,
and python. No trace was available for cdcl, ecma262, or r6rs, so none was fabricated.
Converted display turns are not API-call counts. Token usage is aggregate;
per-event timing and costs are unknown.

## Evaluation

Use the matching ProgramBench checkout with these eight custom task definitions
and its `scripts/c99/prepare_hard.py` adapter. The local test blobs are required;
they are not hosted by the upstream ProgramBench blob store.

```bash
PROGRAMBENCH_BLOB_DIR=/absolute/path/to/sweagi-hard/blobs \
PROGRAMBENCH_DOCKER_ORG=local \
uv run programbench eval /absolute/path/to/sweagi-v2-hard \
  --image-tag sweagi --filter 'sweagi__.*' --force
uv run programbench submit package /absolute/path/to/sweagi-v2-hard
uv run programbench submit verify /absolute/path/to/sweagi-v2-hard
```

The shared image uses Moon 0.1.20261207 and Node.js 22 on Linux amd64.
Tests and specifications are restored from the authoritative SWE-AGI-v2 tasks
directory, with fixture trees. CDCL's DIMACS fixtures come from the server-data
project because the task source does not bundle them. Duplicate Lua test names
receive a stable case-index suffix without changing test bodies or expectations.
Existing solution prebuild hooks normalize legacy MoonBit test syntax.

Raw source snapshots and private test blobs remain outside this publishable run.
Review traces and implementation archives before publication. The website and
registry must use the same custom task catalog to recognize these instance IDs.
No public upload or registry PR has been performed.
