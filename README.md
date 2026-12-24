# Fluxions Labs organization files

This repository holds the [Fluxions Labs](https://github.com/fluxions-labs) front page and the community files shared by its projects.

| Path | Purpose |
| --- | --- |
| `profile/README.md` | The organization's front page |
| `profile/assets/` | Animated headers for light and dark themes, with still versions for reduced motion |
| `brand/` | Logo mark for light and dark backgrounds, avatar, and social preview (1280 × 640) |
| `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` | Defaults for every project |
| `.github/` | Default issue forms and pull request template |

GitHub uses these defaults in any public Fluxions Labs repository that has no version of its own. A repository with its own `.github/ISSUE_TEMPLATE` folder uses none of the issue forms here. Licenses are never inherited, so each project needs its own `LICENSE`.

## Updating the front page

When a project's status changes, update its entry in `profile/README.md`. Describe only what is on the project's `main` branch.

To rebuild the social preview after editing `brand/social-preview.svg`, on macOS with Chrome installed:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars \
  --window-size=1280,640 --screenshot="$PWD/brand/social-preview.png" "file://$PWD/brand/social-preview.svg"
```
