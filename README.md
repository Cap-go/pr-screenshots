# Capgo pull-request screenshots

This repository stores the screenshots and demo videos embedded in Capgo pull
request descriptions. Keeping them here keeps binary files out of the product
repositories.

## Layout

```
<repository>/<pr-number>/<file>
```

- `capgo.app/4213/cancel-founder-after.png` was added for
  [Cap-go/capgo.app#4213](https://github.com/Cap-go/capgo.app/pull/4213).
- The folder name is always the pull request that shows the file. To find where
  a file is used, open `https://github.com/Cap-go/<repository>/pull/<pr-number>`.
- [`capgo.app/INDEX.md`](capgo.app/INDEX.md) lists the files moved from
  `docs/pr-screenshots/` in capgo.app, with each pull request title and the
  pull requests that embed each file.
  [`capgo.app/moved-from-docs-pr-screenshots.json`](capgo.app/moved-from-docs-pr-screenshots.json)
  maps each old path to its new path.

## Adding screenshots

From a capgo.app checkout, open the pull request first (a draft is fine), then:

```sh
bun scripts/upload-pr-screenshots.ts <pr-number> before.png after.png
```

The script adds every file in one commit and prints Markdown that embeds each
file by that commit SHA:

```
https://raw.githubusercontent.com/Cap-go/pr-screenshots/<commit-sha>/capgo.app/<pr-number>/<file>
```

Always embed the SHA URL, never `main`: a SHA link keeps loading if files move.

## Rules

- This repository is public. Use fictional data only: no secrets, tokens,
  customer data, or real personal details.
- Never delete or overwrite a file that a pull request embeds. Upload a new file
  name instead.
- Keep files small: crop to the changed area, prefer WebP or PNG for images and
  MP4 for videos. The upload script refuses files over 50 MB.
