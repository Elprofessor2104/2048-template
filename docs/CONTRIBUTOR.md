# Contributor Guide

## 1. Introduction

This document describes the contribution guidelines and development workflow for the 2048 project.

The objective is to ensure consistent code quality, collaboration between team members and reliable integration of changes.

## 2. Branch Management Policy

We use a GitHub Flow-inspired branching strategy.

The `main` branch contains the stable version of the project.

Developers must create a separate branch for each new feature, bug fix or documentation change.

### Branch naming conventions

Branches must follow these naming patterns:

- `feature/issue-<number>-<description>` for new features.
- `fix/issue-<number>-<description>` for bug fixes.
- `docs/issue-<number>-<description>` for documentation changes.

Examples:

- `feature/issue-10-checkstyle-conventions`
- `fix/issue-2-grid-init`
- `docs/issue-3-documentation`

Branches are created from `main` and pushed to the GitHub repository.

## 3. Pull Request and Merge Policy

All changes must be submitted through a Pull Request targeting `main`.

A branch can be merged when:

- The implementation is complete.
- The code has been reviewed.
- All automated CI checks pass.
- There are no unresolved merge conflicts.
- The Pull Request description explains the changes.

When applicable, Pull Requests should reference their related issue using `Closes #<issue-number>`.

## 4. Branch Protection and Permissions

The `main` branch is protected through GitHub repository rulesets.

The following protection rules are enabled:

- Require a Pull Request before merging.
- Require one approving review before merging.
- Require successful CI checks before merging.
- Require the branch name check to pass.
- Require branches to be up to date before merging.
- Block force pushes.
- Restrict branch deletion.

The branch name check (`.github/workflows/branch-name.yml`) runs on every PR. If the branch name does not follow the conventions of section 2, the check fails and the Pull Request cannot be merged.

These rules help prevent accidental changes and ensure that modifications are validated before being integrated into `main`.

## 5. Commit Message Conventions

We use Conventional Commits.

Commit messages follow this format:

`<type>: <short description>`

Accepted types include:

- `feat`: a new feature.
- `fix`: a bug fix.
- `docs`: documentation changes.
- `test`: adding or modifying tests.
- `ci`: continuous integration changes.
- `refactor`: code restructuring without changing functionality.

Examples:

- `feat: add score system`
- `fix: correct game over detection`
- `test: add grid movement tests`
- `ci: add GitHub Actions Maven pipeline`

## 6. Code Conventions

The project is developed in Java 11 with Maven and JUnit 4.

### Automatically checked rules

Our code conventions are checked by Checkstyle in the CI pipeline. Rules are defined in `config/checkstyle.xml`.
If the code breaks one of them, build fails and the PR cannot be merged.

Contributors must:

- Use PascalCase for class names, for example `GameController`.
- Use camelCase for methods, fields, parameters and variables, for example `moveLeft` or `highestScore`. Underscores are not allowed, so `tile1_dub` is rejected.
- Write package names in lowercase, for example `be.unamur.game2048.models`.
- Indent code with 4 spaces, without tabs.
- Write one statement per line.
- Avoid empty blocks such as `if (done) { }`.
- Remove unused imports.
- Keep lines under 140 characters.

To check the rules before pushing, run:

```
mvn verify
```

### Recommended rules

Some common Java conventions are not followed by the original template code yet, so they are not checked automatically.
New code should still follow them:

- Write constants in uppercase, for example `SIDE_LENGTH`.
- Use braces for every `if` and `for`, even with a single line.
- Import classes one by one instead of using `*`.

### General practices

- Keep methods focused on a single responsibility.
- Avoid unnecessary code duplication.
- Write tests for new functionality and bug fixes.
- Preserve the existing project structure.

## 7. Continuous Integration

GitHub Actions is used to automate the build, the tests and the quality checks.

The CI workflow is defined in:

`.github/workflows/ci.yml`

The workflow is triggered by:

- Pushes to `main`.
- Pushes to branches matching `feature/**` and `fix/**`.
- Pull Requests targeting `main`.

The pipeline:

1. Checks out the repository.
2. Sets up Java 11.
3. Runs `mvn clean test` to compile the project and run the tests.
4. Runs `mvn verify`, which packages the application and runs the quality checks (Checkstyle and the coverage threshold).
5. Runs the SonarQube Cloud analysis. On `main`, it waits for the Quality Gate result.
6. Uploads the JAR and the JaCoCo coverage report as workflow artifacts.

Changes should only be merged when the CI workflow succeeds.

### Telemetry and alerts

The pipeline collects telemetry on every run and acts on it:

- SonarQube Cloud shows the coverage, bugs and code smells of the project on its dashboard.
- JaCoCo measures the share of lines covered by tests. If it drops below 35%, the build fails. This threshold is the current coverage level, so coverage cannot decrease.
- `.github/workflows/alerts.yml` watches the `Java CI` and `Release` workflows. When one of them fails, it opens an issue labelled `ci-alert` with a link to the failed run. If the same workflow fails again on the same branch, it adds a comment to that issue instead of opening a new one.

## 8. Release Policy

The project follows Semantic Versioning:

`MAJOR.MINOR.PATCH`

Examples:

- `v1.0.0`: first stable release.
- `v1.1.0`: new functionality.
- `v1.1.1`: bug fixes.
- `v2.0.0`: incompatible changes.

Releases should be created when a set of features or fixes has been implemented, tested and approved.

GitHub Releases should include the corresponding version tag and release notes.

The first release of the project, `v1.0.0`, has been published on GitHub.

It includes release notes and a ZIP archive containing the packaged Java application (JAR file).

### Automated release process

Releases are published automatically using GitHub Actions
when a new version tag is pushed to the repository.

Before creating a release, contributors must ensure that
the changes have been merged into main and that the CI
pipeline has succeeded for the corresponding commit.

For example, to publish version 1.0.1:

```bash
git switch main
git pull --ff-only origin main
git tag -a v1.0.1 -m "Release v1.0.1"
git push origin v1.0.1
```

The release workflow verifies the CI result, builds the
application, runs the tests and quality checks, and
publishes the executable JAR on GitHub Releases.

Users can download the JAR and launch the game with:

```bash
java -jar 2048-1.0.1.jar
```

Java 11 or later is required.


## 9. Issue Management

Issues are used to track bugs, features and documentation tasks.

Each issue should contain:

- A clear title.
- A description of the requested work.
- The expected result.
- An appropriate label when possible.

Contributors should link their branches and Pull Requests to the corresponding issues.

## 10. Team Collaboration

Team members should communicate regularly about their tasks and progress.

Before starting a task, contributors should check the existing issues and avoid duplicating work.

Pull Requests should be kept focused and reasonably small to make reviews easier.


## 11. How to Contribute

Follow these steps to contribute to the project:

1. **Choose or create an issue**
   - Check the existing issues before starting new work.
   - Make sure the task is clear and has not already been assigned.

2. **Create a branch**
   - Start from the latest `main` branch.
   - Use the naming conventions described above:
     - `feature/issue-<number>-<description>`
     - `fix/issue-<number>-<description>`
     - `docs/issue-<number>-<description>`

3. **Make your changes**
   - Follow the project's Java coding conventions.
   - Add or update tests when necessary.
   - Run the tests and quality checks locally.

4. **Commit your changes**
   - Follow the Conventional Commits format.
   - Use clear and meaningful commit messages.

5. **Open a Pull Request**
   - Push your branch to the repository.
   - Open a Pull Request targeting `main`.
   - Link the related issue and describe your changes.

6. **Wait for review and CI checks**
   - At least one approval from another contributor is required.
   - The `Build and test` GitHub Actions check must pass.
   - Address any requested changes before merging.

7. **Merge the Pull Request**
   - Make sure the branch is up to date with `main`.
   - Merge only after the required approval and successful checks.
   - Delete the feature branch after merging, if appropriate.

### Contribution workflow

```mermaid
flowchart TD
    A[Choose or create an issue] --> B[Create a branch from main]
    B --> C[Make changes and add tests]
    C --> D[Commit using Conventional Commits]
    D --> E[Push branch and open Pull Request]
    E --> F[GitHub Actions CI checks]
    F --> G[At least one approval]
    G --> H{Checks passed and approved?}
    H -->|No| C
    H -->|Yes| I[Merge into main]
    I --> J[Close issue and clean up branch]
```
