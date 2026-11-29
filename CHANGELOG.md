# Changelog

## [v0.3.7](https://github.com/komapotter/go-git-aico/compare/v0.3.6...v0.3.7) - 2026-11-29

### Other Changes
- actions.lock を導入する by @komapotter in https://github.com/komapotter/go-git-aico/pull/46
- Bump Songmu/tagpr from 1.20.3 to 1.22.0 by @dependabot[bot] in https://github.com/komapotter/go-git-aico/pull/48

## [v0.3.6](https://github.com/komapotter/go-git-aico/compare/v0.3.5...v0.3.6) - 2026-11-28

### Other Changes
- OpenAIのデフォルトモデルをgpt-6-lunaに移行 by @komapotter in https://github.com/komapotter/go-git-aico/pull/40
- Anthropic対応を削除してOpenAI専用にする by @komapotter in https://github.com/komapotter/go-git-aico/pull/42

## [v0.3.5](https://github.com/komapotter/go-git-aico/compare/v0.3.4...v0.3.5) - 2026-10-23

### Other Changes
- go.mod の Go バージョンを 1.26.10 に上げ、toolchain を go1.27.3 にする by @komapotter in https://github.com/komapotter/go-git-aico/pull/37

## [v0.3.4](https://github.com/komapotter/go-git-aico/compare/v0.3.3...v0.3.4) - 2026-09-20

### Other Changes
- Add OS keyring-backed auth register/remove/status/switch by @komapotter in https://github.com/komapotter/go-git-aico/pull/34

## [v0.3.3](https://github.com/komapotter/go-git-aico/compare/v0.3.2...v0.3.3) - 2026-09-20

### Other Changes
- Add git-aico -V to print version by @komapotter in https://github.com/komapotter/go-git-aico/pull/31

## [v0.3.2](https://github.com/komapotter/go-git-aico/compare/v0.3.1...v0.3.2) - 2026-09-20

### Other Changes
- Add a gh-like braille spinner while generating commit messages by @komapotter in https://github.com/komapotter/go-git-aico/pull/20
- Add Songmu/tagpr git tagging automation by @komapotter in https://github.com/komapotter/go-git-aico/pull/22
- Release for v2026.920.0 by @github-actions[bot] in https://github.com/komapotter/go-git-aico/pull/23
- Drop standalone release.yml; keep tagpr for tags and changelog by @komapotter in https://github.com/komapotter/go-git-aico/pull/25
- Release for v2026.920.1 by @github-actions[bot] in https://github.com/komapotter/go-git-aico/pull/26
- Switch tagpr from CalVer to semver for go install @latest by @komapotter in https://github.com/komapotter/go-git-aico/pull/28

## [v2026.920.1](https://github.com/komapotter/go-git-aico/compare/v2026.920.0...v2026.920.1) - 2026-09-20

### Other Changes
- Drop standalone release.yml; keep tagpr for tags and changelog by @komapotter in https://github.com/komapotter/go-git-aico/pull/25

## [v2026.920.0](https://github.com/komapotter/go-git-aico/compare/v0.3.1...v2026.920.0) - 2026-09-20

### Other Changes
- Add a gh-like braille spinner while generating commit messages by @komapotter in https://github.com/komapotter/go-git-aico/pull/20
- Add Songmu/tagpr git tagging automation by @komapotter in https://github.com/komapotter/go-git-aico/pull/22

## [v0.3.1](https://github.com/komapotter/go-git-aico/compare/v0.2.0...v0.3.1) - 2025-05-11

- Update anthropic.go to handle multiple response content by @komapotter in https://github.com/komapotter/go-git-aico/pull/17

## [v0.3.0](https://github.com/komapotter/go-git-aico/compare/v0.1.1...v0.3.0) - 2025-05-06

- Add Anthropic model support and update configuration options by @komapotter in https://github.com/komapotter/go-git-aico/pull/15
- Update README to mention Claude Code as a code contributor tool by @komapotter in https://github.com/komapotter/go-git-aico/pull/16

## [v0.2.0](https://github.com/komapotter/go-git-aico/compare/v0.1.1...v0.2.0) - 2025-05-06

- Add Anthropic model support and update configuration options by @komapotter in https://github.com/komapotter/go-git-aico/pull/15
- Update README to mention Claude Code as a code contributor tool by @komapotter in https://github.com/komapotter/go-git-aico/pull/16

## [v0.1.1](https://github.com/komapotter/go-git-aico/compare/v0.1.0...v0.1.1) - 2025-02-01

- Improve error handling by including response body in non-OK HTTP status error messages by @komapotter in https://github.com/komapotter/go-git-aico/pull/13
- Add GitHub Actions workflow for release on tag push by @komapotter in https://github.com/komapotter/go-git-aico/pull/14

## [v0.1.0](https://github.com/komapotter/go-git-aico/compare/v0.0.1...v0.1.0) - 2024-06-23

- Added an option to output commit message suggestions in Japanese. by @komapotter in https://github.com/komapotter/go-git-aico/pull/10
- Add flag package for command-line options parsing and improve help message by @komapotter in https://github.com/komapotter/go-git-aico/pull/11

## [v0.0.1](https://github.com/komapotter/go-git-aico/commits/v0.0.1) - 2024-05-19

- Refactor error handling in AskOpenAI function for better error reporting by @komapotter in https://github.com/komapotter/go-git-aico/pull/1
- Refactored code to use environment variables for OpenAI API key. by @komapotter in https://github.com/komapotter/go-git-aico/pull/2
- Feature/test for commit message by @komapotter in https://github.com/komapotter/go-git-aico/pull/3
- Refactored commit message handling by @komapotter in https://github.com/komapotter/go-git-aico/pull/4
- Update OpenAI model to gpt-4o in openai.go by @komapotter in https://github.com/komapotter/go-git-aico/pull/5
- Update OpenAI integration to allow configuration of model, temperature, and max tokens. by @komapotter in https://github.com/komapotter/go-git-aico/pull/6
- Added instructions for setting environment variables in README.md. by @komapotter in https://github.com/komapotter/go-git-aico/pull/7
- Added help message for command line options. by @komapotter in https://github.com/komapotter/go-git-aico/pull/8
- Add Japanese Output Option to Commit Message Generator by @komapotter in https://github.com/komapotter/go-git-aico/pull/9
