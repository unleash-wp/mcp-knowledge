---
slug: text-indent-block-support
title: "Text indent: supports.typography.textIndent and theme.json settings"
type: change
status: released
topic: create-blocks
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/15/new-block-support-text-indent-textindent/"
summary: "WordPress 7.0 adds a textIndent typography support; the Paragraph block uses it, and settings.typography.textIndent in theme.json enables the control and chooses between indenting only following paragraphs or all."
fix: "Set supports.typography.textIndent to true in block.json to opt in; use settings.typography.textIndent in theme.json with true, subsequent or all."
aliases: ["textIndent", "text-indent block support", "line indent", "indent paragraphs", "typography.textIndent", "indent all paragraphs", "first line indent"]
updated: 2026-12-20
---

## Why

Text indent was a long-standing request that needed custom CSS. In 7.0 a block opts in with `supports.typography.textIndent` and gets a Line Indent control in the Typography panel. The value is stored in `style.typography.textIndent`, like other typography supports such as `letterSpacing`.

For `core/paragraph` a theme.json setting decides the selector. With `"subsequent"` (the default) only a paragraph that follows another paragraph is indented, using `.wp-block-paragraph + .wp-block-paragraph`, which is the usual convention for left-to-right text. With `"all"` every paragraph is indented, as is common in some right-to-left traditions. In Global Styles the choice is the Indent all paragraphs toggle. The switch applies to the core paragraph only; a third-party block gets `text-indent` on its own selector. A default size goes in `styles.blocks.core/paragraph.typography.textIndent`, for example `1.5em`.

Nothing changes for blocks that do not declare the support.

## Right

```json
{
	"supports": {
		"typography": {
			"textIndent": true
		}
	}
}
```

## Test

Add the block with this support on 7.0 and open the Typography panel: a Line Indent control appears and the saved style holds `textIndent`. In theme.json set `settings.typography.textIndent` to `all` and check that the first paragraph of a sequence is indented too.

## Applies to

Block authors and themes on WordPress 7.0 and later.
