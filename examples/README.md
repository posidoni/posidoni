# Examples

Small commented files to copy from. The project in them is made up: a Go service called "hello".

- [mise.toml](mise.toml): tools and tasks of a project of my own
- [Taskfile.yml](Taskfile.yml): tasks of a project that I share with a team
- [Makefile](Makefile): `make <task>` for a project on mise, passes every name on to `mise run`
- [.golangci.yml](.golangci.yml): Go linters and formatters, everything on
- [.gitlab-ci.yml](.gitlab-ci.yml): GitLab CI, strict

## Language servers

What runs in my Neovim. The names are those of
[nvim-lspconfig](https://github.com/neovim/nvim-lspconfig); `mise` and `likec4` have a config of my own.
Only Go is formatted on save, the rest by a command.

| Files | Server |
| --- | --- |
| Go | `gopls` |
| Protobuf | `buf_ls` |
| Python | `ty` |
| TypeScript, JavaScript, JSON, CSS | `biome` |
| JSON schemas | `jsonls` |
| YAML | `yamlls` |
| GitLab CI | `gitlab_ci_ls` |
| TOML | `tombi` |
| `mise.toml` | `mise` |
| Dockerfile, Compose | `docker_language_server` |
| Shell | `bashls` |
| Nushell | `nushell` |
| Lua | `emmylua_ls` |
| Typst | `tinymist` |
| LikeC4 | `likec4` |
| Spelling, every file | `typos_lsp` |
