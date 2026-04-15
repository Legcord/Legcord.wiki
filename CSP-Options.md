## `csp` Setting

Controls how **Content Security Policy (CSP)** is handled in Legcord. CSP affects what external content Legcord can load, such as themes, plugins, embedded media, and custom modifications.

This setting is mainly useful for advanced users who use custom CSS, third-party plugins, or external resources.

### Available Options

#### `vanilla`

Uses Discord’s original CSP policy without modification.

**Best for:** Users who want the most official and safest experience.

**What it means for you:**

* Uses the same restrictions as regular Discord in browser/official client.
* Most custom themes, plugins, or external assets may not work.
* Recommended if you do not use client mod functionality of Legcord.

**Choose this if:**

* You only use stock Discord features.
* You don't use client mods, or themes.

#### `strict`

Uses Legcord’s custom restrictive CSP policy.

**Best for:** Users who want customization while keeping tighter security controls.

**What it means for you:**

* Allows Discord resources and selected reputable domains (such as GitHub-hosted themes/plugins).
* Blocks many unknown or unsafe external sources.
* Supports common Legcord customization features better than `vanilla`.
* Safer than `none`, but more flexible than Discord’s default CSP.
* Can break many themes and plugins that are hosted on custom domains

**Choose this if:**

* You use themes/plugins from trusted sources.
* You want a balance between security and customization.

#### `none`

Disables CSP restrictions entirely. As of v1.2.3, this is still default but we're slowly migrating to defaulting to the `strict` option.

**Best for:** Power users who need maximum compatibility.

**What it means for you:**

* Allows loading content from virtually any source.
* Maximum compatibility for custom CSS, plugins, and third-party modifications.
* Least secure option.
* Malicious or unsafe external content has fewer restrictions.

**Choose this if:**

* You know exactly what you are installing.
* You need themes/plugins that fail under other modes.

**Warning:** Only use this mode if you trust your modifications and sources.

## Recommended Setting

For most users:

* **Vanilla / untouched / security oriented setups:** `vanilla`
* **Themes / plugins from reputable domains:** `strict`
* **Heavy customization / advanced modding:** `none`

## Quick Summary

| Option    | Security    | Compatibility | Recommended For |
| --------- | ----------- | ------------- | --------------- |
| `vanilla` | High        | Low-Medium    | Security focused users    |
| `strict`  | Medium-High | Medium-High   | Most normal users    |
| `none`    | Low         | Maximum       | Advanced users  |
