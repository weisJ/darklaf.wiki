# Tooltip API

The [`ToolTipContext`](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tooltip/ToolTipContext.html)
class provides functionality to control tooltip position.
This way tooltips with an anchored balloon like appearance are possible.

Darklaf provides a default context for any component that specifies its `ToolTipConstants.KEY_STYLE` value
as `ToolTipConstants.STYLE_BALOON` (see [Properties/JToolTip](https://github.com/weisJ/darklaf/wiki/Properties#jtooltip)).

The default context will align the tooltip centered to the bottom edge of the component respecting the border insets. If the tooltip doesn't fit inside the current frame the position is based on whether it can be fit inside the current screen.

You can use a custom context by providing it through `ToolTipConstants.KEY_CONTEXT` property in combination with `ToolTipConstants.KEY_STYLE = ToolTipConstants.STYLE_BALOON`.

By default, buttons specify the `ToolTipConstants.STYLE_BALOON` style.

### Examples
In the following pictures the alignment values appear as they would on a compass with `Alignment.CENTER` in the middle.
In all examples `setIgnoreBorder(false)` is used unless stated otherwise.

All values of `setAlignment(alignment)` except `Alignment.CENTER`:

- `setAlignInside(false)` 
  ![Alignments](https://github.com/weisJ/darklaf/wiki/tooltip.png)

- `setAlignInside(true)`
  ![Alignments Inside](https://github.com/weisJ/darklaf/wiki/tooltip_inside.png)

If `setAlignment(Alignment.CENTER)` is used one also needs to specify `setCenterAlignment(alignment)`.
Here `setAlignInside(boolean)` and `setIgnoreBorder(boolean)` have no effect on the result.

![Alignment Center](https://github.com/weisJ/darklaf/wiki/tooltip_center.png)

When using `setIgnoreBorder(true)` the border insets will be subtracted when calculating the position.
For example this is the result when using ``setAlignment(Alignment.NORTH)` in combination with `setIgnoreBorder(true)`:

![Ignore Border North](https://github.com/weisJ/darklaf/wiki/tooltip_ignore_border_north.png)

See: [`ToolTipContext`](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tooltip/ToolTipContext.html), [ToolTipDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/ui/toolTip/ToolTipDemo.java)