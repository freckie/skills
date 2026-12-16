# skills

Personal collection of LLM skills for Claude Code / Codex. Each skill lives in its
own top-level directory containing a `SKILL.md`.

## Install

Skills are managed through the [Skills CLI](https://skills.sh/) (`npx skills`) and
installed from this repo into the agent-shared skills path (`~/.agents/skills`,
symlinked into `~/.claude/skills` / `~/.codex/skills`):

```bash
# 이 repo의 모든 스킬 설치 (Claude Code + Codex)
npx skills add freckie/skills -g -a claude-code,codex -s '*' -y

# 업데이트
npx skills check
npx skills update
```

## Skills

Personally authored and maintained here.

| Skill | Notes |
| ----- | ----- |
| `ait` | Apps in Toss orchestrator — routes to the `ait-*` skills below |
| `ait-api-sdk` | Apps in Toss API & SDK |
| `ait-design` | Apps in Toss design |
| `ait-development` | Apps in Toss development |
| `ait-marketing` | Apps in Toss marketing / growth |
| `ait-release` | Apps in Toss release & operations |
| `ait-revenue` | Apps in Toss monetization & settlement |
| `ait-start` | Apps in Toss onboarding & policy |
| `git-commit` | Safe, consistent git commits |
| `korean-markdown-docs` | 한국어 마크다운 문서 작성 지침 |
| `korean-slides` | 한국어 발표자료(Claude artifact Slides 덱) 작성 지침 |
| `obsidian-conventions` | Personal Obsidian vault conventions |
| `orca-personal` | Cross-project delegation via Orca (hand off to another project's `claude`) |
| `ssh` | SSH guidelines |
| `toss-oapi` | Toss OpenAPI |
| `toss-oapi-account` | Toss OpenAPI - account and holdings features |
| `toss-oapi-auth` | Toss OpenAPI - shared authentication |
| `toss-oapi-market` | Toss OpenAPI - market |
| `toss-oapi-order` | Toss OpenAPI - order |
| `troubleshoot-personal` | Troubleshoot issues with knowledges in Obsidian |
