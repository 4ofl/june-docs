---
title: "/minecraft Command Reference"
description: "Look up Minecraft players, skins, and servers. · Access: All Users · Provider: Mojang, mcsrvstat.us, and local image processing"
ogImage: "/og/cmd-minecraft.png"
---

<div class="command-page-header">
  <div style="font-size: 0.82rem; color: var(--vp-c-text-3); margin-bottom: 1.2rem; font-family: var(--vp-font-family-mono);">
    <a href="/commands/" style="color: var(--vp-c-text-2);">Commands</a> / <a href="/commands/web" style="color: var(--vp-c-text-2);">Web & Media</a> / <span style="color: var(--vp-c-brand-1);">/minecraft</span>
  </div>
</div>

## `/minecraft`

> Look up Minecraft players, skins, and servers.

| Attribute | Details |
| :--- | :--- |
| **Access Tier** | All Users |
| **Provider** | Mojang, mcsrvstat.us, and local image processing |
| **Data Stored** | Ephemeral |

Player and skin get fetch the latest skin reported by Mojang on each request. Skin preview renders uploaded PNGs locally and defaults to classic arms.

### Subcommands

#### `/minecraft player`

Show a Java player profile and angled 3D skin preview.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `username` | Java username. | String | Yes |
| `ephemeral` | Hide this response. | Boolean | No |

#### `/minecraft server`

Check a public Minecraft server.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `ip` | Hostname and optional port. | String | Yes |
| `ephemeral` | Hide this response. | Boolean | No |

#### `/minecraft skin get`

Get the original Java skin PNG and its Mojang texture link.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `username` | Java username. | String | Yes |
| `ephemeral` | Hide this response. | Boolean | No |

#### `/minecraft skin preview`

Render an uploaded Minecraft skin as a 3D full-body PNG.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `skin` | A 64 by 64 or 64 by 32 skin PNG. | Attachment | Yes |
| `model` | Arm model. Defaults to classic.<br><em>Allowed values:</em> `classic`, `slim` | String | No |
| `ephemeral` | Hide this response. | Boolean | No |

#### `/minecraft skinart`

Turn an image into a NameMC skin-art banner.

**Options:**

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `image` | Image to turn into a banner. | Attachment | Yes |
| `fit` | Crop to fill the banner or keep the full image with padding.<br><em>Allowed values:</em> `crop`, `contain` | String | No |
| `resample` | Smooth resizing for photos or nearest-neighbor for pixel art.<br><em>Allowed values:</em> `smooth`, `pixel-art` | String | No |
| `keep_current_skin` | Reserve the top-left slot for your current skin. | Boolean | No |

### Examples

```text
/minecraft player username:"Notch"
/minecraft skin get username:"Notch"
/minecraft skin preview skin:<attachment> model:slim
/minecraft server ip:"mc.hypixel.net"
/minecraft skinart image:<attachment> resample:pixel-art
```

---



<div class="command-page-footer" style="margin-top: 2rem; padding-top: 1rem; border-top: 1px solid var(--vp-c-divider);">
  <a href="/commands/web#minecraft" style="font-family: var(--vp-font-family-mono); font-size: 0.85rem; color: var(--vp-c-brand-1);">← Return to Web & Media Reference</a>
</div>
