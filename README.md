# Krishna Story — Devotional Packages

This repository hosts versioned, downloadable devotional content packages for the Krishna Story Android app.

## Goals
- Add story collections without publishing a new APK.
- Keep installed packages available offline.
- Preserve built-in stories and user data.
- Verify downloads before installation.
- Preserve source attribution and content licensing information.

## Layout
```
catalogue.json
schemas/catalogue.schema.json
schemas/manifest.schema.json
schemas/stories.schema.json
examples/sample-manifest.json
packages/<package-id>/<version>.zip
```

## Package archive format (v1)
Each ZIP contains `manifest.json`, `stories.json`, `attribution.json`, and an optional `images/` directory.

- The manifest identifies the package, version, languages, app compatibility and content files.
- `stories.json` is an object with `contentVersion: 1` and a `stories` array.
- Each story has a stable package-local `id`, `title`, `contentHtml`, and `sourceUrl`; optional fields include excerpt, sourceName, language, categories, publishedAt and a relative image path.
- Validate story IDs for uniqueness and verify every referenced image exists inside the archive.
- Attribution records original sources, authors/publishers, licences and source URLs. A source URL alone does not grant redistribution rights.
- Images are local to the package and referenced by relative paths.

## Validation and safety
1. Validate the manifest and schema version before extraction.
2. Reject absolute paths, parent-directory traversal, duplicate paths and unsupported schema versions.
3. Verify SHA-256 against the catalogue before installation.
4. Enforce archive and extracted-size limits.
5. Install into a package-specific directory; never overwrite built-in story data.
6. Stage updates and swap only after validation succeeds.
7. Removing a package removes only its files; do not silently delete user notes, bookmarks or progress.
8. Publish only content with clear reuse/distribution rights and complete attribution.

The app reads `catalogue.json`. Package URLs should reference immutable, versioned release assets. This is the initial contract and will be validated against the Android importer before publishing a real content package.
