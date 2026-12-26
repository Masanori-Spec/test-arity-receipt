# TestArityReceipt v1.0

[配布ZIPをダウンロード](./TestArityReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline regression and minimum permitted repair for a bounded, pure-argument subset of GNU external test and bracket conditions. Distinguishes valid true/false, expression errors and out-of-scope holds.

## Problem

A condition such as test -n EMPTY may become just test -n when an empty expansion is omitted. The latter is a single, nonempty string and is true. An invalid integer comparison is an expression error, not a false condition. Operator-looking data can also change interpretation with arity. TestArityReceipt compares old/proposed argument policies with synthetic fixtures, preserving chosen observations using the fewest permitted policy edits.

The first example sets source A to the empty string. The old policy passes two arguments (-n, empty), yielding false/1; the new policy omits the empty slot, leaving a single literal -n, yielding true/0. The repair preserves the empty slot.

## Run

Python 3.10+ standard library; installed GNU external test and [ (coreutils 9.7), LC_ALL=C / ANSI_X3.4-1968. Verified on Python 3.12.16/Linux. The executable [ provides the GNU version (external test --version itself is a true single-string expression); the fixed-PATH pair is required to have the same resolved parent directory and pass semantic probes. The exact version of test cannot be printed via its argument interface, so the paired version and actual results are checked rather than claiming independent version metadata. No network, API, account, external real-file input or package required with runtime installed.

    python3 test_arity.py plan examples/01-empty-drop-flips-unary.json --out receipt.json --export replay
    python3 test_arity.py check examples/01-empty-drop-flips-unary.json receipt.json
    python3 replay/replay.py replay/recipe.json --out-dir native-output

Main.result.json contains the selected argv, form, truth, decision and actual exit/diagnostic. Main.stderr is exact selected stderr (empty on valid true/false). The standalone replay rechecks both external executables without planner imports. A precomputed walkthrough is included:

    python3 test_arity.py check examples/01-empty-drop-flips-unary.json walkthrough/receipt.json
    python3 walkthrough/replay/replay.py walkthrough/replay/recipe.json --out-dir new-output

CLI exits 0 for certified valid result (even actual false/1), 2 for input/path or receipt mismatch, 3 for hold. There is no execution of user shell code, command substitution, globbing, real paths or file predicates.

## Contract

Version 1: steps 1–48, fixtures 1–6, views 1–60. Each step has old and 1–5 distinct allowed choices, choices[0] is proposed policy. Exact policy keys:
- form: test or [; for [ the program provides the closing bracket separately, not a changeable token.
- tokens: 0–4 objects, each exactly {"literal":"..."} or {"slot":"A"} (one of A/B/C/S/O).
- omit_empty: boolean. When true, only an empty **slot** expansion is omitted; literal empty remains an argument. This models only this one omission, not shell parsing or expansion.
- locale: C.

Fixture values must include fixed A/B/C/S/O strings. Accepted characters are ASCII letters, digits, spaces and the following punctuation: underscore, dot, comma, plus, exclamation, question mark, less/greater/equal signs, parentheses, colon, hyphen. Up to 64 characters. A string starting with hyphen must be a signed negative decimal numeral (possibly trailing spaces), a literal dash/double-dash, --help/--version, or an allowlisted string/numeric operator. File/descriptor predicates, -a/-o, -l, paths, slashes, quotes, backslashes, shell metacharacter syntax and control bytes are rejected even if intended as data. Commands are invoked directly by fixed executable name via subprocess argv, never shell=True. Each invocation of test or [ is also verified against the other form. No actual input value is used as a file path.

Probes: up to 16 unique 1–8 byte hex strings for non-overlapping stderr occurrence counts; diagnostic_count view requires a declared probe. View fields: id, fixture, stage (0..steps), metric and target. Stage 0 empty; later stages independent comparisons with their fixture, not chained. Target old retains old observation, candidate retains original candidate observation, soft tie-break only. At least one hard observation required. See 48 synthetic examples and metric list.

## Model scope and observations

- 0 args: false; 1 arg: nonempty-string truth (including 0, !, -n, --help).
- 2 args: !, -n or -z unary rules; others are modeled expression errors (including GNU distinction of two-character dash token unknown unary vs longer missing argument).
- 3 args: binary middle operator has priority (=, ==, !=, <, > or -eq/-ne/-lt/-le/-gt/-ge), else leading !, else parenthesized single argument, otherwise error. C-locale byte/string order; integer input accepts decimal sign, zeros, surrounding ASCII spaces; no hexadecimal or arbitrary expressions. Finite length avoids huge conversions; integers wider than machine words are explicitly tested.
- 4 args: only leading ! applied to supported 3-argument dispatch, or parenthesized simple two-argument expression with !/-n/-z inside. All other four-arg shapes are out-of-scope HOLD without native evaluation. No -a/-o, -l string-length numeric operands, file/fd checks or other grammar.
- argv, arity, omitted_positions, expanded show actual argument ownership and omission; parse records the selected structural interpretation; truth true/false/null; decision true/false/error/scope; exit_code 0/1/2 or null for scope. error_kind/error_token and stderr_hex separate expression errors from false.
- Every supported expression is evaluated using **both** installed external forms with exact stdout (empty), stderr and exit code matched to the model. Diagnostics differ by test: vs [: prefix. Unexpected native result or runtime failure yields hold and no selected execution. Diagnostic-count probes count stderr, not stdout.
- Valid false is exportable. Known expression error is recorded invalid_input, never accepted as a selected policy even if a hard view sees the same empty stdout. Old invalid reference holds, invalid initial candidate may be repaired. Outside scope holds conservatively for old/initial candidate; no scope-limited or invalid choice can be selected.

Solver minimizes changed policy sites, then changed listed views relative to candidate, then lexicographic index. Entire minimum depth must be fully evaluated. Cap <=10,000 candidate evaluations; unsupported runtime, discrepancies, cap, infeasible or invalid reference holds. Successful repeated identical policies may cache only within a fixture trace. Receipt binds canonical contract SHA256; check recomputes all traces/targets/score. 6 MB receipt cap, fresh paths only. Finite fixture evidence, not a shell linter for arbitrary scripts, a signature, or full POSIX/shell-builtin portability guarantee.

## Test and distinction

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py

Independent oracle uses iterative arity decision table and Decimal comparison (production recursive dispatch and integer normalization), independent diagnostics and exhaustive candidate vectors. Matrix executes actual GNU test/[ on supported cases, checks exact exit and stderr and checks scope holds. CLI tests replay, invalid-input/no-output, tamper rejection, and rejection of all file operators. See VALIDATION.md and verification/*.json.

GNU test/[ itself is already the authoritative single conditional. This tool adds finite multi-fixture regression evidence, argv ownership, true/false/error distinction and minimum permitted repair with replay. It does not execute shell scripts or model shell builtins. CmpWindowReceipt compares binary windows, ShellDatum concerns Blender geometry; distinct purposes. Market novelty and other runtimes not verified.

Primary documentation: [GNU Coreutils manual §16.3, test](https://www.gnu.org/software/coreutils/manual/coreutils.pdf#page=183), [string/numeric tests and connectives](https://www.gnu.org/software/coreutils/manual/coreutils.pdf#page=185). Concrete diagnostic bytes and arity dispatch tested against installed GNU pair.

MIT; all inherited contributor notices retained. GNU executables are external preinstalled programs, not bundled.
