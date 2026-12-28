# Archico — Custom Animated Pet for Codex / ChatGPT Work Mode

A cheerful golden-tan dog with floppy ears, a curled tail, cream markings, and a bright turquoise-and-gold harness.

- **Ready-to-import v2 sprite sheet:** [`archico-v2.png`](./archico-v2.png) (`1536×2288` RGBA PNG, 8×11 grid, `192×208` cells, `sprite_version_number: 2`, validated with zero errors)

---

## Live Animation Previews

<table>
  <tr>
    <td align="center"><img src="./previews/idle.gif" width="160" alt="idle" /><br /><strong>Idle</strong> (row 0)</td>
    <td align="center"><img src="./previews/running.gif" width="160" alt="working" /><br /><strong>Working</strong> (row 7)</td>
    <td align="center"><img src="./previews/review.gif" width="160" alt="review" /><br /><strong>Review</strong> (row 8)</td>
    <td align="center"><img src="./previews/waiting.gif" width="160" alt="waiting" /><br /><strong>Waiting</strong> (row 6)</td>
  </tr>
  <tr>
    <td align="center"><img src="./previews/running-right.gif" width="160" alt="running-right" /><br /><strong>Run Right</strong> (row 1)</td>
    <td align="center"><img src="./previews/running-left.gif" width="160" alt="running-left" /><br /><strong>Run Left</strong> (row 2)</td>
    <td align="center"><img src="./previews/jumping.gif" width="160" alt="jumping" /><br /><strong>Jumping</strong> (row 4)</td>
    <td align="center"><img src="./previews/waving.gif" width="160" alt="waving" /><br /><strong>Waving</strong> (row 3)</td>
  </tr>
  <tr>
    <td align="center"><img src="./previews/failed.gif" width="160" alt="failed" /><br /><strong>Failed</strong> (row 5)</td>
    <td align="center"><img src="./previews/look-loop.gif" width="160" alt="look-loop" /><br /><strong>16-Direction Look</strong> (rows 9–10)</td>
    <td align="center" colspan="2"><img src="./previews/idle-jump-idle.gif" width="160" alt="idle-jump-idle" /><br /><strong>Idle → Jump → Idle</strong></td>
  </tr>
</table>

---

## How to Use Archico in Codex / ChatGPT Work Mode

1. Download [`archico-v2.png`](./archico-v2.png) (raw file: `https://raw.githubusercontent.com/gavinlouuu-kpt/archico-pet/main/archico-v2.png`).
2. In Codex (with the **Pets** / `work-pets` plugin enabled), ask Codex:

   ```text
   Create a custom pet named "Archico" with description "A cheerful golden-tan dog with floppy ears, a curled tail, cream markings, and a bright turquoise-and-gold harness." using /path/to/archico-v2.png (already validated v2 1536x2288 sprite sheet), and select it as my active pet.
   ```

   *(If you already have an Archico pet and want to upgrade it in place, ask Codex to update your existing pet with `/path/to/archico-v2.png` instead.)*

---

## WhatsApp / Chat Animated Stickers (`512×512` Transparent)

All 10 Archico actions are packaged as `512×512` transparent stickers (crisp 2× pixel-art scale, clean edges on both light & dark chat wallpapers) in two ready-to-use formats:

- **Transparent GIFs (`stickers/gif/`):** Drag and drop into WhatsApp Desktop/Web, Slack, Discord, Telegram, or mobile sticker apps.
- **Native WhatsApp Animated WebP (`stickers/webp/`):** Exact WhatsApp animated sticker spec (`512×512`, lossless RGBA WebP, all `< 500 KB`) for direct import into WhatsApp sticker packs (e.g., Sticker Maker / Sticker.ly).

| Sticker | Transparent GIF (`512×512`) | WhatsApp WebP (`512×512`, < 500 KB) |
| --- | --- | --- |
| **Waving** (*Hi!*) | [`archico-waving.gif`](./stickers/gif/archico-waving.gif) | [`archico-waving.webp`](./stickers/webp/archico-waving.webp) |
| **Working** (*Laptop*) | [`archico-working.gif`](./stickers/gif/archico-working.gif) | [`archico-working.webp`](./stickers/webp/archico-working.webp) |
| **Review** (*Magnifying glass*) | [`archico-review.gif`](./stickers/gif/archico-review.gif) | [`archico-review.webp`](./stickers/webp/archico-review.webp) |
| **Waiting** (*Gold bell*) | [`archico-waiting.gif`](./stickers/gif/archico-waiting.gif) | [`archico-waiting.webp`](./stickers/webp/archico-waiting.webp) |
| **Jumping** (*Yay!*) | [`archico-jumping.gif`](./stickers/gif/archico-jumping.gif) | [`archico-jumping.webp`](./stickers/webp/archico-jumping.webp) |
| **Failed** (*Oops*) | [`archico-failed.gif`](./stickers/gif/archico-failed.gif) | [`archico-failed.webp`](./stickers/webp/archico-failed.webp) |
| **Idle** | [`archico-idle.gif`](./stickers/gif/archico-idle.gif) | [`archico-idle.webp`](./stickers/webp/archico-idle.webp) |
| **Run Right** (*On my way!*) | [`archico-run-right.gif`](./stickers/gif/archico-run-right.gif) | [`archico-run-right.webp`](./stickers/webp/archico-run-right.webp) |
| **Run Left** | [`archico-run-left.gif`](./stickers/gif/archico-run-left.gif) | [`archico-run-left.webp`](./stickers/webp/archico-run-left.webp) |
| **Look Around** (*360°*) | [`archico-look.gif`](./stickers/gif/archico-look.gif) | [`archico-look.webp`](./stickers/webp/archico-look.webp) |

---

## Sprite Sheet Spec (`v2`)

| Row | State | Frames | Notes |
| ---: | --- | ---: | --- |
| 0 | `idle` | 6 + neutral (col 6) | Calm breathing & blinking loop |
| 1 | `running-right` | 8 | Cyclic gallop facing right |
| 2 | `running-left` | 8 | Mirrored frame-by-frame in place |
| 3 | `waving` | 4 | Friendly paw wave |
| 4 | `jumping` | 5 | Crouch → takeoff → peak → descent → landing |
| 5 | `failed` | 8 | Worried standing → slump → sad seated sigh |
| 6 | `waiting` | 6 | Seated beside a small gold desk bell |
| 7 | `running` | 6 | Active work typing on a compact silver laptop |
| 8 | `review` | 6 | Standing inspection with a gold magnifying glass |
| 9 | `look 000–157.5` | 8 | Clockwise gaze sweep (`000°` up → `157.5°` down-right) |
| 10 | `look 180–337.5` | 8 | Clockwise gaze sweep (`180°` down → `337.5°` up-left) |

---

## Full Contact & Direction QA Sheets

<details>
<summary>View full 11-row contact sheet (<code>sheets/contact-sheet.png</code>)</summary>

![Archico v2 Contact Sheet](./sheets/contact-sheet.png)

</details>

<details>
<summary>View 16-direction look QA sheet (<code>sheets/direction-qa.png</code>)</summary>

![Archico v2 16-Direction QA Sheet](./sheets/direction-qa.png)

</details>
