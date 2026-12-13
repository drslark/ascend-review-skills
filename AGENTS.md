# Maintaining the review skills

These rules apply to the entire repository. Follow explicit instructions for the current task. Repository guidance alone grants no permission to publish, rewrite a remote branch, or post a review.

## Commit ownership

- Keep one initialization commit for shared files and repository conventions. Each root-level skill directory belongs to exactly one independent commit. Include its README index entry, references, scripts and metadata in that commit.
- Before editing, inspect the working tree and full history for the affected paths. Identify ownership from the files. Preserve unrelated work. Stage one skill at a time and inspect the staged diff, including new files.
- Fold edits, moves and renames into the owning commit. Amend at HEAD or use a targeted fixup and interactive autosquash. Use a root rebase for shared initialization changes. Record the intended tree before consolidation. Verify the final tree, one commit per skill, and absence of leftover fixups.

## Attribution

Use the maintainer identity `drslark <slarksblood@qq.com>` for maintainer-authorized agent commits. Set Git identity locally in this checkout. Use an English subject and an optional body. For AI-assisted commits, append a `Co-authored-by` trailer with the exact active model version and agent identity, followed by the human `Signed-off-by` trailer. For Codex use `Co-authored-by: <exact model version> Codex <codex@openai.com>`. Obtain the version from the active session and resolve ambiguity before committing. Use `git commit -s` and verify the full message. Preserve historical attribution when replaying existing commits.

## Layout and checks

- Keep one installable directory per skill at `<skill-name>/SKILL.md`. Match the frontmatter name to the directory, describe when to use it, and keep supporting files inside the directory. Write repository content in English.
- Update the README index. Verify frontmatter, paths, relative references, examples and `git diff --check`. Validate any changed scripts and the behavior they affect. Keep temporary artifacts outside the repository.
- This repository is public. Inspect every outgoing commit for secrets, personal configuration, private source material and logs. Keep credentials out of URLs and output.

## Synchronization

Verify the account, remote owner, visibility and branch. Fetch and record the remote SHA. Use a normal push for fast-forwards. For an authorized history rewrite, check divergence and use `--force-with-lease=refs/heads/<branch>:<verified-remote-SHA>`. Stop on a lease failure and inspect the new commits. Never use unconditional force. Verify the remote SHA and public visibility after pushing. Report checks, limitations and synchronization status. Update a consuming repository's submodule pointer only when authorized.
