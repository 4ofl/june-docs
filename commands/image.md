---
title: "/image Command Reference"
description: "Convert, edit, and animate images. · Access: Whitelisted User · Provider: Local image processing"
ogImage: "/og/cmd-image.png"
---

<div class="command-page-header">
  <div style="font-size: 0.82rem; color: var(--vp-c-text-3); margin-bottom: 1.2rem; font-family: var(--vp-font-family-mono);">
    <a href="/commands/" style="color: var(--vp-c-text-2);">Commands</a> / <a href="/commands/general" style="color: var(--vp-c-text-2);">General Utilities</a> / <span style="color: var(--vp-c-brand-1);">/image</span>
  </div>
</div>

## `/image`

> Convert, edit, and animate images.

| Attribute | Details |
| :--- | :--- |
| **Access Tier** | Whitelisted User |
| **Provider** | Local image processing |
| **Data Stored** | Ephemeral |

### Input and output formats

**Input:** JPEG/JPG, PNG, WebP, AVIF, TIFF, GIF, SVG, BMP, ICO, TGA, HEIC/HEIF (primary HEVC photo), and PSD files with an 8-bit saved composite. SVG is rasterized. ICO imports its largest embedded icon.

**Standard outputs:** PNG, JPEG / JPG, WebP, AVIF, GIF, TIFF / TIF, BMP, ICO, TGA. Still edits use the source format when available, otherwise PNG. Collage defaults to PNG; compress defaults to WebP when its input format cannot be compressed.

| Subcommand | Input | Output |
| :--- | :--- | :--- |
| `/image convert` | Any supported input; optional frame or page selection | Standard outputs |
| `/image resize` | Any supported input | Standard outputs |
| `/image compress` | Any supported input; preserves GIF/WebP animation when the selected output is animated | JPEG / JPG, PNG, WebP, AVIF, GIF, TIFF / TIF |
| `/image crop` | Any supported input | Standard outputs |
| `/image trim` | Any supported input | Standard outputs |
| `/image rotate` | Any supported input | Standard outputs |
| `/image flip` | Any supported input | Standard outputs |
| `/image blur` | Any supported input | Standard outputs |
| `/image sharpen` | Any supported input | Standard outputs |
| `/image pixelate` | Any supported input | Standard outputs |
| `/image filter` | Any supported input | Standard outputs |
| `/image caption` | Any supported input | Standard outputs |
| `/image meme` | Any supported input | Standard outputs |
| `/image border` | Any supported input | Standard outputs |
| `/image collage` | Two to four supported images; first frame of each | Standard outputs (still image) |
| `/image gif` | One to four supported images; keeps GIF/WebP frames for a single attachment | GIF |
| `/image bounce` | Any supported input; first frame | Animated GIF |
| `/image spin` | Any supported input; first frame | Animated GIF |
| `/image deepfry` | Any supported input | Standard outputs |
| `/image explode` | Any supported input | Standard outputs |
| `/image implode` | Any supported input | Standard outputs |

Edits keep GIF and WebP frames when the output supports animation. Other outputs use a still frame. Use `convert frame:` to select a different source frame or TIFF page. A single still sent to `gif` produces a one-frame GIF.

Use format, preset, aspect-ratio, and color autocomplete to discover the available options. Uploads are limited to 15 MiB across the request, 4,096 pixels per side, 12 million pixels per processed image or animation, and 48 source frames. Results respect the available Discord attachment limit up to 25 MiB.


### Subcommands

#### `/image convert`

Convert an image to another format.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `to` | Output file format. *(Autocomplete supported)* | String | Yes |
| `quality` | Encoding quality for lossy formats (1–100). | Integer | No |
| `background` | Background color for padding or transparent pixels. *(Autocomplete supported)* | String | No |
| `icon_size` | Width and height for ICO output (max 256). | Integer | No |
| `frame` | Frame or page to convert, starting at 1. | Integer | No |

#### `/image resize`

Resize an image by width, height, or both.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `width` | Output width in pixels. | Integer | No |
| `height` | Output height in pixels. | Integer | No |
| `fit` | How the image fits when both dimensions are given.<br><em>Allowed values:</em> `inside`, `contain`, `cover`, `fill` | String | No |
| `resample` | Smooth resizing or nearest-neighbor for pixel art.<br><em>Allowed values:</em> `smooth`, `pixel-art` | String | No |
| `upscale` | Allow enlarging small images (defaults to true). | Boolean | No |
| `background` | Background color for padding or transparent pixels. *(Autocomplete supported)* | String | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image compress`

Reduce an image’s file size.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `target_kb` | Optional maximum output size in KiB. | Integer | No |
| `quality` | Encoding quality for lossy formats (1–100). | Integer | No |
| `allow_resize` | Allow smaller dimensions if encoding alone cannot reach the target. | Boolean | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image crop`

Crop by a preset aspect ratio or a pixel rectangle.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `aspect` | Preset aspect ratio, such as 16:9. *(Autocomplete supported)* | String | No |
| `anchor` | Where to align an aspect-ratio crop.<br><em>Allowed values:</em> `center`, `top`, `bottom`, `left`, `right` | String | No |
| `x` | Rectangle start from the left, in pixels. | Integer | No |
| `y` | Rectangle start from the top, in pixels. | Integer | No |
| `width` | Output width in pixels. | Integer | No |
| `height` | Output height in pixels. | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image trim`

Remove a border of matching pixels.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `tolerance` | Color difference allowed for trimmed pixels (0–255). | Integer | No |
| `background` | Background color for padding or transparent pixels. *(Autocomplete supported)* | String | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image rotate`

Rotate an image by an angle.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `degrees` | Clockwise rotation in degrees. | Number | Yes |
| `background` | Canvas background color. Defaults to transparent. *(Autocomplete supported)* | String | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image flip`

Mirror an image horizontally or vertically.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `axis` | Direction to mirror (defaults to horizontal).<br><em>Allowed values:</em> `horizontal`, `vertical` | String | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image blur`

Blur an image.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `strength` | Effect strength (1–100). | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image sharpen`

Sharpen image detail.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `strength` | Effect strength (1–100). | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image pixelate`

Turn the image into visible blocks of color.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `block_size` | Pixel block size (defaults to 12). | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image filter`

Apply a color preset.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `preset` | Color effect, such as sepia or invert. *(Autocomplete supported)* | String | Yes |
| `strength` | Effect strength (1–100). | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image caption`

Add a caption bar above or below the image.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `text` | Caption text. | String | Yes |
| `position` | Caption placement (defaults to bottom).<br><em>Allowed values:</em> `top`, `bottom` | String | No |
| `text_color` | Text color. Defaults to white. *(Autocomplete supported)* | String | No |
| `text_size` | Text size in pixels. Defaults to a size based on the image. | Integer | No |
| `background` | Background color for padding or transparent pixels. *(Autocomplete supported)* | String | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image meme`

Put outlined meme text on your image.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `top` | Top text. | String | No |
| `bottom` | Bottom text. | String | No |
| `text_color` | Text color. Defaults to white. *(Autocomplete supported)* | String | No |
| `outline_color` | Text outline color. Defaults to black. *(Autocomplete supported)* | String | No |
| `text_size` | Text size in pixels. Defaults to a size based on the image. | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image border`

Add a solid border around the image.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `size` | Border width in pixels (defaults to 12). | Integer | No |
| `color` | Border color. Defaults to white. *(Autocomplete supported)* | String | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image collage`

Combine up to four images into a still collage.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `image_2` | Second image. | Attachment | Yes |
| `image_3` | Optional third image. | Attachment | No |
| `image_4` | Optional fourth image. | Attachment | No |
| `layout` | Arrange images in a grid, row, or column.<br><em>Allowed values:</em> `grid`, `row`, `column` | String | No |
| `fit` | Keep each photo in frame or crop it to fill.<br><em>Allowed values:</em> `contain`, `cover` | String | No |
| `cell_size` | Width and height of each cell in pixels. | Integer | No |
| `gap` | Space between images in pixels. | Integer | No |
| `background` | Background color for padding or transparent pixels. *(Autocomplete supported)* | String | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image gif`

Turn one image or a sequence of images into a GIF.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `image_2` | Optional second frame. | Attachment | No |
| `image_3` | Optional third image. | Attachment | No |
| `image_4` | Optional fourth image. | Attachment | No |
| `delay_ms` | Time each GIF frame stays on screen in milliseconds. | Integer | No |
| `loop` | GIF loop count. Use 0 to loop forever. | Integer | No |
| `width` | Maximum frame side in pixels (defaults to 480). | Integer | No |
| `background` | Canvas background color. Defaults to transparent. *(Autocomplete supported)* | String | No |

#### `/image bounce`

Animate a bouncing image as a GIF.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `height` | Travel distance as a percentage of the canvas (defaults to 30). | Integer | No |
| `direction` | Bounce up and down or side to side.<br><em>Allowed values:</em> `vertical`, `horizontal` | String | No |
| `speed` | Animation speed multiplier (defaults to 1). | Number | No |
| `size` | Width and height of the animation in pixels (defaults to 320). | Integer | No |
| `background` | Canvas background color. Defaults to transparent. *(Autocomplete supported)* | String | No |

#### `/image spin`

Animate a spinning image as a GIF.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `direction` | Spin direction (defaults to clockwise).<br><em>Allowed values:</em> `clockwise`, `counterclockwise` | String | No |
| `speed` | Animation speed multiplier (defaults to 1). | Number | No |
| `size` | Width and height of the animation in pixels (defaults to 320). | Integer | No |
| `background` | Canvas background color. Defaults to transparent. *(Autocomplete supported)* | String | No |

#### `/image deepfry`

Crush colors and add exaggerated compression artifacts.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `strength` | Effect strength (1–100). | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image explode`

Push the image outward in a radial distortion.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `strength` | Effect strength (1–100). | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

#### `/image implode`

Pinch the image inward in a radial distortion.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to process. | Attachment | Yes |
| `strength` | Effect strength (1–100). | Integer | No |
| `format` | Output format. Defaults to the source format where supported. *(Autocomplete supported)* | String | No |

### Examples

```text
/image convert image:<attachment> to:webp
/image resize image:<attachment> width:640 resample:pixel-art
/image compress image:<attachment> target_kb:500 allow_resize:true
/image spin image:<attachment> direction:counterclockwise
```

---



<div class="command-page-footer" style="margin-top: 2rem; padding-top: 1rem; border-top: 1px solid var(--vp-c-divider);">
  <a href="/commands/general#image" style="font-family: var(--vp-font-family-mono); font-size: 0.85rem; color: var(--vp-c-brand-1);">← Return to General Utilities Reference</a>
</div>
