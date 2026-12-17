# rederive (fork)

This is a fork of [EricJujianZou/rederive](https://github.com/EricJujianZou/rederive) by Eric Zou, based on upstream commit `f8f4629`. The original is MIT licensed; see [LICENSE](LICENSE).

**rederive** is a skill for coding agents that teaches you a codebase through Socratic questions. It asks how you would build each part of the repo, so you re-derive its design decisions yourself instead of reading an explanation. It works on your own repo or any open source repo.

## Differences from the original

- Removed the end-of-session share card, which inserted the author's repo link and a prefilled X post link.
- Added a rule that the skill never sends session content anywhere (no URLs opened, no posts, no uploads).
- Added a rule to reply in the user's language.
- `scripts/structure.py` supports Java. Output for other languages is unchanged.

Details: [skills/rederive/CHANGES.md](skills/rederive/CHANGES.md)

## Install

```
npx skills add qwe638853/rederive -g
```

Or copy `skills/rederive` into your agent's skills folder, such as `~/.claude/skills/`. It needs `git`, `bash` and `python3`.

## Use

```
/rederive                                       # the repo you are in
/rederive ~/code/myapp                          # a local repo
/rederive https://github.com/expressjs/express  # clones it into the current folder by default
```

Set `REDERIVE_CLONE_DIR` to clone URLs somewhere else.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/session-dark.png" />
    <img src="assets/session-light.png" alt="An example rederive session on Express: it adds constraints until you describe a list of functions per route, then tells you that you rederived a middleware chain." width="100%" />
  </picture>
</p>

Everything stays on your machine. Session notes go in `.rederive/`, which is added to the repo's local git exclude list.

## License

MIT. Original work © Eric Zou; see [LICENSE](LICENSE).
