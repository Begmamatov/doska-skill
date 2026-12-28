# Images

PNG, JPEG, GIF, WebP and SVG, up to 5 MB. Call `image_upload` with **one** source:

| Source | When |
| --- | --- |
| `svg` | A simple picture or chart you draw yourself |
| `url` | A public `https` link |
| `data` | Base64, small files only |
| nothing | A file on disk. The reply contains a one-time `uploadUrl` |

For a file on disk:

```sh
curl -T picture.png "<uploadUrl>"
```

If you can't run commands (in a browser chat, for example), use `url`, `data` or `svg`, or ask the user to add the image to the board themselves.

Every source returns a `fileId`. Use it in an `image` block:

```json
{ "kind": "image", "fileId": "…", "title": "The red line is the delay" }
```

- The title says **what to look at**, not "Figure 1".
- Don't upload images that show passwords, tokens or private data.
- If you saw an image in chat but don't have the file, ask for its path. Don't redraw it and present it as the original.
- `image_read` shows an image that is already on the board.
