# #18 — Use giv mv if the folder is a git repo

**Type**: Feature
**Status**: Todo

## Summary
if the folder is a git repo, we can use git mv to move tickets - this saves a git add etc each time a ticket is moved.

## Notes
- This is `git mv`. Moves today go through `BoardStore.move`, which is a plain file move. The file bytes and the Status line stay as they are. `git mv` has to keep that.
- Use it only when the ticket and the destination column are in the same work tree. Any other board keeps the plain move.
- `git mv` only accepts tracked files. A new ticket that has never been added fails with "not under version control" and should fall back to the plain move.
- `git mv` stages the rename. It does not commit. It also stages uncommitted edits in that file, because it updates the index. Dragging a dirty ticket would put those edits in the index.
- The column folder has to exist first. `git mv` will not create `in-progress/` or the other lanes.
- The paths passed to git are relative to the repository root, not to `tickets/`: `git -C <repo> mv -- <from> <to>`.
- If git is missing, or the index is locked, fall back to the plain move. Show the existing failure banner only when both fail.
- `/usr/bin/git` on a Mac without the command-line tools can open an install dialog. A drag should not do that. If that git is only the stub, skip it.
- Creating a ticket can stay untracked. This is only the move.
- A temporary repository can cover three cases: a tracked file becomes a staged rename and the bytes match, an untracked file is only moved, and a folder that is not a repo stays on the plain move.
