# Changelog

## 🚀 v0.1.0 (2026-03-24)

- fix(gitFlow): Unify gir workflow


## 🩹 v0.0.9 (2026-01-16)

- fix(gitflow): update trigger for upmerge workflow to respond to push events on main branch (03d1249)
- feat(gitflow): add rule for merging main into develop in validation workflow (0f63e5f)
- fix(gitflow): improve PR creation and fetching logic in upmerge workflow (ea9d093)
- chore: add initial changelog file following Keep a Changelog format (#21) (01a0e4f)
- chore: update release workflows to use dynamic target branch input (5d2eaaf)
- chore: update CI/CD workflows to include main branch and remove unnecessary integration tests (80b459d)
- chore(release): Release v0.0.7 (#19) (ff65a61)
- (chore) Hotfix trigger release (#14) (22b8fcb)
- chore(release): Release v0.0.6 (#13) (1ab0bb5)
- Update README with current extensions list (a3dc699)


All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-12-30

### Added

- Add rebase-open-prs workflow (#44)
- align extension icons to consistent WinCC OA brand style (#42) (#43)
- enhance create-release-branch workflow with branch type selection and hotfix support
- add rule for merging main into develop in validation workflow

### Fixed

- update PR activity workflow to v1.0.1 (#63)
- auto-merge major Dependabot updates (#57)
- correct publisher typo and keyword spelling in package.json (#46)
- update trigger for upmerge workflow to respond to push events on main branch
- improve PR creation and fetching logic in upmerge workflow

### Changed

- pin PR activity workflow to v1.0.0 (#62)
- pin PR activity workflow to v1.0.0
- add pull request activity labels (#58)
- bump crazy-max/ghaction-github-labeler from 6 to 7 (#56)
- bump crazy-max/ghaction-github-labeler from 6 to 7
- upmerge main -> develop (#40)
- align .github with the template (workflows, rulesets, settings) (#53)
- use org changelog actions, drop local copies (#52)
- align README with extensionPack (#49)
- add changelog scripts and markdownlint config (#41)
- remove obsolete build and push workflow for WinCC OA image (#36)
- include all public org VS Code extensions (#35)
- remove sync + align prerelease/release (#34)
- rename repo to vscode-winccoa-tools-package (#33)
- bump actions/checkout from 4 to 6 (#26)
- bump actions/github-script from 7 to 8 (#27)
- bump actions/setup-node from 4 to 6 (#28)
- upmerge main -> develop (#25)
- upmerge main -> develop (#23)
- add initial changelog file following Keep a Changelog format (#21)
- feat(upmerge) Upmerge main into develop (#20)
- update release workflows to use dynamic target branch input
- update CI/CD workflows to include main branch and remove unnecessary integration tests
- bump actions/setup-node from 4 to 6 (#6)
- bump actions/checkout from 4 to 6 (#5)
- bump actions/upload-artifact from 4 to 6 (#7)
- Feature/r2 (#18)
- add required job verification for CI/CD, PR Labels, and Git Flow Validation; update required status checks (#17)
- (chore) Hotfix trigger release (#14)
- Upmerge 0.0.6 (#16)
- update create-release-branch workflow to handle optional leading 'v' in version and improve error messaging for branch creation failures (#12)
- change enforcement mode from evaluate to active for branch protection rules
- remove required conversation resolution from branch protection rules
- strip empty parameters blocks from rules to ensure API compatibility
- replace jq with Python for generating topics payload in apply-settings workflow
- enhance validation for GitHub token admin access and add debug output for OAuth scopes
- enhance GitHub token validation for admin access in apply-settings workflow
- enhance GitHub token validation in apply-settings workflow
- no risk no fun
- add repository settings and rulesets for branch protection and workflows
- update pull request templates and workflows for better organization and validation
- update pre-release workflows to reflect naming and group changes for beta and alpha releases
- add Git Flow validation and update pre-release workflows for pull request events
- refactor pre-release workflow to wait for PR Labels and remove workflow_run triggers
- update pre-release workflows to include additional triggering workflows
- add cleanup job for old prereleases in pre-release workflow
- update target_commitish to use specified branch or current SHA in prerelease workflow
- update CI/CD pipeline to trigger on release branches
- update version to 0.0.6 in package.json and package-lock.json
- update version to 0.0.5 in package.json and package-lock.json
- update gh release commands to specify repository for prerelease handling
- reduce number of kept prereleases to 2 and improve repo reference in cleanup steps
- clean up old pre-releases
- add integration tests for WinCC OA and remove obsolete workflows
- add detect-extension-pack job to determine if the project is an extension pack
- update permissions and specify secrets in sync-template-files.yml
- update permissions and specify secrets in sync-org-files.yml
- sync template files
- update permissions and specify secrets for sync-template-files.yml
- Update sync-template-files.yml for permissions and cleanup
- Remove workflows write permission
- Add workflows permission to sync-template-files.yml
- sync gh org files to repository
- Add workflows to sync organization and template files to repositories
- Update README with current extensions list
- Add new extensions to package
- run release workflow only on push to main (push-only)
- Update package.json

## [Unreleased]
