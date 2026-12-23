# rhino-ty skills

Claude Code skills by [Taeyeon Yoon](https://github.com/rhino-ty), collected in one plugin marketplace. Each skill lives in its own repository with its own README, CHANGELOG and MIT license. This repository only lists them, so you can install any of them with two commands.

## Install

### As Claude Code plugins

```
/plugin marketplace add rhino-ty/skills
/plugin install indie-game-design@rhino-ty
```

Replace `indie-game-design` with any name from the table. `/plugin` with no arguments opens a browser for the whole list. Plugins update with `/plugin marketplace update rhino-ty`.

### With the skills CLI (any agent that reads SKILL.md)

```
npx skills add rhino-ty/indie-game-design -g   # all projects (~/.claude/skills)
npx skills add rhino-ty/indie-game-design      # this project only (.claude/skills)
```

## Skills

| Skill | What it does | Repository |
|---|---|---|
| `indie-game-design` | Game design for solo indie teams: scope to ship, exact balancing calculators (TTK, gacha pity, enhancement, retention), dated Steam / engine / legal facts | [indie-game-design](https://github.com/rhino-ty/indie-game-design) |
| `principled-git-commit` | Conventional Commits that follow the repo's own convention first, amend / revert / breaking-change rules, a commit-msg linter and a per-project dialect | [principled-git-commit](https://github.com/rhino-ty/principled-git-commit) |
| `apca-color-contrast` | Color contrast from a script: WCAG 2.x AA and APCA Lc side by side, nearest passing color with the hue kept, Tailwind v4 / shadcn theme audits | [apca-color-contrast](https://github.com/rhino-ty/apca-color-contrast) |
| `ui-audit-method` | Audit a UI codebase by measurement, not impression | [ui-audit-method](https://github.com/rhino-ty/ui-audit-method) |
| `web-project-plan` | Interview that takes a new web app from an idea or a chosen stack to a scaffolded project with an agent context file | [web-project-plan](https://github.com/rhino-ty/web-project-plan) |
| `k-law-assistant` | Korean law lookup: statute text in force today from law.go.kr, upcoming amendments, precedent search | [k-law-assistant](https://github.com/rhino-ty/k-law-assistant) |
| `obsidian-write` | Obsidian vault note conventions with a post-write check (headings, CJK-safe bold, tags, PARA) | [obsidian-write](https://github.com/rhino-ty/obsidian-write) |
| `polymedia-review-skill` | Deep, Socratic review notes for books, games, movies and music. Only what you said goes in the note | [polymedia-review-skill](https://github.com/rhino-ty/polymedia-review-skill) |
| `review-myblog-converter` | Turn review notes into Korean blog posts, in a default tone or your own | [review-myblog-converter](https://github.com/rhino-ty/review-myblog-converter) |
| `velog-craft` | Write, decorate, check and thumbnail velog.io posts with markup that survives publishing | [velog-craft](https://github.com/rhino-ty/velog-craft) |

## Issues and changes

Open issues and pull requests in the skill's own repository. This repository changes only when a skill is added, renamed or removed.

### Renamed skills

| Old name | New name | Since |
|---|---|---|
| `game-architect` | `indie-game-design` | 2026-12-19 |

- Claude Code plugin: run `/plugin marketplace update rhino-ty`. The marketplace's `renames` map moves an installed `game-architect` to `indie-game-design` and rewrites `enabledPlugins`. If Claude Code then reports the plugin as not cached, run `/reload-plugins`.
- skills CLI: run `npx skills remove game-architect -g`, then `npx skills add rhino-ty/indie-game-design -g` (drop `-g` for a project install). The old repository URL redirects, but a reinstall gives the folder the new name.

## License

MIT. Each skill repository carries its own MIT license.
