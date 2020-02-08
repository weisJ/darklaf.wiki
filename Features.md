This is a (currently incomplete) list of specific features of this LaF.

# Native window decorations
![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/expand.gif)
On windows the native window decorations are overwritten by a custom title bar, which still replicated the look of the native window buttons to blend into the operating system.

In contrast to simply setting
````frame.setUndeocorated(true)```` native window snapping, taskbar preview and other features which decorated frames profit from are still available.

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
![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/tristate.gif)

A checkbox with an indeterminate state.

## OverlayScrollPane
![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/overlayScrollPane.gif)

ScrollPane that displays the scrollbars overlaid above the content.

## JTabFrame
![](https://raw.githubusercontent.com/weisJ/darklaf/master/img/tabFrame.gif)

TabbedPane like frame around given content pane. Plain component popups and tabbed poups are available.
The tabs can be moved using DnD.

## NumberedTextComponent

## 'ToolTip API'

## Border Factory

# Interoperation between components and out of the box cell renderes
````JTextField````, ````JComboBox```` and ````JSpinner```` can be used in ````JTable and JTree````
without looking out of place. Also ````JTable and JTree```` support boolean rendering out of the box using the visuals of
````JCheckBox```` (more at the bottom under Alternative visuals/behaviour for components>Tree/Table).

# Alternative visuals/behaviour for components
Some components enjoy alternative visual styles or behaviour.
You can try out all combinations of modifiers in the demo classes.

## Button

## ToggleButton

## CheckBox & RadioButton

## ComboBox

## Spinner

## Slider

## SplitPane

## TabbedPane

## Table

## List

## Tree

## TextField

## PasswordField

## Text selection



