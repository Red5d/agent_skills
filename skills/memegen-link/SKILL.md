---
name: memegen-link
description: "Use when generating memes from text captions — stateless URL API with 209+ templates, styles, and custom backgrounds."
version: 1.2.0
---

# Memegen.link — API-Driven Meme Generation

Free, open-source, stateless API for generating memes from URLs. No authentication required for basic use (watermarked). 209+ popular meme templates available.

## When to use

- User requests meme generation
- Need visual humor for social media, documentation, or communication
- Creating quick visual aids or reaction images
- Automating meme creation in workflows

## API Basics

**Base URL**: `https://api.memegen.link/`

**Stateless design**: All information encoded in the URL. No session state, no database lookups.

**Authentication**: Optional. Unauthenticated requests are watermarked and may be rate-limited. Sponsors ($10/month+) get API keys for watermark-free generation.

## Core Endpoints

### 1. List Templates

```bash
curl -s https://api.memegen.link/templates/
```

Returns JSON array with 209 templates. Each template includes:
- `id`: Template identifier (e.g., "drake", "ackbar")
- `name`: Human-readable name
- `lines`: Number of text fields (1-8)
- `overlays`: Number of overlay positions
- `styles`: Available style variants (if any)
- `blank`: URL to blank template image
- `example`: Example usage with text and URL
- `source`: Know Your Meme or source link
- `keywords`: Search keywords

### 2. Generate Meme

**Basic format**:
```
https://api.memegen.link/images/{template_id}/{line1}/{line2}/...jpg
```

**Example**:
```
https://api.memegen.link/images/ackbar/Admiral_Ackbar/its_a_trap.jpg
```

### 3. Template Details

```bash
curl -s https://api.memegen.link/templates/{template_id}
```

Returns JSON with template metadata and example. Caveat: this per-template endpoint can return 403/404 even for valid IDs — the full list endpoint is the reliable source of truth.

## Text Encoding Rules

**Critical for URL construction**:

| Character | Encoding | Example |
|-----------|----------|---------|
| Space | `_` (underscore) | `hello_world` → "hello world" |
| Literal underscore | `__` (double underscore) | `my__variable` → "my_variable" |
| Literal dash | `--` (double dash) | `test--case` → "test-case" |
| Empty line | `_` (single underscore) | `_/text` → empty first line |
| Apostrophe | `'` (keep as-is) | `don't` works directly |
| Exclamation | `!` (keep as-is) | `wow!` works directly |
| Comma | `,` (keep as-is) | `hello, world` works directly |

**Empty lines**: use `_` as the path segment — an empty string produces `//` in the URL and triggers a redirect loop.

**Reserved characters** that need special handling:
- Tilde + Q (`~q`) for certain reserved URL characters
- Use URL encoding for `?`, `/`, `%`, etc. when needed

## Advanced Features

### Styles

75 templates have multiple style variants. Specify with query parameter:

```
https://api.memegen.link/images/{template_id}/{text}.jpg?style={style_name}
```

**Example** (Bongo Cat has "animated" and "default"):
```
https://api.memegen.link/images/bongo/test/text.jpg?style=animated
```

**Note**: Animated styles return GIF files (GIF89a format), not JPEG/WebP.

### Custom Backgrounds

Use `custom` template with `background` parameter:

```
https://api.memegen.link/images/custom/{line1}/{line2}.jpg?background={image_url}
```

**Example**:
```
https://api.memegen.link/images/custom/line1/line2.jpg?background=https://example.com/image.png
```

URL-encode the background value (`urllib.parse.quote(url, safe='')`) — image URLs often carry their own query params, and unencoded `?`/`&` break the memegen query string. To source a character/subject image when no template exists (Fandom API recipe + vision verification), see `references/custom-backgrounds.md`.

### Style as Overlay

Overlay an image on top of a template using `style` parameter with image URL:

```
https://api.memegen.link/images/{template_id}/{text}.jpg?style={overlay_image_url}
```

**Example**:
```
https://api.memegen.link/images/ackbar/test/text.jpg?style=https://example.com/logo.png
```

### Custom Dimensions

Specify output size with `width` and `height` parameters:

```
https://api.memegen.link/images/{template_id}/{text}.jpg?width=800&height=600
```

## Implementation Examples

### Python (urllib)

```python
import urllib.request

def generate_meme(template_id, lines, output_path, style=None, width=None, height=None):
    """Generate a meme using memegen.link API."""
    # Encode lines (replace spaces with underscores)
    encoded_lines = [line.replace(' ', '_') for line in lines]
    
    # Build URL
    url = f"https://api.memegen.link/images/{template_id}"
    for line in encoded_lines:
        url += f"/{line}"
    url += ".jpg"
    
    # Add query parameters
    params = []
    if style:
        params.append(f"style={style}")
    if width:
        params.append(f"width={width}")
    if height:
        params.append(f"height={height}")
    
    if params:
        url += "?" + "&".join(params)
    
    # Download with User-Agent header (required)
    req = urllib.request.Request(url)
    req.add_header('User-Agent', 'Mozilla/5.0 (compatible; MemegenClient/1.0)')
    
    with urllib.request.urlopen(req) as response:
        data = response.read()
        with open(output_path, 'wb') as f:
            f.write(data)
    
    return output_path

# Usage
generate_meme(
    template_id="ackbar",
    lines=["Admiral Ackbar", "it's a trap!"],
    output_path="/tmp/meme.jpg"
)
```

### Python (requests)

```python
import requests

def generate_meme(template_id, lines, output_path, **kwargs):
    """Generate a meme using memegen.link API."""
    encoded_lines = [line.replace(' ', '_') for line in lines]
    
    url = f"https://api.memegen.link/images/{template_id}"
    for line in encoded_lines:
        url += f"/{line}"
    url += ".jpg"
    
    params = {k: v for k, v in kwargs.items() if v}
    
    headers = {'User-Agent': 'Mozilla/5.0 (compatible; MemegenClient/1.0)'}
    response = requests.get(url, params=params, headers=headers)
    response.raise_for_status()
    
    with open(output_path, 'wb') as f:
        f.write(response.content)
    
    return output_path
```

### Bash (curl)

```bash
#!/bin/bash
template_id="ackbar"
line1="Admiral_Ackbar"
line2="it's_a_trap!"
output="/tmp/meme.jpg"

curl -s -A "Mozilla/5.0" \
  "https://api.memegen.link/images/${template_id}/${line1}/${line2}.jpg" \
  -o "${output}"

echo "Meme generated: ${output}"
```

## Popular Templates Reference

| Template ID | Name | Lines | Use Case |
|-------------|------|-------|----------|
| `drake` | Drakeposting | 2 | Rejecting/accepting comparison |
| `ackbar` | It's A Trap! | 2 | Revealing a trap or trick |
| `fine` | This Is Fine | 2 | Ignoring chaos/problem |
| `woman-cat` | Woman Yelling at a Cat | 2 | Argument/reaction format |
| `stonks` | Stonks | 2 | Poor financial decisions |
| `guy` | How to Catch a Guy | 3-4 | Step-by-step instructions |
| `3hd` | Three-Headed Dragon | 3 | Triple comparison |
| `astronaut` | Always Has Been | 4 | Conspiracy/revelation format |
| `chair` | American Chopper Argument | 6 | Escalating argument |
| `ptj` | Phoebe Teaching Joey | 8 | Repetitive instruction |

**Full list**: Query `https://api.memegen.link/templates/` for all 209 templates.

## Best Practices

1. **Always include User-Agent header** — requests without it may get 403 Forbidden
2. **URL-encode special characters** when needed (use Python's `urllib.parse.quote`)
3. **Check template lines** before generating — some templates require specific line counts
4. **Handle GIF output** for animated styles — check magic bytes or Content-Type header
5. **Rate limiting** — unauthenticated requests may be limited; space out bulk generation
6. **Watermark awareness** — unauthenticated memes have watermark; mention this to users
7. **Verify template IDs against the live list** — never guess abbreviations; plausible guesses 404 (Drakeposting is `drake`, not `drk`)

## Common Issues

### 403 Forbidden

**Cause**: Missing User-Agent header
**Fix**: Add `User-Agent: Mozilla/5.0` header to requests

### 404 Not Found

**Cause**: Invalid template ID or incorrect line count
**Fix**: Verify template exists at `https://api.memegen.link/templates/{id}` and check required lines

### 422 Unprocessable Entity

**Cause**: Invalid parameters (e.g., bad background URL)
**Fix**: Validate image URLs are accessible and properly formatted

### Garbled Text

**Cause**: Improper character encoding
**Fix**: Use underscores for spaces, double underscores for literal underscores

## Template Search

Find templates by keyword:

```python
import urllib.request
import json

# Fetch all templates
req = urllib.request.Request('https://api.memegen.link/templates/')
req.add_header('User-Agent', 'Mozilla/5.0')
with urllib.request.urlopen(req) as response:
    templates = json.loads(response.read().decode())

# Search by keyword
search_term = "cat"
matches = [
    t for t in templates 
    if search_term.lower() in t['name'].lower() 
    or any(search_term.lower() in kw.lower() for kw in t.get('keywords', []))
]

for t in matches:
    print(f"{t['id']}: {t['name']} ({t['lines']} lines)")
```

## Output Format Detection

Check file type by magic bytes:

```python
def detect_image_format(filepath):
    """Detect image format from magic bytes."""
    with open(filepath, 'rb') as f:
        header = f.read(12)
        
        if header[:3] == b'\xff\xd8\xff':
            return 'JPEG'
        elif header[:4] == b'RIFF' and header[8:12] == b'WEBP':
            return 'WebP'
        elif header[:8] == b'\x89PNG\r\n\x1a\n':
            return 'PNG'
        elif header[:6] == b'GIF89a' or header[:6] == b'GIF87a':
            return 'GIF'
        else:
            return 'Unknown'
```

## Integration Tips

1. **Cache templates list** — fetch once per session, not per meme
2. **Preview before bulk generation** — test one meme to verify text encoding
3. **Error handling** — check HTTP status codes and validate responses
4. **File naming** — use descriptive names with template ID and timestamp
5. **Cleanup** — remove temporary files after delivery

## Resources

- **Main site**: https://memegen.link/
- **API guide**: https://memegen.link/guide/
- **Interactive docs**: https://api.memegen.link/docs/
- **Clients list**: https://memegen.link/clients/
- **Sponsorship**: https://memegen.link/ (for API keys)

## Attribution

Memegen.link is a free and open-source service. Template images and formats belong to their respective creators and sources (linked in template metadata).
