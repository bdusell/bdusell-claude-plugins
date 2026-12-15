# bdusell-claude-plugins

A Claude Code plugin marketplace.

## Plugins

- `bibtex`: formats and generates BibTeX citations according to a personal style guide. Run it as `/bibtex:format`. The rules live in [`SKILL.md`](plugins/bibtex/skills/format/SKILL.md).

## Install

For yourself, in every project:

```bash
claude plugin marketplace add bdusell/bdusell-claude-plugins
claude plugin install bibtex@bdusell-claude-plugins
```

For one project, shared with everyone who clones it (this writes to the project's `.claude/settings.json`):

```bash
claude plugin marketplace add bdusell/bdusell-claude-plugins --scope project
claude plugin install bibtex@bdusell-claude-plugins --scope project
```

Or add this to the project's `.claude/settings.json` yourself:

```json
{
  "extraKnownMarketplaces": {
    "bdusell-claude-plugins": {
      "source": {
        "source": "github",
        "repo": "bdusell/bdusell-claude-plugins"
      }
    }
  },
  "enabledPlugins": {
    "bibtex@bdusell-claude-plugins": true
  }
}
```

Claude Code only honors marketplace entries in a project's settings after you accept the workspace trust dialog for that folder.

## Develop

The marketplace is defined in [`marketplace.json`](.claude-plugin/marketplace.json) and the plugin in [`plugin.json`](plugins/bibtex/.claude-plugin/plugin.json). Validate both with:

```bash
claude plugin validate .
claude plugin validate ./plugins/bibtex
```

To try the plugin without installing it, run `claude --plugin-dir ./plugins/bibtex`.
