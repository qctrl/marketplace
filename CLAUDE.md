# CLAUDE.md

Each folder in `plugins/` is submitted to the Claude plugin directory. Its policy check matches words, and it refuses a version that has any of this text in any plugin file, the plugin's `README.md` and `plugin.json` included:

- Install steps (`/plugin install`, `pip install`), and download or shell commands (`curl`, `sleep`, shell code blocks).
- Package manager names (`pip`, `npm`, `npx`, `uvx`).
- Variables such as `$ARGUMENTS`, `$TOKEN` or `${user_config.name}`. In a skill, write "the user's arguments" instead of `$ARGUMENTS`.
- Names of settings, credentials or agent files (`.mcp.json`, `settings.json`, `CLAUDE.md`), hook names (`SessionStart`), and command-line options (`--plugin-dir`).
- Character codes (`&#39;`), code that looks like an address (`window.top`), and links that are not plain `[text](target)`, such as `<https://example.com>` or a target with a space.
- Key or token parameters in code examples (`api_key=`, `token:`).
- The words "install" and "download" in any form ("installed", "a download link"). Write "the plugin adds no local software" or "a link".
- Reference files full of code (API signatures, dotted names such as `module.function`, credential helpers). The check reads them as commands, addresses or credentials. Do not copy API docs into a plugin: link to the docs page, and keep `skills/<name>/` to `SKILL.md` unless a file is short prose.

Describe what to do in words, and let Claude write the command. Web addresses are allowed.

Before you commit a plugin change, run both checks from the repository root. The first one must print nothing:

    grep -rnE '```(bash|sh|shell|zsh|console)|\$[A-Za-z_{(]|\b(pip3?|npm|npx|uvx?|poetry|brew|curl|wget|sleep)\b|[Ii]nstall|[Dd]ownload|/plugin marketplace|\]\s+\(|<https?:|\]\([^)]* |\.mcp\.json|settings\.json|CLAUDE\.md|AGENTS\.md|SessionStart|PreToolUse|PostToolUse|sub-?agent|(^|[ `(])--[a-z]|&#|&[a-z]+;|window\.|api_key|token *[:=]' plugins/<plugin-name> --exclude=LICENSE --exclude='*.png'
    claude plugin validate ./plugins/<plugin-name> --profile directory

`claude plugin validate` does not run the policy review, so it passes text that the directory refuses. When the directory refuses a new kind of text, add it to the list above and to the search pattern. The search is only a first filter: it cannot see everything the directory refuses, so also read each changed file against the list. A passing search does not mean the directory will accept the version.

Change the `version` in `plugin.json` each time you change a plugin file, so that you submit a new version.
