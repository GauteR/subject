# Subject

Fills in the subject line when you send mail in **World of Warcraft: Forever**, so you never have to type one.

## What it does

- Attach an item and the subject becomes that item's name. Stacks get a count: `Linen Cloth x20`.
- Send gold with no item attached and the subject becomes the amount: `Money: 12g 5s 3c`.
- It never overwrites a subject you typed yourself. It only fills an empty subject, one it set earlier, or the plain item name the game fills in on its own.
- Take the item or the money off the mail again and the subject it filled in is cleared.
- After you send the mail or close the mailbox, its subject is cleared so the next mail starts fresh.

## Install

1. Copy the `subject` folder into `World of Warcraft\_forever_\Interface\AddOns\`.
2. Restart the game, or `/reload` if you are only updating.
3. Turn on **Subject** in the AddOns list if it is off.

There are no other addons to install, and there is nothing to set up. Open a mailbox and attach something.

## Using it

| Command | What it does |
| --- | --- |
| `/subject` | Shows whether the addon is on and which version you have. |
| `/subject debug` | Turns diagnostic messages in chat on or off. Useful if the subject is not filled in. |

There is no Options panel.

## Settings

Change these in `subject/Config.lua`, then `/reload`.

| Setting | Default | What it does |
| --- | --- | --- |
| `ENABLED` | `true` | Set to `false` to stop filling subjects. `/subject` still answers. |
| `FROM_ITEM` | `true` | Use the first attached item's name as the subject. |
| `FROM_MONEY` | `true` | Use the money amount when no item is attached. |
| `SHOW_ITEM_COUNT` | `true` | Add ` x<count>` for stacks. |
| `MAX_SUBJECT_LENGTH` | `64` | Longer subjects are cut to this length (the game's limit). |
| `VERSION` | `"1.0.1"` | Version shown by `/subject`. |

The addon saves nothing between sessions.

## Development

Run the tests from the repo root (needs `lua` on your PATH):

```bash
for f in tests/test_*.lua; do lua "$f"; done
```

That runs `tests/test_subject.lua`, `tests/test_release_meta.lua` and `tests/test_changelog_meta.lua`.

Copy the addon into your local Forever install, then `/reload` in game:

```powershell
.\scripts\publish-local.ps1
```

```bash
./scripts/publish-local.sh
```

The script finds common Forever paths. Override it with `-Destination` / `--destination`, the `SUBJECT_FOREVER_ADDONS` environment variable, or `scripts/forever-addons.path`.

The version comes from `@project-version@` in the TOC when packaged, and from `Config.VERSION` before that. Releases: see [`docs/RELEASE.md`](docs/RELEASE.md).

| Doc | Contents |
| --- | --- |
| [`docs/RELEASE.md`](docs/RELEASE.md) | Packaging and releasing |
| [`docs/CURSEFORGE.md`](docs/CURSEFORGE.md) | CurseForge / Wago description |
| [`CHANGELOG.md`](CHANGELOG.md) | Changes per version |

## License

[MIT](LICENSE) © 2026 GauteR
