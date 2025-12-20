# newsclip-robots-check

Fetch and display robots-related hints for crawling hygiene.

A small utility intended for clean, automatable news workflows.

## Why this exists
- Support quick checks and repeatable automation without heavy dependencies.
- Keep one-off scripts organized instead of scattering snippets across projects.

## Related links
- [Newsclip](https://newsclip.com/)
- [Newsclip Privacy](https://newsclip.com/privacy/)
- [Newsclip Terms](https://newsclip.com/terms/)

## Usage
Run locally:

```bash
npm install
npm run start -- https://newsclip.com/
```

## Notes
- Treat output as advisory, not a strict source of truth.
- Best-effort parsing is used to keep dependencies minimal.

## License
MIT
