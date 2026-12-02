# AjelixCode Plugin Catalog

The list of plugins available in AjelixCode's **Plugins → Store**.

## Format

```json
{
  "plugins": [
    {
      "name": "example",
      "displayName": "Example",
      "description": "One sentence describing what it gives the agent.",
      "version": "1.0.0",
      "author": "You",
      "license": "MIT",
      "category": "Code",
      "keywords": ["searchable", "terms"],
      "source": "owner/repo"
    }
  ]
}
```

`source` accepts:
- `owner/repo` — a GitHub repository, fetched as its default-branch archive
- a GitHub repository URL
- a direct `.zip`, `.tar.gz` or `.tgz` URL

The archive must contain a plugin manifest at its root:
`.ajelix-plugin/plugin.json` with a `skills` directory, or
`.claude-plugin/plugin.json` (read as-is).

`subdirectory` is optional, for plugins that live inside a larger repository.

## Adding a plugin

Open a pull request adding one entry. The plugin must be installable from the
`source` you point at — the client downloads and validates it.
