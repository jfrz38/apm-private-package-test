# APM private package smoke test

A local test project for installing skills and agents from the private
`jfrz38/ai-tooling` repository. Downloaded files are ignored by Git and are not
intended to be committed or shared.

## Test on Ubuntu

From this directory, confirm that GitHub CLI is authenticated with an account
that can access the private repository, then install the current branch declared
in `apm.yml`:

```bash
gh auth status
apm install --refresh
```

Count the installed skills and agents without printing their names or contents:

```bash
skills=$(find .agents/skills -type f -name SKILL.md 2>/dev/null | wc -l)
copilot_agents=$(find .github/agents -type f -name '*.agent.md' 2>/dev/null | wc -l)
opencode_agents=$(find .opencode/agents -type f -name '*.md' 2>/dev/null | wc -l)
codex_agents=$(find .codex/agents -type f -name '*.toml' 2>/dev/null | wc -l)
printf 'Skills: %s; Copilot agents: %s; OpenCode agents: %s; Codex agents: %s\n' \
  "$skills" "$copilot_agents" "$opencode_agents" "$codex_agents"
```

Each count should be greater than zero. `git status --short` should show only
the project manifest, this README, and `.gitignore`. Do not force-add ignored
directories or share the lockfile or installed files.
