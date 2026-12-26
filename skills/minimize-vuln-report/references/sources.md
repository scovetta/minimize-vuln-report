# Where the pieces live, by source format

## Scrutineer disclosure bundle

```
scrutineer-<repo>-finding-<id>-disclosure-<date>.md   # disclosure draft: Summary/Impact/Affected/PoC/Fix
scrutineer-finding-<id>-disclosure-<date>.tar.gz
  manifest.json   # repository, finding_id, title, aliases (CVE, GHSA)
  osv.json        # affected ranges, details
  report.md       # Source, Trace, Trust boundary, Validation, Suggested fix, Notes (verify/patch/critic)
  patch.diff      # suggested fix, if there is one
  poc/            # the scan's own files if poc-manifest.json is present; otherwise rebuilt from Validation (run.sh is often a stub)
```

- **Facts**: the `.md` Summary/Impact for wording. The `report.md` Location row, Trace and Source for code-level detail, and Trust boundary for who controls the input and the conditions.
- **PoC**: the reproducer in `report.md`'s *verify* note (it reproduced only if the note says `verify: confirmed`), or the `.md` PoC section. `poc/` may hold more, such as a harness shared with other findings or an exploit in `poc/exploit/`. Take only this finding's reproducer.
- **Patch**: `patch.diff` applies to the commit named under `report.md`'s Suggested fix, but may be untested.
- **Checkout**: Scrutineer scans a shallow clone by default. Clone upstream for history, the version range, or release line numbers.
- **Known quirks**:
  - The OSV `affected` block can name the wrong ecosystem. Use the coordinate from the project's own build file.
  - Probe files may need renaming to match their public class before they compile.

## GitHub Security Advisory (GHSA) / OSV record / CVE page

- **Fetch structured data first**: `https://api.osv.dev/v1/vulns/<ID>` or, on a 404, `https://api.github.com/advisories/<GHSA-ID>` or `https://cveawg.mitre.org/api/cve/<CVE-ID>`. For a CVE, also fetch the GHSA in its `aliases`, which has the package, its versions and often the fix commit.
- **GHSA in neither**: it exists only in its repository, which is common for C and C++ projects. `https://api.github.com/repos/<o>/<r>/security-advisories/<GHSA-ID>` returns it if it is published. Another 404 probably means a draft or private advisory, the usual case for an unfixed bug: read it with `gh api` on the same path, which needs access to the repository's advisories. Its `private_fork`, if set, may hold the fix.
- **Facts**: `summary`/`details`, or the advisory body. Affected ranges come from `affected[].ranges` / `versions`, or the "Affected versions" field. The CVSS vector hints at the conditions (`PR`, `UI`, `AC`, and `AT` in v4), but confirm them in the code and leave the vector out.
- **PoC**: often absent. Look in the `references` for a report or issue, and in the fix for a regression test, often the best seed because it contains a triggering input.
- **Patch**: links to commits or PRs in the project's own repository, whatever their `type`; `FIX` can be another vendor's bulletin. In OSV, a `GIT` range's `fixed` commit is often only a tagged release or the end of a range, so use it only if its diff touches the defect. Fetch the commit diff (`https://github.com/<o>/<r>/commit/<sha>.diff`).
- **No fix link**: look between the last affected and the first fixed release, restricted to the defect file, e.g. `git log --oneline <last-affected-tag>..<first-fixed-tag> -- <file>`. Without a clone, use the GitHub compare view (`/compare/<a>...<b>`) or the commits API with `path=`. You can also search commit messages for the CVE, GHSA or tracker ID (e.g. `TEXT-123`).

## SARIF and SAST output

- **Facts**: in `runs[].results[]`:
  - `ruleId` and `message.text` give the bug class.
  - `locations[].physicalLocation` (artifact URI + region) gives the sink.
  - `codeFlows[].threadFlows[].locations[]` is the source→sink trace. Use it to state who controls the input. It doesn't show conditions: look for options and feature flags that guard the path.
  - `versionControlProvenance[].revisionId`, on the run, is the commit that was scanned, if the tool recorded it. Line numbers refer to that commit.
- **Semgrep JSON**: the same pieces are under `results[]`: `check_id`, `path`, `start.line`, `extra.message`, `extra.fix`, `extra.dataflow_trace`. Semgrep leaves out the trace, in SARIF too, unless the user was signed in; without it, work back from the sink.
- **False positives**: common, including hits in test code. Skip results the project has dismissed: those with a non-empty `suppressions` in which no entry's `status` is `underReview` or `rejected`.
- **Patch**: `fixes[]` if present (rare), or autofix suggestions.

## Fuzzer and sanitizer reports

- **OSS-Fuzz issue page**: read it with `curl`. A page-fetch tool shows only "Sign in", even for a public issue, because the text is in script data.
- **Facts**: name the underlying class in the title (buffer overflow, use-after-free). Heap vs stack often depends only on how the harness allocated the object.
- **Conditions**: a harness may set options, or call internal functions, in ways no real program does. Trace whether the project's own programs or public API reach the bug with default settings, and say so in the description.
- **Introducing commit**: OSV's `introduced` commit, or the `Regressed:` range on the issue page. Either can be only the end of a range, so check that the diff touches the defect.
- **PoC**:
  - If the input format isn't clear from the code, minimize first to learn which bytes matter: OSS-Fuzz's "Reproducer Testcase" (usually already minimized), libFuzzer's `-minimize_crash=1 -runs=10000` (writes `minimized-from-*`), or `afl-tmin`. Then write a structured generator that shows the format (length fields, magic bytes) instead of transcribing fuzzer bytes.
  - Reproducing the same bug class in the same in-project frame is enough. Sizes needn't match the filed crash, though matching them helps the maintainer recognize it.
  - Build the harness the way the project does (its fuzz build target, or `clang -g -fsanitize=fuzzer,<sanitizer> ...` with the report's sanitizer: `address`, `memory` or `undefined`), and put that build in `Setup:`. If the testcase crashes only with OSS-Fuzz's `-DFUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`, which can turn off magic-number and checksum checks, correct those bytes in the generator so that a normal build crashes.
  - libFuzzer needs clang, which gcc images don't have; there, build the project's own CLI with `-fsanitize=address` or `undefined` instead. gcc has no `memory` sanitizer, so install clang for an uninitialized-value bug.
  - With clang, pass `CC=clang CXX=clang++` to make: its built-in `CC=cc` beats a Makefile's `CC ?= clang`.
  - Don't verify with OSS-Fuzz's `infra/helper.py`, even for a project integrated into OSS-Fuzz: it builds and runs the project in containers it starts with `--privileged`.
  - `Result:` is the error class, the access (READ/WRITE and size), and the first in-project frame. The `SUMMARY:` line often names an interceptor such as `__asan_memcpy` instead, along with build-specific paths.
  - UBSan by default prints its error and carries on, so the run exits 0 and `-minimize_crash` fails. Build with `-fno-sanitize-recover=undefined`.
- **Patch**: the fixing commit, if linked. For an OSS-Fuzz bug, find the range that contains it:
  - On the issue page, it is the `oss-fuzz.com/revisions?...range=` link that isn't the `Regressed:` one. `curl` it; the compare links are base64 JSON in the page.
  - OSV has the commits or ranges that introduced and fixed many security bugs: `curl -d '{"package":{"name":"<project>","ecosystem":"OSS-Fuzz"}}' https://api.osv.dev/v1/query`. The record's `references` has the issue number. A 42xxxxxx issue is usually there under its old number: match the crash state in `details`, then `curl` the `references` URL, which names the new number.

## Bug bounty and pentest reports

- **Facts**: "Summary" and "Steps to reproduce" hold the substance. "Impact" is usually inflated. Conditions are often buried in the steps: the role of the test account, a setting that was turned on, the browser used.
- **PoC**:
  - Strip auth/session setup that isn't needed for the bug. If the attacker must be logged in, say so in the description, and use a local account and token that `Setup:` or the PoC creates, so that the request works as written.
  - If there is no local instance (closed-source services), keep the reported request with placeholders for the host and token (`https://target.example`, `Authorization: Bearer <token>`).

## Issue trackers, mailing lists, pasted writeups

- **Facts**: the first report, as corrected by later maintainer comments. Later comments often narrow the root cause, the conditions or the affected versions, and may name the commit that introduced the bug (a `git bisect` result, a `Fixes:` tag).
- **PoC**: the smallest snippet anyone in the thread confirmed. Maintainers often post a smaller one than the reporter did.
- **Patch**: a linked PR or commit, or a diff posted in the thread. Check that the merged patch matches the one discussed.
