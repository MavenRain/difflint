# difflint

difflint reads a unified diff and applies two lints to the added lines. It is one errand-lang script. It changes no source file.

## Why

A code review found two faults that a compiler does not find:

- Some test names pointed at the pull request description. A reader of the code does not have that text, so the name says nothing.
- A function returned a byte count and did not say which encoding it counted. A raw length and an encoded length are different numbers.

Both faults are visible in the added lines of a diff. difflint finds them before a reviewer does.

## The lints

Both lints look at added `fn`, `const` and `static` declarations in Rust code. They apply to all such declarations, not only to tests.

### L1: the name points at an external artifact

L1 reports a name in one of these cases:

- One of its words is `law`, `laws` or `pr`. Words are the parts between underscores.
- It contains `discussion`.

Upper and lower case are equal. `LAW_ORDER` and `matches_pr_text` are findings. `print_bytes` and `prefix_len` are not L1 findings.

To correct a finding, give the item a name that states the behavior it checks.

### L2: the byte count has no encoding

L2 reports a name that ends in `_bytes` or `_BYTES` when no encoding word is near it. The encoding words are `raw`, `encoded` and `rlp`, in upper or lower case. L2 looks for them on the declaration line and on the three added lines before it in the same hunk.

To correct a finding, state the encoding in the name or in the comment above the item:

```rust
/// Length of the raw signature.
pub const fn signature_bytes() -> usize {
```

## Use

You must have `langc`, the errand-lang tool, on your PATH. The `--git` form also needs `git`.

```sh
langc run difflint.lang main changes.diff
langc run difflint.lang main --git REPO main..HEAD
langc run difflint.lang main --git REPO --cached
langc run difflint.lang main changes.diff --emit lint.lang
```

The `--git REPO X` form runs `git -C REPO diff -U0 X`. It also sets `--no-color`, `--no-ext-diff`, `--src-prefix=a/` and `--dst-prefix=b/`, so your git settings for these options do not change the text. X is one argument: a range, a commit or a flag such as `--cached`.

Put `--emit OUT.lang` after the other arguments.

## Output

There is one line for each finding, then a count:

```text
tests/auth.rs:11 L1 LAW_ORDER
tests/auth.rs:14 L1 auth_table_matches_the_laws
difflint: 2 findings
```

The line number is the line in the new file.

Exit codes:

- 0: no findings.
- 1: one or more findings.
- 2: the lint could not run. The reason is on stderr.
- 125: the diff is too large for the errand-lang step limit. This code comes from `langc`, and no lint result is printed.

A script that calls difflint must treat each code other than 0 and 1 as "not checked".

## The --emit fragment

`--emit OUT.lang` writes the two counts as a repair-lang fragment. It replaces `OUT.lang` if that file exists. For a clean diff the fragment is:

```text
def forbiddenTestNames : Nat := 0
def unlabeledByteItems : Nat := 0
law def noForbiddenTestNames : Path Nat forbiddenTestNames 0 := refl
law def noUnlabeledByteItems : Path Nat unlabeledByteItems 0 := refl
```

The two laws say that the counts are zero. The repair-lang checker accepts the fragment when both counts are zero and refuses it when one is not. A table of review obligations can thus carry the lint as a law that the checker discharges. The laws are about the counts in the file. They do not prove that the lint is correct.

## Limits

- The lint reads lines. It does not parse Rust.
- It knows Rust declarations only, and it does not filter files by extension.
- It ignores quoted text and `//` or `/*` comments on their own line. It does not track quoted text or comments that continue on the next line.
- The encoding words match as parts of longer words. `withdraw` contains `raw`, so it counts as an encoding word.
- An added line whose text starts with `+` moves the line number, but it is not linted.
- Combined diffs, which have `@@@` hunks, are refused.
- The diff must be UTF-8 and not larger than 16 MiB.
- errand-lang has a step limit, and a large diff reaches it before the 16 MiB limit. In our measurements, one hunk of 4000 added lines passed and one of 8000 did not. A diff of 2000 hunks with 8 added lines each passed and one of 4000 hunks did not. For a larger change, run difflint on smaller ranges.

## Tests

From the repository root:

```sh
langc run tests/run.lang main .
```

The last line is `PASS 15`. A failed case prints `FAIL` and its name. The fixtures are in `tests/fixtures`. The tests do not cover the `--git` form.

## Licence

MIT OR Apache-2.0, at your option. See `LICENSE-MIT` and `LICENSE-APACHE`.
