# Sourcing Custom Background Images

When no built-in template matches your subject (a specific character, scene,
or product), use the `custom` template with any publicly accessible image URL
as the background.

## Requirements for the background URL

- Publicly fetchable without auth — memegen.link's servers fetch it for you
- A direct link to an image file (jpg/png/webp/gif); pages that redirect or
  require cookies/JS fail with 422
- Any dimensions work; memegen scales to fit

## URL-encoding is mandatory

Image URLs often carry their own query parameters (`?cb=...`, `?v=123`).
Unencoded `?` and `&` break the memegen query string. Encode the entire
background URL:

```python
import urllib.parse

bg = "https://example.com/image.png?cb=123"
url = (
    f"https://api.memegen.link/images/custom/{line1}/{line2}.jpg"
    f"?background={urllib.parse.quote(bg, safe='')}"
)
```

## Sourcing images from wikis (Fandom recipe)

Fandom wiki HTML pages are often behind Cloudflare challenges for plain
fetches, but their MediaWiki API usually responds:

```bash
# List image files used on a page
curl -s -A "Mozilla/5.0" \
  "https://<wiki>.fandom.com/api.php?action=query&titles=<Page>&prop=images&format=json"

# Resolve a file title to its direct URL (and size)
curl -s -A "Mozilla/5.0" \
  "https://<wiki>.fandom.com/api.php?action=query&titles=File:<name>&prop=imageinfo&iiprop=url|size&format=json"
```

Notes:

- `static.wikia.nocookie.net` may serve WebP even when the file extension
  says `.png` — check magic bytes (`RIFF....WEBP`) if a download looks wrong.
- Verify the image visually before using it: clean single subject, space for
  caption text, no pre-existing text, borders, or watermarks. Busy promotional
  graphics make poor meme backgrounds.
- Prefer images whose license permits reuse when publishing the meme; wiki
  fair-use images are fine for personal or commentary use.

## Verified workflow

1. Search the wiki API for candidate images of the subject
2. Download the best candidates and inspect them (dimensions, cleanliness,
   text space)
3. URL-encode the chosen image URL into `?background=`
4. Generate via `images/custom/<line1>/<line2>.jpg?background=<encoded>`
5. Verify the output: valid image magic bytes, subject visible, captions
   readable
