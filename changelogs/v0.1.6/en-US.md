**English** | [简体中文](https://github.com/RengarLee/sf6s/blob/main/changelogs/v0.1.6/zh-CN.md)

---

# SF6S Changelog - v0.1.6

## Added

- **Fixed `#number` Ordering & Numbered Move Lookups**: Classic and Modern full move lists now include a fixed `#` column ordered deterministically by canonical category and action ID, sharing the same `#1..#N` numbering across both control modes. Look up single moves or comparisons directly by `#number` without conflicting with numeric notations like `44`, `66`, or `360`.
  - Single move: `move Ken #1`, `moveKen#1`
  - Compare: `move compare Ryu #1 #10`

## Improved

- **Complete Chinese Command & Condition Localization**: Localized 70+ character-specific command conditions (holds, mashes, stocks, release timings, and `-` auto-triggers) across all characters, localized the Chinese table footer to `版本`, and updated command guides and help menus with `#number` examples.
- **Official Modern Icons & Stacked Dual Inputs**: Modern attack buttons now render the official icons directly without overlaid text, and moves supporting both one-button `SP` shortcuts and manual motion inputs now stack cleanly onto two lines (`SP` on top, manual motion below).
- **Cleaner Move List Frame Advantage Display**: Unified knockdown hit outcomes to a single label (`倒地` / `Knockdown`), stacked differing stand/crouch block values on separate lines without a middot separator, simplified Chinese aerial landing ceilings to `落地最高+N`, and compacted 3+ slash-enumerated frame advantages into ranges (such as `-2 ~ +3`).
- **Consistent Character Basics Precision**: Standardized distance and speed metrics on character basics cards to four decimal places for cleaner cross-character comparison.

## Fixed

- **Command Markup Parser Fixes**: Fixed Modern-mode word-boundary bugs that broke English phrases into button icons (such as Marisa's SA1 counter, Kimberly's `6Hold`, and C.Viper's `Throw`), added the Classic neutral `N` icon, and fixed nested parentheses, parenthesized button groups, and spaced holds (`LK Hold`).
