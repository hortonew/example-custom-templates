# Custom Templates

Your app can browse any GitHub repo that follows this format:

1. An `index.json` at the repo root listing all available templates
2. Each template as an `ExportedTemplate` JSON file in the `templates/` directory

Users browse and install templates directly from the app: **Templates → Browse**.

## Repository Structure

```
index.json              # Template index (array of entries)
templates/
  gym-workouts.json     # Individual template files
  books-read.json
```

## index.json Format

```json
[
  {
    "name": "Template Name",
    "description": "Short description",
    "icon": "🏋️",
    "color": "#22c55e",
    "category": "fitness",
    "author": "hortonew",
    "file": "templates/gym-workouts.json",
    "download_url": ""
  }
]
```

The `download_url` field is auto-populated by the app when left empty — it constructs the raw GitHub URL from the repo and file path.

## Template File Format

```json
{
  "export_version": "1.0",
  "exported_at": "2026-02-07T00:00:00Z",
  "template": {
    "name": "...",
    "description": "...",
    "icon": "...",
    "color": "...",
    "schema_definition": { ... },
    "marketplace_metadata": null
  },
  "sample_items": [ ... ]
}
```

## Contributing

1. Create your template in and export it (Templates → Export)
2. Save the JSON file in `templates/`
3. Add an entry to `index.json`
4. Open a PR

