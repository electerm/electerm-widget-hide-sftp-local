# Hide SFTP Local Pane

English | [中文](README_CN.md) · [Electerm documentation](https://docs.electerm.org)

Hide the local half of the SFTP panel; the remote half takes the full width.

One of the CSS patches from the electerm wiki page
[Custom CSS examples](https://github.com/electerm/electerm/wiki/Custom-CSS-examples),
packaged as a widget.

| | |
| --- | --- |
| Shape | instance widget, one switch |
| Needs | An electerm build with client CSS asset support |
| Applies | `style.css`, applied by electerm itself |
| Unit tests | `npm test` — no dependencies, no install |

## Install

**Settings → Widgets → Import**, then paste:

```text
electerm/electerm-widget-hide-sftp-local
```

Or **Import folder** against a local clone.

## Use

Electerm applies the style on install. Leave *Apply on launch* enabled to restore it on subsequent launches. To remove the style, press **Stop** in *Running instances*.

## What it changes

Hides `.sftp-local-section` and stretches `.sftp-remote-section` across the panel.

`style.css`, in full:

```css
/* Hide the local section */
.sftp-local-section {
  display: none !important;
}

/* Expand the remote section to full width */
.sftp-remote-section {
  width: 100% !important;
  left: 0 !important;
}

/* Ensure the parent container adjusts */
.sftp-wrap {
  display: block;
}
```

## How it works

The manifest lists `style.css` in `electerm.assets.css`. Electerm loads it in each window while the widget runs and removes it on **Stop**.

## Notes

- **Standalone, not the built-in setting.** electerm also has **Settings → Common
  → Custom CSS**, applied by the app into `<style id="custom-css">` and synced
  across devices. This widget does not read or write it. Both can be active; the
  setting's sheet is last in the document, so a rule in both places is won by the
  setting. Keep a rule in one place.
- **It applies to the whole window**, settings panel included — a rule that hides
  the panel you would use to undo it hides itself. Recovery: quit electerm and
  delete `<data dir>/widgets/hide-sftp-local/`; the auto-run entry then has nothing to
  start.
- Do not combine with **Swap SFTP Panes** — that one needs both panes visible.

## License

MIT
