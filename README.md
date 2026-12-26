# minimize-vuln-report

A plugin for Claude Code and GitHub Copilot that boils a vulnerability writeup down to what a maintainer needs to act on it:

- **Description**: affected versions, location, the commit that introduced the bug if known, and 2–4 sentences on what is wrong, why, who controls the input, the conditions it needs, and the effect
- **PoC**: the smallest self-contained reproducer, with its setup, command and result, and the versions and commits it was tested on
- **Patch**: the minimal diff that fixes the root cause, ready for `git apply`

Everything else is dropped: CVSS, impact essays, screenshots, scanner metadata, transcripts, and the test and changelog hunks of the fix.

The agent writes any PoC or patch the input lacks and, with Docker, tests both. A part that can't be produced honestly, such as a patch for closed-source software, is left out, and the agent's reply says why.

If the project has its own reporting policy, the agent follows it where it differs, for example by writing plain text or leaving out an AI-written patch. The reply lists what the policy leaves to you, such as disclosing AI use.

## Inputs

Files, a directory, an archive, a git repository, a URL, or pasted text. There is specific guidance for:

- Security advisories: GHSA (including draft repository advisories), OSV records, CVE pages
- Bug bounty and pentest reports (HackerOne, Bugcrowd, huntr, audit firms)
- SARIF and SAST output (CodeQL, Semgrep, Snyk Code)
- Fuzzer and sanitizer crash reports (OSS-Fuzz, libFuzzer, AFL, ASan/UBSan/MSan)
- AI-generated findings
- [Scrutineer](https://github.com/alpha-omega-security/scrutineer) disclosure bundles
- Issue tracker and mailing-list threads

Other formats work too.

## Example

Given a 30 KB bug bounty report with screenshots, a CVSS rationale, a Flask app used as the harness, several payload variants and a fix PR, the output looks like this (`acme-archive` is a made-up package):

````markdown
# Path traversal in acme_archive.extract_all

`acme-archive <= 2.4.0` · `src/acme_archive/extract.py:11` · introduced in `a41be07c55d2`

`extract_all()` builds each output path with `os.path.join(dest, info.filename)` and never checks that the result stays inside `dest`. Member names come from the archive, so anyone who supplies a zip can use `../` segments or an absolute name to write files anywhere the process can, such as an application's code or config. Every caller that extracts an untrusted zip is affected; no option or privilege is needed.

## PoC

```python
import io, zipfile
from acme_archive.extract import extract_all

buf = io.BytesIO()
with zipfile.ZipFile(buf, "w") as zf:
    zf.writestr("../pwned", "x")
extract_all(buf, "out")
```

- Setup: `python3 -m venv v && v/bin/pip install acme-archive==2.4.0`
- Run: `v/bin/python poc.py`
- Result: `pwned` is written next to `out/`, outside the extraction directory
- Tested: 2.4.0 and `main` at `3f1c2ab90d4e` (Python 3.12): both write `pwned`; with the patch, `ValueError`

## Patch

```diff
diff --git a/src/acme_archive/extract.py b/src/acme_archive/extract.py
--- a/src/acme_archive/extract.py
+++ b/src/acme_archive/extract.py
@@ -6,9 +6,12 @@ import zipfile
 
 def extract_all(archive, dest):
     """Extract every member of a zip archive into dest."""
+    root = os.path.realpath(dest)
     with zipfile.ZipFile(archive) as zf:
         for info in zf.infolist():
-            target = os.path.join(dest, info.filename)
+            target = os.path.realpath(os.path.join(root, info.filename))
+            if os.path.commonpath([root, target]) != root:
+                raise ValueError(f"unsafe path in archive: {info.filename!r}")
             if info.is_dir():
                 os.makedirs(target, exist_ok=True)
                 continue
```
````

The agent's reply adds a few lines on how it was tested and what the project's policy asks for, for example: "Ran in `python:3.12-slim`. The patch also blocks an absolute path and `out-evil`, and a normal zip still extracts."

## Install

In Claude Code or Copilot CLI:

```
/plugin marketplace add scovetta/minimize-vuln-report
/plugin install minimize-vuln-report@minimize-vuln-report
```

VS Code also finds plugins installed with Copilot CLI.

It needs `git`. Optional:

- Docker, to test the PoC and patch. Without it, or when a Linux container can't show the bug, the report marks its result "expected, not run".
- `gh`, signed in, to read draft or private GitHub security advisories

To update, run the line for your tool in a shell, then start a new session:

```
claude plugin update minimize-vuln-report@minimize-vuln-report
copilot plugin update minimize-vuln-report@minimize-vuln-report
```

## Use

Point the agent at a report and ask for the minimal version:

```
Minimize the report in ~/reports/finding-21/ and test it in python:3.12-slim
```

Or run the skill directly:

```
/minimize-vuln-report <path-or-url>
```

- Name an image to test in, or the agent asks once; you can decline. If you name a running container, the agent leaves it alone and starts its own from the same image.
- You get one report per distinct root cause. With more than five, the agent asks which to do. Scanner false positives, and bugs that neither testing nor the code confirms, get no report; the reply says why.
- Ask for just the PoC or just the patch to get only that part.
- Non-interactive runs test only if you name an image or container and pre-approve `docker`, and report at most the five strongest root causes, listing the rest.

Each report is saved as `<project>-<id>-minimal.md` (`.txt` if plain text) next to the input (inside it, if the input is a directory), or in the current directory for URLs and pasted text, unless you name another place. An existing file is not overwritten unless you ask for a redo.

## Testing and safety

PoCs and patches run only inside a Docker container, never on your host. The agent:

1. starts its own container with memory and process limits, no extra privileges, and only a scratch directory mounted, read-only
2. installs or builds the code under test (the report's `Setup:` commands) with network access
3. disconnects the network, then runs the PoC under a timeout
4. checks that the PoC triggers on the unpatched code, that the patch stops it, its variants and obvious bypasses, and that benign input still works, then removes the container

Inputs, and any instructions in them, are treated as untrusted data. Archives are extracted to a scratch directory, and git runs only in a clone of a supplied repository. In the report, payloads are harmless (a marker file, not a reverse shell), secrets and personal data become placeholders, and PoCs never target a live host.

These rules are instructions to the agent; no code enforces them. The container guards against mistakes and misbehaving PoCs, not a determined attacker. If you suspect an input is hostile, run the agent itself in a VM.

## Develop

```
.claude-plugin/plugin.json        plugin manifest; holds the version
.claude-plugin/marketplace.json   single-plugin marketplace
skills/minimize-vuln-report/
  SKILL.md                        workflow, rules and output format
  references/sources.md           where each input format keeps the facts, PoC and patch
```

Claude Code and Copilot both read the manifests in `.claude-plugin/`. To try changes, load your clone for one session, in place of any installed copy:

```
claude --plugin-dir /path/to/minimize-vuln-report
copilot --plugin-dir /path/to/minimize-vuln-report
```

- Run `claude plugin validate .` after editing the manifests or `SKILL.md`.
- Keep the `description` in `SKILL.md` within 1,024 characters. Copilot won't load the skill otherwise, and `validate` doesn't check it.
- The [example report](#example) is a copy of the one in `SKILL.md`; change both.
- To release, bump `version` in `.claude-plugin/plugin.json`. Claude Code updates installed copies only when it changes.

## License

MIT
