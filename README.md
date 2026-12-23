# .github

Shared GitHub defaults for the org.

## zizmor check

[`zizmor.yml`](.github/workflows/zizmor.yml) runs [zizmor](https://docs.zizmor.sh) on PRs that change a repo's GitHub Actions files. It is advisory: findings show up as annotations and in the run summary, and the check always passes.

To add it to a repo, copy [`workflow-templates/zizmor.yml`](workflow-templates/zizmor.yml) to `.github/workflows/zizmor.yml`, or pick "zizmor" under Actions > New workflow.

To silence a finding, add `# zizmor: ignore[rule-name]` to the line, with the reason.
