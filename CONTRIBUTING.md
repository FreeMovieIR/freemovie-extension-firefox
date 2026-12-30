# Contributing to FreeMovie Firefox Extension

Thank you for helping improve the FreeMovie Firefox Extension!

## Local Testing

1. Open `about:debugging#/runtime/this-firefox` in Firefox.
2. Click **Load Temporary Add-on...**.
3. Select `manifest.json` inside this repository folder.
4. Validate JSON and JavaScript syntax before opening a PR:

```bash
node -e "JSON.parse(require('fs').readFileSync('manifest.json','utf8'))"
for f in *.js lib/*.js; do [ -f "$f" ] && node --check "$f"; done
```

## Pull Request Guidelines

- Keep `manifest.json` permissions as minimal as possible.
- Bump `version` in `manifest.json` only for release PRs.
- Never commit secrets or personal API tokens.
