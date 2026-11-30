# M3.4 — Pinned aggregate parser regression evidence

Date: 2026-11-30 | Task M3.4.c, issue [#151](https://github.com/trlanka007/scribe-relay/issues/151)

## Execution

Ran the unchanged `spikes/m3/parsers/run_regression.py` from a detached checkout of the latest fetched `origin/main`, commit `c02b9dd2e0acd2943877068045e2c8c3025a4b3e`. The checkout was clean before execution. It was created with `core.autocrlf=false`; `git ls-files --eol` reported `i/lf w/lf` for all ten manifest inputs. The isolated virtual environment and JSON output were outside the checkout under `%TEMP%`.

Environment: Windows 11 (`10.0.26300-SP0`), Python 3.12.10, pip 25.0.1. Installed `requirements.txt` without changing it:

```powershell
python -m venv $venv
& "$venv\Scripts\python.exe" -m pip install --disable-pip-version-check -r "$checkout\spikes\m3\parsers\requirements.txt"
Push-Location $checkout
& "$venv\Scripts\python.exe" -B spikes\m3\parsers\run_regression.py | Out-File -Encoding utf8 $out
Pop-Location
```

The commands ran with `$checkout` set to the detached worktree and `$venv`/`$out` set to separate `%TEMP%` paths. The runner's exit code was 0.

| Direct requirement | Installed |
|---|---:|
| markdown-it-py | 4.2.0 |
| mistune | 3.3.4 |
| python-docx | 1.2.0 |
| Pillow | 13.0.0 |

Resolved environment packages: `lxml==6.2.1`, `mdurl==0.1.2`, `typing_extensions==4.16.0` (plus the direct requirements and pip). The runner reported `pins_match: true`.

## Blob verification

The runner compared these actual working-tree Git blob identities with its manifest; all ten matched (`blobs_match: true`).

| Input | Actual Git blob |
|---|---|
| `safety_probe.py` | `ee9d3a953b294fbf9c2cba3de54548fe511ceedd` |
| `opc_probe.py` | `cf5c48a6ec1623e2c7a89bbfab256db81c599b05` |
| `integrated_probe.py` | `cba2614ab39575a3a4a6ffa19823988fb1106bf1` |
| `package_probe.py` | `ea634c302ae6a6a31237d5fe7462aaa27e30949e` |
| `generated_probe.py` | `a058788dd08819a87c92fc0da0c8137e6c58c2f2` |
| `markdown_probe.py` | `d3feb144e03e70b9d99ec0800c7d5e25ec4ec38f` |
| `disposition_probe.py` | `7f5f605728ba3e816b114f5c1b650a1c18162888` |
| `compare.py` | `1553fbd66df91a3f4318a674345ab9953b5c231e` |
| `fixture.md` | `783bc9d63f45425fa41aa27d8e4237f7f63131da` |
| `requirements.txt` | `9a763a05332a1553a86db983e5832a1ef37e7031` |

## Script results

Every listed child process returned 0; none timed out. The seven unittest probes reported `OK`, for 49 passing test methods in total. `compare.py` returned 0 and emitted its JSON comparison report.

| Script | Result |
|---|---|
| `safety_probe.py` | 11 tests, OK (0.008s) |
| `opc_probe.py` | 11 tests, OK (0.003s) |
| `integrated_probe.py` | 5 tests, OK (0.017s) |
| `package_probe.py` | 5 tests, OK (0.257s) |
| `generated_probe.py` | 4 tests, OK (0.447s) |
| `markdown_probe.py` | 6 tests, OK (0.014s) |
| `disposition_probe.py` | 7 tests, OK (0.001s) |
| `compare.py` | exit 0; comparison JSON emitted |

`compare.py` reported the fixture SHA-256 `169d699993517435c87ee15388b718141a38799a1149a0ec4a9f20200fa5410e`. Both Markdown parsers exposed the expected synthetic structure; their extracted link/image inventories differed, including Mistune retaining the fixture's `javascript:` target. This confirms the comparison observed a parser difference, not that either parser output is safe for publishing. For the generated DOCX, package body order was `p,p,p,p,p,tbl,p,p,p,sectPr`; table cells and one image reference were present in separate inventories, while paragraph-only text omitted the table and image placement.

The full aggregate runner returned exit code 0 with matching pins, matching blobs, and eight successful script results. These are bounded synthetic-fixture feasibility results only; they do not establish complete document fidelity, safety for arbitrary uploaded files, destination compatibility, or production readiness. No production code, dependencies, fixtures, parser pins, or runner checks were changed. The [aggregate runner JSON](parser-pinned-regression-2026-11-30.json) was recovered from the temporary execution directory and reviewed for sensitive content. Its UTF-8 BOM was removed and CRLF line endings normalized to LF; the recorded JSON values were unchanged. Its recorded blob identities match the baseline above; the JSON itself does not record the source commit.
