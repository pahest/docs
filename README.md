# Pahest docs

The user guide of [Pahest](https://github.com/pahest/pahest). Pahest shows your sessions with Claude Code, Codex and the Claude desktop app in your browser, and makes backups of them.

Read the guide at [pahest.revdoku.net](https://pahest.revdoku.net).

[Revdoku](https://revdoku.com) publishes the site from this repository. Each push to the `main` branch updates the site.

## Files

The guide is in the Mintlify format.

| File or folder | Content |
| --- | --- |
| `docs.json` | The name of the site, the colors, and the sequence of the pages. |
| `*.mdx` | One page each. The top of each file has the title and a description of one line. |
| `images/` | The screenshots, and `pahest-icon.png`, the icon with 512 pixels. |
| `favicon.png` | The icon of the site, 64 pixels. |
| `logo/` | The logo at the top of each page: the icon and the name. `light.png` is for the light theme and `dark.png` is for the dark theme. |

## Rules for the pages

- Tell the reader only how to use Pahest. Do not tell how Pahest works inside, and do not give instructions for other tools.
- Write Simplified Technical English (STE): short sentences, active voice, one word for one meaning, `can`, `will` and `must`. Software verbs such as `run`, `click`, `install` and `delete` are permitted.
- Each output block is real output of Pahest. Do not write output by hand. You can cut lines and put `…` in their place.
- Remove personal data from output. Write the user name as `you`, so that a home folder is `/Users/you`. Do not show names of real projects, folders or sessions.
- When a new version of Pahest changes its text or its pages, run it again and replace the output and the screenshots.
- Use only these components: `Frame`, `Steps` and `Step`, `CardGroup` and `Card`.

## Source of the output

The output and the screenshots in this guide are from Pahest 0.2.0 on 2026-12-18. They come from a test home folder with invented sessions: 7 Claude Code sessions and 3 Codex sessions about invented projects (`recipes`, `garden-planner`, `blog`). In the output, the path of the test home folder is replaced with `/Users/you`, and the temporary folder of `pahest` is cut with `…`.

| Page | Output |
| --- | --- |
| `install` | `pahest --version` |
| `view` | A run of `pahest` |
| `backup` | `pahest backup`, `pahest restore`, and `pahest restore` with a backup and a folder. The `Kept` line is from a second `pahest backup`, after one session file was deleted. |
| `problems` | The messages, from the same test home folder. The messages about no sessions come from an empty home folder. The message about a space comes from a folder name with a space and no quotes. For the damaged session and the file that cannot be copied, the test home folder had a damaged compressed Codex session and a settings file without read permission. |
