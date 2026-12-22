---
title: "/minecraft skinart Command Reference"
description: "Turn an image into a NameMC skin-art banner. · Access: Whitelisted User · Provider: Internal Engine"
ogImage: "/og/cmd-minecraft.png"
---

<div class="command-page-header">
  <div style="font-size: 0.82rem; color: var(--vp-c-text-3); margin-bottom: 1.2rem; font-family: var(--vp-font-family-mono);">
    <a href="/commands/" style="color: var(--vp-c-text-2);">Commands</a> / <a href="/commands/web" style="color: var(--vp-c-text-2);">Web & Media</a> / <span style="color: var(--vp-c-brand-1);">/minecraft skinart</span>
  </div>
</div>

## `/minecraft skinart`

> Turn an image into a NameMC skin-art banner.

| Attribute | Details |
| :--- | :--- |
| **Access Tier** | Whitelisted User |
| **Provider** | Local image processing |
| **Data Stored** | Ephemeral |

### Options

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to turn into a banner. | Attachment | Yes |
| `fit` | Crop to fill the banner or keep the full image with padding.<br><em>Allowed values:</em> `crop`, `contain` | String | No |
| `resample` | Smooth resizing for photos or nearest-neighbor for pixel art.<br><em>Allowed values:</em> `smooth`, `pixel-art` | String | No |
| `keep_current_skin` | Reserve the top-left slot for your current skin. | Boolean | No |

### Examples

```text
/minecraft skinart image:<attachment>
/minecraft skinart image:<attachment> fit:contain resample:pixel-art keep_current_skin:true
```

---



<div class="command-page-footer" style="margin-top: 2rem; padding-top: 1rem; border-top: 1px solid var(--vp-c-divider);">
  <a href="/commands/minecraft#minecraft-skinart" style="font-family: var(--vp-font-family-mono); font-size: 0.85rem; color: var(--vp-c-brand-1);">← Return to Web & Media Reference</a>
</div>
