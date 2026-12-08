# Cross-agent installation

Keep the same `rigorous-code-hygiene/` folder and `SKILL.md` content. Copy the folder, not just SKILL.md, because it links to relative references.

| Host | Repository location | Notes |
| --- | --- | --- |
| Devin web | `.agents/skills/rigorous-code-hygiene/` | Devin web discovers repo skills |
| Devin CLI / Desktop | `.devin/skills/rigorous-code-hygiene/` | Host-specific path; check edition |
| OpenAI Codex | `.agents/skills/rigorous-code-hygiene/` | Invoke by name using host UI |
| Claude Code | `.claude/skills/rigorous-code-hygiene/` | Slash invocation may be available |
| Google Antigravity | `.agents/skills/rigorous-code-hygiene/` | Workspace skill location |

If several agents share a repo, use one canonical copy in `.agents/skills/` for Devin web, Codex, and Antigravity, and symlink or copy to `.claude/skills/` and `.devin/skills/` as needed. Some environments do not follow symlinks; copying is the safest fallback. Host permissions and auto-invocation differ. Run first in `review` mode on a small directory, then inspect results before enabling edits.

Suggested invocation: `Use rigorous-code-hygiene in review mode on src/payments. Audit all comments and the structural quality of the current branch diff. Do not modify files.`
