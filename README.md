# Codex Chat Status

See which Codex Desktop chats need attention without opening each one.

> 🔴[1] 🟠[1] 🟣[2] Recipe book

One decision is waiting on you, one edit still needs a commit, and two suggested improvements are open. Once only the edit remains, the title becomes **🟠 Recipe book**.

| Indicator | Meaning |
| --- | --- |
| 🔴 | Needs your input |
| 🟠 | Ready but uncommitted |
| ⚪ | Blocked externally |
| 🟡 | In progress |
| 🟣 | Proposed work awaiting a decision |
| 🔵 | Information only |
| 🟢 | Finished and verified |

## Install

With GitHub CLI authenticated to an account with repository access, run from a directory where you want the clone.

```sh
gh repo clone Kelin2025/codex-chat-status
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -Rn codex-chat-status/skills/codex-chat-status "${CODEX_HOME:-$HOME/.codex}/skills/"
```

In a new Codex Desktop chat, ask:

> Use $codex-chat-status to track this chat while we edit the recipe book.

For routine use, add this line to your personal Codex instructions in `~/.codex/AGENTS.md` (or your custom Codex home).

> Use $codex-chat-status in every Codex Desktop chat.

The skill needs access to the current chat's title tool. Updates happen while the agent works. There is no background monitor or bulk rename. The skill contains only instructions and display metadata.
