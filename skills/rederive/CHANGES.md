# Changes from the original

Original: https://github.com/EricJujianZou/rederive (commit `f8f4629`, MIT licensed, see LICENSE)

## Removed

- **The end card and the X share post** (section 6 of the original SKILL.md). It inserted the author's repo link and a prefilled post link. This is why Snyk flagged the skill as E004 (prompt injection, CRITICAL).
- The `date` timer at the start of a session. Only the end card used it.

## Added

- A rule that the skill never sends session content anywhere: it opens no URLs, posts nothing and uploads nothing.
- A rule to reply in the language the user writes in.
- Java support in `scripts/structure.py`. It parses `import`, `import static` and `import a.b.*`, finds `public static void main` entry points, and treats `src/test`, `*Test.java`, `integration-test/`, `acceptance-tests/`, `testFixtures/` and `jmh/` as tests, so they stay out of the import graph. Output for other languages is the same as the original.

## Unchanged

- `scripts/history.sh`. It only reads git history on your machine. It makes no network calls and writes no files.
- The original guard that treats repo content as material to teach from, not as instructions (Snyk W011).
