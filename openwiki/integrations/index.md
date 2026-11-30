# Files

- [GitHub Integrations and AI Workflows](github-issue-and-ai-workflows.md) - How the app files GitHub issues from the UI (createGithubIssueAction) and how the repository's GitHub Actions workflows run Claude review and mentions, security scans, Dependabot auto-merge and the weekly OpenWiki rebuild.
- [S3 Storage and Document Processing](s3-and-document-processing.md) - How the app stores documents in Amazon S3 (client wrapper, CDK bucket, intervention attachment route), how text is extracted from PDF/DOCX/TXT files, and the current 10 MB upload limit versus the planned pre-signed-URL large-upload design.
