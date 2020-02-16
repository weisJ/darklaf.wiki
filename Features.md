This is a (currently incomplete) list of specific features of this LaF.

# Native window decorations
On windows the native window decorations are overwritten by a custom title bar, which still replicated the look of the native window buttons to blend into the operating system.

In contrast to simply setting
````frame.setUndeocorated(true)```` native window snapping, taskbar preview and other features, which decorated frames profit from, are still available.

![Aero snap on windows](https://raw.githubusercontent.com/weisJ/darklaf/master/img/expand.gif)

# Theming
![Darcula Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_darcula.png) | ![IntelliJ Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_intellij.png)
:-------------------------:|:-------------------------:
Darcula Theme | IntelliJ Theme

![Solarized Dark Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_solarized_dark.png) | ![Solarized Light Theme](https://github.com/weisJ/darklaf/blob/master/img/file_chooser_solarized_light.png)
:-------------------------:|:-------------------------:
Solarized Dark Theme | Solarized Light Theme

The LaF can be fully customized through property files. To change the color scheme only one property file needs to be created in addition to the theme class.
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

## ClosableTabbedPane
A JTabbedPane with tabs that can be closed using a button in the tab component.

## SearchTextField & SearchTextFieldWithHistory
Textfields with search field aesthetics (see below). The search field with history has a popup with the last search terms.

## NumberedTextComponent
Decorator component that adds line numbers and current line highlighting to your text component.

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/numberingPane.gif)

## 'ToolTip API'
Balloon tooltips with fully customizable tooltip position.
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
These properties are intended for the use of extending the LaF or creating UI-classes for custom components.
If you just want to change the general visuals the preferred way is to do it by creating a custom [theme](https://github.com/weisJ/darklaf/wiki/Theming).

## Button
| Property               | Value type | 	Usage                                                                                                                                                                                                                                                                                                             |
|------------------------|:----------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JButton.square         |   boolean  | If possible makes the button square sized. If not declared otherwise (by a theme) it makes the arc size smaller.                                                                                                                                                                                                                                       |
| JButton.thin           |   boolean  | Smaller spacing between border and label.                                                                                                                                                                                                                                                                                                              |
| JButton.alternativeArc |   boolean  | Chooses the alternative arc size. This may result in a bigger or smaller arc size based on the other properties and how the theme specifies these values.                                                                                                                                                                                              |
| JButton.variant        |   String   | <ul> <li>onlyLabel: Only the label of the button is painted.</li> <li>shadow: Instead of the border a shadow is painted on mouse over   (rollover needs to be enabled).</li> <li>fullShadow: Same as 'shadow' but it uses the full rectangle of the button without curved corners.</li><li>Any other value will behave as if ````null```` is given.</li> </ul> |

## ToggleButton
| Property                         | Value type | 	Usage                                                                                                              |
|---------------------------------|:----------:|--------------------------------------------------------------------------------------------------------------------|
| JToggleButton.variant           |   String   | <ul> <li>slider: A slider appearance.</li> <li>Any other value will behave as if ````null```` is given.</li> </ul> |
| JToggleButton.isTreeCellEditor  |   boolean  | Signals that the ToggleButton is used as a tree cell editor. Currently has no effect.                              |
| JToggleButton.isTableCellEditor |   boolean  | Signals that the ToggleButton is used as a table cell editor. Currently has no effect.                             |

![Slider variant of JToggleButton](https://raw.githubusercontent.com/weisJ/darklaf/master/img/sliderToggleButton.gif)

## CheckBox & RadioButton
| Property                         | Value type | 	Usage                                                                                              |
|---------------------------------|:----------:|----------------------------------------------------------------------------------------------------|
| JToggleButton.isTreeCellEditor  |   boolean  | Signals that the ToggleButton is used as a tree cell editor. Adjusts insets to align accordingly.  |
| JToggleButton.isTableCellEditor |   boolean  | Signals that the ToggleButton is used as a table cell editor. Adjusts insets to align accordingly. |

## ComboBox
| Property                     | Value type | 	Usage                                                                                                            |
|-----------------------------|:----------:|------------------------------------------------------------------------------------------------------------------|
| JComboBox.isTreeCellEditor  |   boolean  | Signals that the ComboBox is used as a tree cell editor. Changes border and adjusts insets to align accordingly. |
| JComboBox.isTableCellEditor |   boolean  | Signals that the ComboBox is used as a table cell editor. Changes border and insets to align accordingly.        |

## Spinner
| Property                    | Value type | 	Usage                                                                                                                                                          |
|----------------------------|:----------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JSpinner.variant           | String     | <ul> <li>plusMinus: Replaces the up down arrows with plus and minus respectively</li> <li>Any other value will behave as if ````null```` is given.</li>  </ul> |
| JSpinner.isTreeCellEditor  |   boolean  | Signals that the JSpinner is used as a tree cell editor. Changes border and adjusts insets to align accordingly.                                               |
| JSpinner.isTableCellEditor |   boolean  | Signals that the JSpinner is used as a table cell editor. Changes border and insets to align accordingly.                                                      |

## Slider
| Property                     | Value type | 	Usage                                                                                                                                                                                                         |
|-----------------------------|:----------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Slider.variant              | String     | <ul> <li>volume: Gives an alternative volume visual for the slider.</li> <li>Any other value will behave as if ````null```` is given.</li> </ul>                                                              |
| Slider.instantScrollEnabled |   boolean  | Instead of incrementing towards the mouse position, when clicked on the track the slider immediately takes on the value at the mouse location.                                                                |
| Slider.volume.showIcon      |   boolean  | If ````Slider.variant == volume```` a speaker icon is painted next to the slider representing the current level. If the speaker is clicked the 'volume' is muted. Clicking again restores the previous level. |

![Volume slider variant](https://raw.githubusercontent.com/weisJ/darklaf/master/img/volumeSlider.gif)

## TextComponent
| Property                         | Value type | 	Usage                                                                                    |
|---------------------------------|:----------:|------------------------------------------------------------------------------------------|
| JTextComponent.roundedSelection | boolean    | If enabled the selection highlight will have rounded corners. This is enabled by default |

## TextField
| Property                        | Value type | 	Usage                                                                                                                                                     |
|--------------------------------|:----------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| JTextField.variant             | String     | <ul> <li>search: Search box visual style. Includes a button to delete the query.</li> <li>Any other value will behave as if  null is given.</li> </ul>    |
| JTextField.Search.FindPopup    | JPopupMenu | If ````JTextField.variant == search```` the popup is activated by pressing the now visible visual cue.                                                    |
| JTextField.Search.noBorderRing | boolean    | If enabled and the ````JTextField.variant == search```` no border is painted.                                                                             |
| JTextField.isCellEditor        | boolean    | Signals that the TextField is used as a table cell editor. Changes border and insets to align accordingly.                                                |
| JTextComponent.hasError            | boolean    | If true the border and focus ring is painted red. This applies to any JTextComponent that has the TextField border.                                                                                                        |
| JTextField.alternativeArc      | boolean    | Chooses the alternative arc size. This may result in a bigger or smaller arc size based on the other properties and how the theme specifies these values. |

![TextField with search and with searchpopup enabled](https://raw.githubusercontent.com/weisJ/darklaf/master/img/searchField.png)


## PasswordField
| Property            | Value type | 	Usage                                                                                    |
|--------------------|:----------:|------------------------------------------------------------------------------------------|
| JPasswordField.showViewIcon| boolean    | If enabled an eye icon is painted which, when pressed, shows the password in plain text. |

![PasswordField](https://raw.githubusercontent.com/weisJ/darklaf/master/img/passwordField.gif)

## ProgressBar
| Property             | Value type | 	Usage                                                                                                            |
|---------------------|:----------:|------------------------------------------------------------------------------------------------------------------|
| JProgressBar.failed |   boolean  | If enabled the progress bar takes on a red color. (this has higher precedence than ````JProgressBar.passed````.) |
| JProgressBar.passed |   boolean  | If enabled the progress bar takes on a green color.                                                              |

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/progressBar.gif)

## SplitPane
| Property          | Value type | 	Usage                                                                                                                                            |
|------------------|:----------:|--------------------------------------------------------------------------------------------------------------------------------------------------|
| JSplitPane.style | String     | <ul> <li>volume: Gives an alternative volume visual for the slider.</li> <li>Any other value will behave as if ````null```` is given.</li> </ul> |

## TabbedPane
| Property                         | Value type | 	Usage                                                                                                                          |
|---------------------------------|:----------:|--------------------------------------------------------------------------------------------------------------------------------|
| JTabbedPane.dndEnabled          | boolean    | Enabled DnD support for TabbedPanes. Tabs can be moved between any TabPanes.                                                   |
| JTabbedPane.showNewTabButton    | boolean    | If enabled shows a floating button next to the tabs. Any action can be assigned but the intended use is for creating new tabs. |
| JTabbedPane.newTabAction        | Action     | The action executed when the new tab button is pressed.                                                                        |
| TabbedPane.maxPopupHeight       | int        | Overwrites the default height (given by the theme) of the popup for hidden tabs.                                               |
| JTabbedPane.northComponent      | Component  | Component placed north of the content pane.                                                                                    |
| JTabbedPane.southComponent      | Component  | Component placed south of the content pane.                                                                                    |
| JTabbedPane.eastComponent       | Component  | Component placed east of the content pane.                                                                                     |
| JTabbedPane.westComponent       | Component  | Component placed west of the content pane.                                                                                     |
| JTabbedPane.trailingComponent   | Component  | Component placed at the right/bottom side of the tab area.                                                                     |
| JTabbedPane.leadingComponent    | Component  | Component placed at the left/top side of the tab area.                                                                         |
| JTabbedPane.tabAreaInsets       | Insets     | Insets for the tab area.                                                                                                       |
| JTabbedPane.contentBorderInsets | Insets     | Insets for the content area.                                                                                                   |

## Table
| Property                        | Value type | 	Usage                                                                                                                                                                                                                                             |
|--------------------------------|:----------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JTable.alternateRowColor       | boolean    | If enabled the table will alternate between two colors for the rows.                                                                                                                                                                              |
| JTable.renderBooleanAsCheckBox | boolean    | If enabled the table will try to render boolean values using a CheckBox or RadioButton.                                                                                                                                                           |
| JTable.booleanRenderType       | String     | <ul> <li>radioButton: A RadioButton is used for boolean rendering/editing.</li> <li>checkBox: A CheckBox is used for boolean rendering/editing.</li> <li>Any other value or ````null```` will behave as if ````checkBox````(this can be overwritten by a theme) is given.</li>  </ul> |

## List
| Property                 | Value type | 	Usage                                                                |
|-------------------------|:----------:|----------------------------------------------------------------------|
| JList.alternateRowColor | boolean    | If enabled the list will alternate between two colors for the items. |

## Tree
| Propety                       | Value type | 	Usage                                                                                                                                                                                                                                                                                  |
|-------------------------------|:----------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JTree.alternateRowColor       | boolean    | If enabled the tree will alternate between two colors for the items.                                                                                                                                                                                                                   |
| JTree.renderBooleanAsCheckBox | boolean    | If enabled the table will try to render boolean values using a CheckBox or RadioButton.                                                                                                                                                                                                |
| JTree.lineStyle | String | <ul><li>Dashed: A dashed line is used to connect tree nodes.</li><li>Line: A line is used to connect tree nodes. (default)</li><li>None: No line is painted</li><li>No value or null behaves as if ````None```` is given.</li></ul>
| JTree.booleanRenderType       | String     | <ul> <li>radioButton: A RadioButton is used for boolean rendering/editing.</li>  <li>checkBox: A CheckBox is used for boolean rendering/editing.</li> <li>Any other value or ````null```` will behave as if ````checkBox````(this can be overwritten by a theme) is given.</li>  </ul> |

![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/tree.png)
