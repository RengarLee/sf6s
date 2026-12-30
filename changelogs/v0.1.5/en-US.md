**English** | [简体中文](https://github.com/RengarLee/sf6s/blob/main/changelogs/v0.1.5/zh-CN.md)

---

# SF6S Changelog - v0.1.5

## Added

- **Move Comparison GIFs**: Compare two moves in a single synchronized GIF aligned to the ground anchor and frame 11 input at 1/8 speed (including full-length long moves). Overlay mode is used by default; add `stacked` to split the view vertically with separate move names and timelines.
  - Overlay: `move compare Ryu 5LP 2MK`, `move compare Ryu 5LP vs Zangief 5LP`
  - Stacked: `move compare Ryu 5LP vs Zangief 5LP stacked`
- **Character Basics Cards**: Use `move Ryu` or `move Ryu basics` to view a single WebP card with fastest normal, health, normal throw startup and range (including secondary throw tiers), walk/dash/jump distances, Drive Rush distances, empty-jump frame breakdown and height curve, and earliest action frames after empty jumps or whiffed jump normals.
- **Classic & Modern Full Move Lists**: Use `move Ken classic` or `move Ken modern` to view a character's complete Classic or Modern move list in one image, including Modern command icon rendering.
- **Published v2 Move Data, Attack Reach & Move GIFs**: Automatically enables published v2 move data for characters released in the cloud catalog. Single-move cards now display attack reach in the top-right header, show the move's update timestamp in the footer, and automatically follow up with the matching watermarked move GIF.
- **My Feedback & In-Group Developer Replies**: Use `my-feedback` to view your last 10 feedback submissions and developer replies in the current group. When a developer replies, the bot mentions you in the original group with a quoted excerpt, submission timestamp (Beijing time), feedback ID, and the reply.

## Improved

- **Compact No-Space Inputs & Strength Suggestions**: Chinese move, basics, and comparison queries now work without spaces (such as `招式隆5LP`, `招式肯加帧`, and `对比隆5mk2mk上下`). When a partial move family name without strength cannot be matched, suggestions now expand across L / M / H / OD variants.
- **Instant Move Data & GIF Updates**: Newly published moves and updated GIFs take effect on the very next move query or comparison without waiting for background polling or a bot restart.
- **Updated QQ Group Command Panel & Help Menu**: Added `招式对比` and `我的反馈` to the QQ official group command panel (moving `喜报` and `悲报` out to fit the 20-item limit while keeping both commands usable and documented in the help menu), and updated help menus with basics and full move list examples.
- **Move Card Typography**: Unified font sizes and line wrapping across Damage, Properties, Cancel, and Reach metrics on single-move cards to prevent clipping or overlap on long cancel routes.

## Fixed

- **Large Move GIF Delivery on QQ**: Fixed stack overflow failures when uploading large GIFs (such as Super Art animations) on QQ by streaming cached local files directly.
- **Spaced Character Aliases**: Fixed recognition of character aliases containing spaces in move and character basics commands.
- **English Command Language Handling**: Fixed English move list commands (such as `move Ryu modern`) and `feedback` replying in Chinese inside Chinese chats.
