# Code review and testing skills — 7 December 2026

Seven original Agent Skills from four established publishers. Files are arranged by GitHub owner and repository, and include the supporting files needed by each selected skill. All 25 source files were fetched at the pinned commits below and matched their upstream Git blob SHA-1 hashes. No skill source was edited.

**Stars are repository totals, not per-skill ratings, observed on 7 December 2026.** Stars and publisher history are useful provenance signals; they do not guarantee a skill is safe or correct for every repository.

## Code review

| Skill | Best fit | License | Repository stars | Source |
| --- | --- | --- | ---: | --- |
| Addy Osmani — `code-review-and-quality` | General PR/diff review across correctness, readability, architecture, security and performance; includes three detailed reference checklists. **My default review pick.** | MIT | 123,230 | [skill](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/code-review-and-quality) |
| Jesse Vincent — `requesting-code-review` | A lightweight workflow for requesting a separate reviewer at milestones and before merge; includes its reviewer prompt. Requires an agent with subagent support. | MIT | 334,291 | [skill](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/requesting-code-review) |
| Matt Pocock — `code-review` | Separate standards and specification reviews for a change since a known Git ref. Requires a fixed point, a spec/issue source and subagent support. | MIT | 341,777 | [skill](https://github.com/mattpocock/skills/tree/b2fb44151ea2afdfc7a15b5928eff495285e2dc4/skills/engineering/code-review) |

## Testing

| Skill | Best fit | License | Repository stars | Source |
| --- | --- | --- | ---: | --- |
| Addy Osmani — `test-driven-development` | Broad test-first workflow with stack discovery, red/green/refactor, test sizing and JS/TS examples. **My default unit/integration testing pick.** | MIT | 123,230 | [skill](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/test-driven-development) |
| Jesse Vincent — `test-driven-development` | Strict red/green/refactor discipline and guidance for writing meaningful tests. This is an alternative to Addy's skill with the same name. | MIT | 334,291 | [skill](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/test-driven-development) |
| Matt Pocock — `tdd` | Behavior-focused testing at public interfaces, with separate testing and mocking guidance. It asks the user to agree on test seams before writing tests. | MIT | 341,777 | [skill](https://github.com/mattpocock/skills/tree/b2fb44151ea2afdfc7a15b5928eff495285e2dc4/skills/engineering/tdd) |
| Anthropic — `webapp-testing` | Local web application checks with Python Playwright, browser screenshots and console logs. Includes server helper and examples; requires a working Playwright environment. **My browser testing pick.** | Apache-2.0 (skill-specific `LICENSE.txt`) | 205,416 | [skill](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/webapp-testing) |

## Why these publishers are credible

| Publisher | Other published work | Trust evidence |
| --- | --- | --- |
| [Addy Osmani](https://github.com/addyosmani) | [critical](https://github.com/addyosmani/critical), plus pinned work on [TodoMVC](https://github.com/tastejs/todomvc), [Quicklink](https://github.com/GoogleChromeLabs/quicklink) and [Workbox](https://github.com/GoogleChrome/workbox). His skills repository contains a broader engineering lifecycle collection. | Established open-source engineering history, clear personal authorship and a maintained skills repository with 957 commits visible on GitHub when checked. His GitHub profile identifies him as a Member of Technical Staff at Anthropic. |
| [Jesse Vincent (`obra`)](https://github.com/obra) | [Youtube2Webpage](https://github.com/obra/Youtube2Webpage), [smallest-agent](https://github.com/obra/smallest-agent), [private-journal-mcp](https://github.com/obra/private-journal-mcp) and work on [Kaleidoscope](https://github.com/keyboardio/Kaleidoscope). | Named author, extensive public development history and a large, active Superpowers repository. The repo explicitly supports Codex and supplies the reviewer's companion prompt. |
| [Matt Pocock](https://github.com/mattpocock) | [ts-reset](https://github.com/mattpocock/ts-reset), [sandcastle](https://github.com/mattpocock/sandcastle) and [dictionary-of-ai-coding](https://github.com/mattpocock/dictionary-of-ai-coding). | Public TypeScript educator and author of Total TypeScript; his GitHub profile documents previous Vercel and Stately work. The skills repo has a substantial public change history and Codex metadata in the selected folders. |
| [Anthropic](https://github.com/anthropics) | [Claude Code](https://github.com/anthropics/claude-code), [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) and [Claude Plugins Official](https://github.com/anthropics/claude-plugins-official). | GitHub marks the organization as verified for `anthropic.com`; this is Anthropic's own Agent Skills repository. The selected skill carries its own explicit Apache-2.0 license. |

## License and provenance

- Addy Osmani, Jesse Vincent and Matt Pocock: original repository `LICENSE` files are bundled at their repository roots. Each is MIT.
- Anthropic: the repository does not declare a single repository-wide license in GitHub metadata. The selected `webapp-testing` folder includes its own `LICENSE.txt`, which is Apache License 2.0. Do not assume every skill in `anthropics/skills` shares this license.
- Pinned commits: Addy `57d90c8b288b6d87787e6451f24af6e095ef4488`; Jesse `22f0b463e7a5e579904dd6211a520321035526f7`; Matt `b2fb44151ea2afdfc7a15b5928eff495285e2dc4`; Anthropic `c82f95bc9d46711013adb11f692bcd915f559ce0`.
- `MANIFEST.json` records the upstream repository, pinned commit, source URL and Git blob hash of every bundled source file.

## Using the pack

Each skill folder is a separate installable unit. Copy the selected folder, including its companion files, into your agent's skill directory. For Codex, use a folder under `~/.codex/skills/` or a project-local `.agents/skills/` directory. Install only one of the two skills named `test-driven-development` at a time. Review the skill instructions and any scripts before enabling them. The Anthropic browser skill includes an executable Python helper; this archive does not install Python packages or run it.
