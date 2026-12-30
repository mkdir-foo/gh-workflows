# gh-workflows

Reusable GitHub Actions workflow templates. [`deploy-with-ssm.yml`](deploy-with-ssm.yml) builds a uv-managed Django site (SCSS, static files, tarball), publishes it to AWS CodeArtifact, and deploys it through SSM from a self-hosted runner. The [`claude/`](claude/) directory holds [Claude Code Action](https://github.com/anthropics/claude-code-action) workflows for `@claude` mentions, PR review, issue triage and deduplication, commit analysis, CI auto-fix, flaky test retries, and human approval of agent-authored PRs.

To use one, copy it into your repo's `.github/workflows/` and adjust it to fit. Most Claude workflows need a `CLAUDE_CODE_OAUTH_TOKEN` secret, and deployment needs a `SITE_ALIAS` repo variable plus the matching AWS resources. Check each file's comments, placeholders (author names, path filters, the `CI` workflow name) and permissions before enabling it, especially `ci-failure-auto-fix.yml`, which runs PR branch code with write access.
