# README style for goodput-dev repositories

Every package README follows the same shape, so the suite reads as one product family. The org profile (`profile/README.md`) and agentskillspro's READMEs set the bar: outcome-first, concrete and short.

## Shape (in this order)

1. **Header, centred.** The project name as a wordmark or `# name`, a one-line value proposition in bold that says what the reader gets, not what the code is, then a row of 4–6 badges at most. Badges: CI (the real workflow), licence, latest release once one exists, docs site. All of them must point at `goodput-dev/<repo>`.
2. **Links row:** Website · Docs · Quickstart · Part of Goodput OSS.
3. **Hero screenshot.** A real capture from `scripts/screenshots/`, stored in `docs/assets/`, with alt text. Never a mockup.
4. **Why `<name>`.** Three to five bullets, each phrased as an outcome ("Ship a gateway your security team will approve: …").
5. **Quickstart in 60 seconds.** Copy-pasteable commands that work today, verified by running them. Show what you get with a second screenshot or a short output block.
6. **Features.** Grouped; a table works well. Only what exists in the code; anything planned goes under a "Roadmap" heading with no dates.
7. **How it fits.** The "Part of Goodput OSS" table, using the same rows as the org profile: ultrallm, LMStore, simllm, lmdistill, route-switch, and the `goodput` CLI. Add one line on how this project connects to the others.
8. **Docs and configuration.** Link to the site or docs; keep long reference material out of the README.
9. **Contributing, security, licence.** Short. Licence: "© Goodput".

## Rules

- **Accuracy over polish.** Every command in a README is run before it is committed. Don't invent numbers, benchmarks, users or integrations.
- **No stale names:** cognisoc, Skelf, skelfresearch, lmql-dev, lmql.dev, yourusername, example.com. The LMStore product is "LMStore"; "LMQL" refers only to its query language.
- Aim for 150–300 lines. Move deep reference material to `docs/` or the site.
- No emoji headings, no marketing cost tables without sources, no "coming soon" (use "Roadmap").

## Screenshots

Use `scripts/termshot/termshot.py` from this repo, copied into the package as `scripts/screenshots/termshot.py`. It runs real commands in a pty, keeps their colours, and renders a terminal-window PNG with headless Chromium.

```bash
python3 scripts/screenshots/termshot.py -o docs/assets/quickstart.png -t "ultrallm" --script scripts/screenshots/quickstart.sh
python3 scripts/screenshots/termshot.py -o docs/assets/server.png -t "ultrallm serve" --ansi /tmp/server.log
```

Keep the scripts that produce each image in `scripts/screenshots/`, plus a `make screenshots` target or `scripts/screenshots/run.sh`, so captures can be regenerated. Where a real upstream LLM is needed, use **simllm** as the upstream, so captures are offline, deterministic and need no keys. Web UIs are captured with Playwright (headless Chromium) against the running app.
