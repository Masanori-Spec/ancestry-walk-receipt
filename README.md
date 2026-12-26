# AncestryWalkReceipt

[配布ZIPをダウンロード](./AncestryWalkReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline review tool for changes to Git commit-range policy. A release or pull-request range can change membership when its endpoints, two-dot/three-dot selector, or first-parent options change. Review exact commit-label membership, all best merge bases, and a minimal permitted policy correction against explicit observations.

**Synthetic DAG only.** Never point this at a real repository. The contract cannot supply repo paths, arbitrary Git revisions, refs, URLs, credentials, branch names or commands. It creates fresh disposable bare repos with isolated HOME/config, empty template, disabled hooks and network protocols, fixed synthetic identity/time/message and empty trees. Only explicit native generated commit OIDs are used. No existing repository, user config/account, remote, publication or network. Not a general security sandbox.

## Quick start

Python 3 standard library and Git **2.56.1** (verified CPython 3.12.16 on Linux). Other Git versions HOLD. Unzip and use fresh output paths:

    python3 -B ancestry_walk.py plan examples/01-right-vs-symmetric.json --out receipt.json --export replay
    python3 -B ancestry_walk.py check examples/01-right-vs-symmetric.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Plan/replay: status 0 certified, 3 HOLD, 2 input/I/O error. Check recomputes entire receipt, including correct HOLD. No overwrite. Success export has standalone replay.py, recipe, trace, observations, selected .members and .ancestry.json. ASCII labels and LF are a normalized membership receipt, not the raw Git stdout or its ordering. No actual repo is delivered.

## Five modes and the exclusion-cut boundary

For left tip A, right tip B, let R(X) be X and all ancestors, F(X) be X and its first-parent chain.

- right_all: git rev-list A..B. R(B) minus R(A).
- symmetric: git rev-list --left-right A...B. Exclusive members of both sides. Output left with "<", right with ">", then sort by fixed node label. It is not two-dot nor a count-only diff.
- include_first: git rev-list --first-parent A..B. F(B) minus R(A).
- exclude_first: git rev-list --exclude-first-parent-only A..B. For tested Git, start at B, visit parent edges without crossing nodes on F(A). This differs from simply R(B) minus F(A) because an excluded merge may block the only route to one of its side ancestors.
- both_first: git rev-list --first-parent --exclude-first-parent-only A..B. First-parent walk from B, stopped at F(A).
- Exclusion discrepancy witness: nominal_exclude_first is the algebraic R(B) minus F(A). cut_omitted is that nominal set minus actual cut membership. Example: nodes N00 and N01 are unrelated roots; N02 has parents [N00, N01]. Left=right=N02. Nominal set {N01}, real exclude-first range empty. When right tip N03 descends exclusively from N02, actual range contains N03 only. If B reaches N01 through a different route avoiding the excluded merge, N01 can remain included.
- The cut model describes measured 2.56.1 behavior with synthetic fixed-date DAGs, not a universal claim about every Git implementation or any other mode. Any model/native mismatch, including an unselected mode in the compared pair, causes HOLD.
- Merge bases are all maximal common ancestors (none is ancestor of a better common ancestor). Git merge-base --all can return multiple bases, especially criss-cross graphs. Unrelated histories have no base and return exit 1. Each ancestor direction independently calls git merge-base --is-ancestor; identity counts as ancestor. Base rc is held separately from successful range diagnostic.

## Contract v1

- 1..48 independent sites, each old and 1..5 distinct allowed choices, candidate choice 0. Sites independently access the original graph, never perform merges or change history. Stage 0 empty output and no pair observations.
- Policy keys left/right (fixed aliases A/B/C/S/O) and mode (one of five above). Fixture 1..6, parents array of 1..16 ordered nodes; row i lists up to three distinct parent indices strictly less than i, rejecting forward references, duplicate parents, cycles and booleans. Root has empty row. Multiple roots and octopus merges allowed. tips object maps exactly five aliases to existing node indices. Nodes normalized N00..N15 independent of actual OID.
- Native uses git init --bare --template= --object-format=sha1, git mktree, git commit-tree with artificial messages and fixed time, and git cat-file --batch to compare every ordered parent edge and empty-tree header. Queries use actual generated OIDs. Every newly encountered graph/endpoint pair executes both complete and first-parent ancestor walks, all five mode queries (including left/right), merge-base --all and both ancestor tests. Result OIDs mapped back to fixed labels and sorted; no claim of native traversal order or content changes. Common set obtained by intersecting actual ancestry walks. Normalized membership is deterministic.
- Views 1..60 with id/fixture/stage/metric/target (old/candidate hard equality, soft secondary scoring). At least one hard. count additionally takes declared probe: <=16 unique lowercase nonempty 1..8-byte hex, non-overlap count.
- Metrics: state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count; parts/selected/selected_count/left_only/right_only/common/merge_bases/base_count/base_exit_code/left_ancestor_right/right_ancestor_left/left_reach/right_reach/left_first/right_first/nominal_exclude_first/cut_omitted/ranges/parents/value_evidence/diagnostic/unsafe_hex. left_only/right_only/common always refer to full ancestry, not the selected mode. selected is sorted commit label list (symmetric output adds side markers). cut witness is available for every pair irrespective of chosen mode.
- Objective: fewest candidate-site edits, then fewest changed views including soft, then lexicographic candidate-index vector. Entire first feasible depth compared; cap 1..10,000 before proof gives HOLD. JSON cap 6 MB. Identical synthetic graph/endpoint queries cached only in a bounded process-local cache, and identical successful policies within one fixture trace. Separate CLI/check/replay processes independently reconstruct Git data. No repo data ever persisted by cache.
- Scope: ordered acyclic synthetic commit graph, fixed dates and empty trees. No refs resolution, commit traversal ordering promise, revision parser, arbitrary arguments, merge execution, path/history simplification, dates/author filters, cherry-pick equivalence, shallow/replaced commits, reflog, commit-graph optimization, real histories or other Git versions.

## Tests and primary sources

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

[git rev-list](https://git-scm.com/docs/git-rev-list), [gitrevisions](https://git-scm.com/docs/gitrevisions), [git merge-base](https://git-scm.com/docs/git-merge-base), [Git v2.56.1 revision.c](https://github.com/git/git/blob/v2.56.1/revision.c). Existing Git provides range extraction and merge-base queries. This tool adds independent DFS vs Floyd-Warshall closure (including vertex removal for the exclusion cut), observed cut-versus-algebraic witness, all-mode verification, and minimum-change selection. See VALIDATION.md and verification JSON. MIT rights and inherited notices; Git external, not bundled.
