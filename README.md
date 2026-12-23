wp-cli/coderabbit
=================

Centralized [CodeRabbit](https://docs.coderabbit.ai/) configuration for the `wp-cli` GitHub organization.

## How it works

CodeRabbit automatically applies [`.coderabbit.yaml`](.coderabbit.yaml) from the default branch of this repository as the baseline configuration for every `wp-cli` repository that does not define its own configuration file, provided the CodeRabbit GitHub App has access to both repositories.

To check which configuration layers apply to a pull request, comment:

```text
@coderabbitai configuration
```

To trigger a review manually (for example, after pushing follow-up commits, since automatic incremental reviews are disabled, or on a skipped bot PR), comment:

```text
@coderabbitai review
```

## Schema version

This repository uses CodeRabbit configuration **schema v2** (`https://coderabbit.ai/integrations/schema.v2.json`). Central configuration repositories must use schema v2: CodeRabbit ignores a central configuration file that declares `version: 3` with a warning, and dependent repositories using `inheritance: true` can fail reviews.

## Overriding in a repository

Add a `.coderabbit.yaml` file at the root of the repository:

- **Replace** the central configuration (default): omit `inheritance` (or set `inheritance: false`).
- **Extend** the central configuration: set `inheritance: true` at the top level and specify only the settings to override. Note that arrays such as `path_filters` are merged rather than replaced.

```yaml
# yaml-language-server: $schema=https://coderabbit.ai/integrations/schema.v2.json
inheritance: true
reviews:
  auto_review:
    auto_incremental_review: true
    auto_pause_after_reviewed_commits: 2
```

## License

This repository is licensed under the [MIT License](LICENSE).
