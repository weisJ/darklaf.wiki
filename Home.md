# Features

## Native window decorations
On windows the native window decorations are overwritten by a custom title bar, which still replicated the look of the native window buttons to blend into the operating system.

In contrast to simply setting
````frame.setUndeocorated(true)```` native window snapping, taskbar preview and other features, which decorated frames profit from, are still available.

![Aero snap on windows](https://raw.githubusercontent.com/weisJ/darklaf/master/img/expand.gif)

You can disable the custom decorations by setting `LafManager.setDecorationsEnabled(false)` or passing `-Ddarklaf.decorations=false` to the JVM (equivalently setting `System.setProperty("darklaf.decorations", "false")`).

## [Themes and the LafManager](https://github.com/weisJ/darklaf/wiki/LafManager)

### [Creating themes](https://github.com/weisJ/darklaf/wiki/Theming)

## [Components](https://github.com/weisJ/darklaf/wiki/Components)

### [Borders](https://github.com/weisJ/darklaf/wiki/Borders)

## [Properties & Customizations](https://github.com/weisJ/darklaf/wiki/Properties)

### [Tooltip API](https://github.com/weisJ/darklaf/wiki/Tooltips)

## [Icons](https://github.com/weisJ/darklaf/wiki/Icons)