# Releasing 2BHook

CI runs on GitHub Actions, on the `windows-2025-vs2026` runner (Visual Studio 2026, MSVC v145):

- **Build** (`.github/workflows/build.yml`) runs on every push and pull request to `master`. It builds Release x64 and keeps the DLL and PDB as a workflow artifact for 14 days. It never releases.
- **Release** (`.github/workflows/release.yml`) runs when a `v*` tag is pushed. It:
  1. takes the release notes from `.github/release-notes/<tag>.md` if the tagged commit has that file, or otherwise writes a changelog from the commits since the previous `v*` tag. It also checks the notes' Nexus summary (see below), before building, so bad notes fail in seconds;
  2. builds Release x64;
  3. packages `2BHook-<tag>.zip` (the DLL and README). The PDB isn't released; the Build workflow's artifact has it;
  4. creates the GitHub release with the zip and the notes;
  5. uploads the zip to Nexus Mods, if that is configured. It's uploaded as a new version of the main file, with the name `2BHook <tag>`, the version from the tag (`v1.2.0` becomes `1.2.0`), and the summary as its description. The mod page's version is set to match, and the changes are added to the mod's changelog as plain text.

To cut a release:
1. Set the version in `Version.h`. It's the only place it's set: the DLL's version resource, the menu title and the log all read it. A hotfix sets `HOOK_VERSION_HOTFIX` and is tagged with all four numbers (`v1.2.3.1`); its Nexus upload archives the version it replaces.
2. Optionally, add hand-written notes as `.github/release-notes/v<version>.md`, with a Nexus summary (see below).
3. Commit, then push Fluorine first if it has new commits, then 2BHook.
4. Push the matching tag:
   ```
   git tag v1.2.0
   git push origin v1.2.0
   ```

The Release workflow refuses a tag that doesn't match `Version.h`.
To release an existing tag again (for example after fixing the workflow), run **Release** from the Actions tab with that tag. It replaces the GitHub release's files and notes, but on Nexus it adds another version of the file, so delete the duplicate there, or delete the `NEXUSMODS_FILE_ID` variable first to skip the Nexus step.

## The Nexus summary

Nexus shows a short description under each file, at most 255 characters. Put it in the notes file in a `nexus-summary` block. The block can go anywhere in the file, and its lines are joined with spaces:

````markdown
## 2BHook v1.2.0

```nexus-summary
November 2026 Update. Supports the new Steam build and v1.02 unpacked.
```

The rest of the notes...
````

The block is taken out of the GitHub release notes. The job fails before building if the summary is over 255 characters (counted the way the Nexus API counts them), if it's empty or not closed, or if there's more than one block. Without a block, the summary is the notes' opening paragraph (the first text that isn't a heading), shortened to 255 characters at a word boundary. For a release with no notes file, that's the first few commit subjects.

## Repository secrets and variables

Set these under **Settings > Secrets and variables > Actions**. The GitHub release needs none of them; it uses the workflow's own token. Without all three, the Nexus Mods step is skipped with a notice.

| Name | Kind | Value |
|---|---|---|
| `NEXUSMODS_API_KEY` | Secret | A Nexus Mods API key, from your account's API key settings (Site Preferences, API Keys). |
| `NEXUSMODS_MOD_ID` | Variable | The mod's v3 API id. This is not the number in the mod page URL: look it up with `curl -H "apikey: <key>" https://api.nexusmods.com/v3/games/<game>/mods/<url number>` and take `data.id` (2B Hook: `8375186227210`). |
| `NEXUSMODS_FILE_ID` | Variable | The v3 id of the file that each release adds a new version to. This is not the file id in download links: list them with `curl -H "apikey: <key>" https://api.nexusmods.com/v3/mods/<mod id>/files` and take the active file's `id` (2B Hook: `820696`). |

The upload goes through `Nexus-Mods/upload-action`, which uses Nexus Mods' v3 Upload API (currently in open beta). It adds a new version to an existing file, so upload the first file to the mod page by hand.
