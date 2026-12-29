---
name: bugforge
description: Find bugs in a Python module, generate pytest tests from expected behavior, repair the code and validate the fix using the BugForge multi-agent pipeline (LangGraph + optional local Ollama). Use whenever the user wants to debug, test or repair Python code against a stated specification, mentions BugForge or multi-agent bug analysis, or asks "why does this function give the wrong result", even without naming the tool.
compatibility: Python 3.11, git, pip. Ollama optional (default model qwen2.5-coder:7b).
---

# BugForge agent

Pipeline: Planner → Bug Analysis → Test Generation → Run tests (original) → Repair → Run tests (repaired) → Critic → Gate (bounded revision, max 2).

## Inputs
| Input | Required | Notes |
|---|---|---|
| Python source | yes | One module, up to 100,000 characters |
| Expected behavior | yes | Concrete rules and boundary values. Ask if missing; never infer it from the code |
| Bug report | no | |

## Setup (once)
```bash
git clone https://github.com/kjuhi-18/bugforge
cd bugforge
python -m venv .venv && source .venv/bin/activate   # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
For LLM mode: `ollama pull qwen2.5-coder:7b` and keep Ollama running.

## Safety: ask before executing
Test execution runs the submitted and generated code with the user's own permissions. It is a temporary subprocess with a 20 s timeout, **not a sandbox**. Set `--execute` only after the user confirms the code is trusted. Read LLM-generated tests and repairs before relying on them.

## Run
Save as `run_bugforge.py` in the repo root:
```python
import argparse, json
from pathlib import Path
from orchestrator import Orchestrator

p = argparse.ArgumentParser()
p.add_argument("source")
p.add_argument("--spec", required=True)
p.add_argument("--bug", default="")
p.add_argument("--ollama", action="store_true")
p.add_argument("--execute", action="store_true")
a = p.parse_args()

s = Orchestrator(max_revisions=1).run(
    a.bug, Path(a.source).read_text(encoding="utf-8"), a.spec,
    use_ollama=a.ollama, execution_enabled=a.execute)
Path("report.json").write_text(json.dumps(s.final_report, indent=2, default=str))
Path("corrected_code.py").write_text(s.repair.repaired_code, encoding="utf-8")
print("verdict:", s.critic.verdict)
for label, r in (("original", s.original_execution), ("repaired", s.repaired_execution)):
    print(label, "passed", r.passed, "failed", r.failed, "errors", r.errors, "|", r.note)
print("method:", s.repair.repair_method, "| changes:", s.repair.changes)
print("logs:", s.logs)
```
```bash
python run_bugforge.py examples/buggy_discount.py \
  --spec "Apply a 10% discount when price >= 1000" --execute   # add --ollama for LLM mode
```
For a UI instead: `streamlit run app.py`.

## Interpret results
1. Check `logs` for "fallback" or "failed". In `--ollama` mode, agents silently fall back to rules if a call fails (timeout: `OLLAMA_TIMEOUT_SECONDS`, default 45). Test-generation fallbacks appear in `report.json` under `generation.notes`.
2. Compare original and repaired results. A real fix has a failing original test that now passes.
3. Read the generated test code (`generation.test_code`). A wrong assertion can make a correct function look broken, or pass a bad fix.
4. Show the user a diff of the source and `corrected_code.py`. Do not overwrite their file without approval.

| Verdict | Meaning | Say |
|---|---|---|
| `approve` | Passed available checks | "Passed the generated tests" |
| `warning` | Gaps remain (normal, even after a good fix) | List the gaps |
| `revise` | Issues remain after the revision limit | Not fixed; list the issues |

Never say the code is bug-free.

## Known limits
- Without Ollama, repair only handles an inclusive threshold on a line containing `1000`; specific tests exist only for `calculate_discount`. Other functions get a smoke test calling the first public function with zeros.
- The rule repair skips any line that already contains `>=`, even inside a comment. `examples/buggy_discount.py` has such a comment, so without Ollama it returns `revise` with no patch. Remove the comment or use `--ollama`.
- Static rules cover boundary comparisons, `eval`/`exec` and bare `except`.
- A revision does not pass critic issues or repaired-test failures back to the repair prompt, so a retry may repeat the same fix. When that happens, add the failing case to `--spec` and rerun.
- Single module only; no multi-file projects.
