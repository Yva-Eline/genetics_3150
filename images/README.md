# Images

Save all images referenced in the Markdown files to this folder.

## Naming convention

- Lowercase, hyphens, no spaces
- Descriptive: `life-cycle.png`, `larva-instars.png`,
  `sexing-male-female.png`
- Use `.png` for photos and diagrams; `.jpg` for large photos if
  file size is a concern

## How to reference in Markdown

```markdown
![Alt text describing the image](../images/filename.png)
```

The `../images/` path is relative to the Markdown file's location.
Since the Markdown files are in `foundation/` or `projects/`,
the `../` goes up one level to the repo root, then into `images/`.

## Rendering

- **VS Code / Obsidian / GitHub:** images render inline
- **Canvas:** images do NOT auto-load from relative paths. If you
  mirror the repo to Canvas, upload the images separately and
  replace the Markdown image links with Canvas-embedded images.
  Alternatively, link students to the GitHub-rendered version.
