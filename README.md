# wallpapers

Wallpaper feed for the app. The app reads `wallpapers.json` and shows whatever is listed there, so new wallpapers can be added without rebuilding the APK.

## Layout

- `wallpapers.json` - the list the app fetches
- `images/` - full-size wallpapers, 1080x1920 WebP
- `images/thumbs/` - 360x640 WebP thumbnails used in the grid

## Add a wallpaper

1. Upload the image to `images/` (WebP or JPG, around 1080x1920).
2. Upload a small thumbnail to `images/thumbs/`.
3. Add one entry to `wallpapers.json`:

```json
{ "id": "unique-id", "title": "Shown name", "category": "Nature",
  "image": "images/unique-id.webp", "thumb": "images/thumbs/unique-id.webp", "size_kb": 120 }
```

4. Commit. The app picks it up on the next pull-to-refresh (raw.githubusercontent.com can cache for a few minutes).

`base_url` in `wallpapers.json` is joined with each relative `image`/`thumb` path, so keep it pointing at this repo's raw main branch.
