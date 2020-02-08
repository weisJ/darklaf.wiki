This is a (currently incomplete) list of specific features of this LaF.

# Native window decorations
On windows the native window decorations are overwritten by a custom title bar, which still replicated the look of the native window buttons to blend into the operating system.

In contrast to simply setting
````frame.setUndeocorated(true)```` native window snapping, taskbar preview and other features which decorated frames profit from are still available.

![Aero snap on windows](https://raw.githubusercontent.com/weisJ/darklaf/master/img/expand.gif)

# Theming
![Darcula Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_darcula.png) | ![IntelliJ Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_intellij.png)
:-------------------------:|:-------------------------:
Darcula Theme | IntelliJ Theme

![Solarized Dark Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_solarized_dark.png) | ![Solarized Light Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_solarized_light.png)
:-------------------------:|:-------------------------:
Solarized Dark Theme | Solarized Light Theme

The LaF can be fully customized through property files. To change the colour scheme only one property file needs to be created in addition to the theme class.
See more under [Theming](https://github.com/weisJ/darklaf/wiki/Theming).

# Custom components
Some custom components that are available.

## TriStateCheckBox
A checkbox with an indeterminate state.

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/tristate.gif)

## OverlayScrollPane
ScrollPane that displays the scrollbars overlaid above the content.

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/overlayScrollPane.gif)

## JTabFrame
TabbedPane like frame around given content pane. Plain component popups and tabbed popups are available.
The tabs can be moved using DnD.

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/tabFrame.gif)

## NumberedTextComponent
Decorator component that adds line numbers and current line highlighting to your text component.

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/numberingPane.gif)

## 'ToolTip API'
Baloon tooltips with fully customizable tooltip position.
Using the ````ToolTipContext```` one has control over:
- at which `compass direction` the tooltip is displayed.
- whether the tooltip is aligned inside or outside the targeted component.
- whether the tooltip should use follow the mouse (i.e. is anchored to in the y-coordinate but uses the x-coordinate of mouse)

You can still get ordinary tooltips by setting ````ToolTipContext#setToolTipStyle````.

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/toolTip.gif)

## Border Factory
To be able to separate components using borders that look inline with the rest of the ui the ````DarkBorders```` class offers several factory methods.
- ````createLineBorder```` creates a top level line border (line width can be given but a width of 1 is recommended).
- ````createWidgetLineBorder```` creates a line border that matches the color of widgets like ````JSpinner```` or ````JTextField````.

# Interoperation between components and out of the box cell renderes
````JTextField````, ````JComboBox```` and ````JSpinner```` can be used in ````JTable and JTree````
without looking out of place. Also ````JTable and JTree```` support boolean rendering out of the box using the visuals of
````JCheckBox```` (more at the bottom under Alternative visuals/behaviour for components>Tree/Table).

# Alternative visuals/behaviour for components
Some components enjoy alternative visual styles or behaviour.
You can try out all combinations of modifiers in the demo classes.

## Button
| Propety                | Value type | 	Usage                                                                                                                                                                                                                                                                                                             |
|------------------------|:----------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JButton.square         |   boolean  | If possible makes the button square sized. If not declared otherwise (by a theme) it makes the arc size smaller.                                                                                                                                                                                                                                       |
| JButton.thin           |   boolean  | Smaller spacing between border and label.                                                                                                                                                                                                                                                                                                              |
| JButton.alternativeArc |   boolean  | Chooses the alternative arc size. This may result in a bigger or smaller arc size based on the other properties and how the theme specifies these values.                                                                                                                                                                                              |
| JButton.variant        |   String   | <ul> <li>onlyLabel: Only the label of the button is painted.</li> <li>shadow: Instead of the border a shadow is painted on mouse over   (rollover needs to be enabled).</li> <li>fullShadow: Same as 'shadow' but it uses the full rectangle of the button without curved corners.</li><li>Any other value will behave as if ````null```` is given.</li> </ul> |

## ToggleButton
| Propety                         | Value type | 	Usage                                                                                                              |
|---------------------------------|:----------:|--------------------------------------------------------------------------------------------------------------------|
| JToggleButton.variant           |   String   | <ul> <li>slider: A slider appearance.</li> <li>Any other value will behave as if ````null```` is given.</li> </ul> |
| JToggleButton.isTreeCellEditor  |   boolean  | Signals that the ToggleButton is used as a tree cell editor. Currently has no effect.                              |
| JToggleButton.isTableCellEditor |   boolean  | Signals that the ToggleButton is used as a table cell editor. Currently has no effect.                             |

![Slider variant of JToggleButton](https://raw.githubusercontent.com/weisJ/darklaf/master/img/sliderToggleButton.gif)

## CheckBox & RadioButton
| Propety                         | Value type | 	Usage                                                                                              |
|---------------------------------|:----------:|----------------------------------------------------------------------------------------------------|
| JToggleButton.isTreeCellEditor  |   boolean  | Signals that the ToggleButton is used as a tree cell editor. Adjusts insets to align accordingly.  |
| JToggleButton.isTableCellEditor |   boolean  | Signals that the ToggleButton is used as a table cell editor. Adjusts insets to align accordingly. |

## ComboBox
| Propety                     | Value type | 	Usage                                                                                                            |
|-----------------------------|:----------:|------------------------------------------------------------------------------------------------------------------|
| JComboBox.isTreeCellEditor  |   boolean  | Signals that the ComboBox is used as a tree cell editor. Changes border and adjusts insets to align accordingly. |
| JComboBox.isTableCellEditor |   boolean  | Signals that the ComboBox is used as a table cell editor. Changes border and insets to align accordingly.        |

## Spinner
| Propety                    | Value type | 	Usage                                                                                                                                                          |
|----------------------------|:----------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JSpinner.variant           | String     | <ul> <li>plusMinus: Replaces the up down arrows with plus and minus respectively</li> <li>Any other value will behave as if ````null```` is given.</li>  </ul> |
| JSpinner.isTreeCellEditor  |   boolean  | Signals that the JSpinner is used as a tree cell editor. Changes border and adjusts insets to align accordingly.                                               |
| JSpinner.isTableCellEditor |   boolean  | Signals that the JSpinner is used as a table cell editor. Changes border and insets to align accordingly.                                                      |

## Slider
| Propety                     | Value type | 	Usage                                                                                                                                                                                                         |
|-----------------------------|:----------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Slider.variant              | String     | <ul> <li>volume: Gives an alternative volume visual for the slider.</li> <li>Any other value will behave as if ````null```` is given.</li> </ul>                                                              |
| Slider.instantScrollEnabled |   boolean  | Instead of incrementing towards the mouse position, when clicked on the track the slider immediately takes on the value at the mouse location.                                                                |
| Slider.volume.showIcon      |   boolean  | If ````Slider.variant == volume```` a speaker icon is painted next to the slider representing the current level. If the speaker is clicked the 'volume' is muted. Clicking again restores the previous level. |



## SplitPane

## TabbedPane

## Table

## List

## Tree

## TextField

## PasswordField

## Text selection



