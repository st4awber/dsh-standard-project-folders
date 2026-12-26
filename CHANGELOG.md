# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-26

### Added

- Initial release of `dsh-standard-project-folders`: a DSH bundle adding the `standard-folders` Agent preset (display name「标准项目文件夹」), modeled on the shipped **standard** preset of DSH `0.3.0-rc.5`.
- Project-folder organization: one project maps to one folder under the workspace; all files of that project (documents, code, images, tables, downloads, logs, temporary files) are saved together, regardless of extension.
- Direct tool `use_project({ name })` to declare or switch the current project per conversation; same folder name is reused across conversations; different names create separate folders.
- Isolated `fs` service wrapper for `tool-fs`: stock `read` / `write` / `edit` / `apply_patch` automatically target the active project folder and return real paths; project-relative subpaths stay inside the active project.
- Direct tool `download_file({ url, file_path?, overwrite? })` saving HTTP(S) downloads into the active project folder or a project-relative/explicit project subpath; workspace-confined with unique-name protection.
- `tools/pre-execute` / `tools/post-execute` root-directory guard: new or modified root-level files created by shell or direct scripts are moved into the active project folder before the tool returns, with a `[project-folders]` notice.
- System prompt policy section tailored to standard mode's direct tool calls.
- 25 offline integration checks against real Cordis, real `LocalFileSystem`, and stock `@deepseek-ai/dsh-tool-fs`.
- Documentation: Chinese README, architecture notes, contribution guide, MIT license.

[1.0.0]: https://github.com/st4awber/dsh-standard-project-folders/releases/tag/v1.0.0
