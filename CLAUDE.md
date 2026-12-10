@AGENTS.md

## Rules for Claude

- **Claude never pushes, and never changes GitHub settings.** A push to `master` publishes the public site at docs.cloud.ucsb.edu. Print the command and ask me to run it. Read-only `gh` calls are fine.
- **Claude never runs `aws`, `az`, `gcloud` or `terraform`.** Print the command and ask me to run it. This covers read-only calls and scripts that call any of these CLIs.
- [.claude/settings.json](.claude/settings.json) denies these too. Its rules catch only commands that start with the CLI's name, so these rules still apply when they miss one.
