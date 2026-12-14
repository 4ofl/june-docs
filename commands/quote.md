---
title: "/quote Command Reference"
description: "Turn text into a quote card with your avatar. · Access: Whitelisted User · Provider: Local image processing"
ogImage: "/og/cmd-quote.png"
---

<div class="command-page-header">
  <div style="font-size: 0.82rem; color: var(--vp-c-text-3); margin-bottom: 1.2rem; font-family: var(--vp-font-family-mono);">
    <a href="/commands/" style="color: var(--vp-c-text-2);">Commands</a> / <a href="/commands/general" style="color: var(--vp-c-text-2);">General Utilities</a> / <span style="color: var(--vp-c-brand-1);">/quote</span>
  </div>
</div>

## `/quote`

> Turn text into a quote card with your avatar.

| Attribute | Details |
| :--- | :--- |
| **Access Tier** | Whitelisted User |
| **Provider** | Local image processing |
| **Data Stored** | Ephemeral |

To quote an existing message, right-click it and select **Apps → Make a Quote**. June returns a private PNG with the message text, author name, and avatar. Standard emoji use [Twemoji artwork from Discord](https://github.com/discord/twemoji) (Twitter, Inc. and contributors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Custom Discord emoji render inline. Animated custom emoji use a still frame. The **Original message** button opens the source. Use `/quote` for custom text with your own name and avatar. Slash-command styles are `mono`, `color`, and `light`. Both previews have a **Customize** button. Choose **Layout**, **Font**, **Colors**, **Avatar**, or **Attribution**, then tap a labeled option. The current choice is highlighted and edits update the card in place. **Custom colors** opens a form for named or hex colors. **Back** returns to the settings list, **Reset all** restores the original style, and **Done** closes the controls. Customize controls expire after five minutes. The source link stays available. The renderer is adapted from the [MIT-licensed Make It a Quote source](https://github.com/OpenMiQ/makeitaquote).

### Options

| Option | Description | Type | Required |
| :--- | :--- | :--- | :--- |
| `text` | Text to put on the card. | String | Yes |
| `style` | Card style. Defaults to monochrome.<br><em>Allowed values:</em> `mono`, `color`, `light` | String | No |

### Examples

```text
/quote text:"This looks better in black and white."
/quote text:"Hello, world." style:color
```

---



<div class="command-page-footer" style="margin-top: 2rem; padding-top: 1rem; border-top: 1px solid var(--vp-c-divider);">
  <a href="/commands/general#quote" style="font-family: var(--vp-font-family-mono); font-size: 0.85rem; color: var(--vp-c-brand-1);">← Return to General Utilities Reference</a>
</div>
