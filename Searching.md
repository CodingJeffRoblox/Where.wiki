# Searching

Type in the search box on **Home**, or press **Ctrl K** anywhere. Results
appear as you type, grouped by kind (Projects, Tasks, Notes, Links, Files…),
with the matching words highlighted.

## How matching works

- **Every word must match.** `website login` finds items that contain both.
- **Starts-with matching.** `auth` finds *authentication*, *author*…
- **Upper or lower case doesn't matter.**
- **Punctuation is ignored.** `auth.dart` searches for `auth` and `dart`.
- Titles, notes, addresses (URLs), file names and paths are all searched.

## Search follows connections

If something matches, the project it belongs to is shown too, a little
lower. Search also works in the other direction: `website authentication`
finds the task *Fix Firebase authentication* because that task is inside
the *Website* project, even though the task's title doesn't say "website".

## Filters

Add `kind:` (or `is:` / `type:`) to show only one kind:

| Filter | Shows |
|---|---|
| `kind:project` | Projects |
| `kind:task` | Tasks |
| `kind:note` | Notes |
| `kind:bookmark` | Links saved from your browser |
| `kind:website` | Websites |
| `kind:file` · `kind:folder` | Indexed files and folders |
| `kind:image` · `kind:video` | Pictures and videos from indexed folders |
| `kind:repository` | Code repositories |
| `kind:person` | People |

Examples:

- `kind:task login`: tasks that mention *login*
- `is:note kind:task website`: notes **and** tasks about *website*
- `kind:task` on its own: your most recent tasks

## Tips

- Use **↑ ↓** to move through results and **Enter** to open one.
- Search is fast because it runs on your computer. Nothing is sent anywhere.
- Can't find a file? Make sure its folder is indexed and refreshed
  (**Settings → Indexed folders → Refresh all**). Where searches file
  **names and paths**, not what's inside files (yet).
