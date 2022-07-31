# Custom Components

# TristateCheckBox
A checkbox that has an intermediate indeterminate state.
There also is a menu item variant.

![TristateCheckBox](https://raw.githubusercontent.com/weisJ/darklaf/master/img/tristate.gif)

### Usage
````java
TristateCheckBox tristate = new TristateCheckBox("I have an indetermined state");
tristate.isIndetermined(); // Check if indetermined
tristate.setIndetermined(true); // Set indetermined
tristate.isSelected(); // == false
tristate.setState(TristateState.INDETERMINATE_DES); // Indeterminate. Will become deselected.
tristate.setState(TristateState.INDETERMINATE_SEL); // Indeterminate. Will deselected.

tristate.setSelected(true) 
// state == TristateState.SELECTED

// <Click on Button>
// state == TristateState.SELECTED

// <Click on Button>
// state == TristateState.DESELECTED

// <Click on Button>
// state == TristateState.INDETERMINATE_SEL

// <Click on Button>
// state == TristateState.SELECTED


TristateCheckBoxMenuItem menuItem = new TristateCheckBoxMenuItem("I am a menu item with three states");
````

See [TristateCheckBox](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tristate/TristateCheckBox.html), [TristateCheckBoxMenuItem](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tristate/TristateCheckBoxMenuItem.html), [TristateButtonModel](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tristate/TristateButtonModel.html)

Demo: [TriCheckBoxDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/checkBox/TriCheckBoxDemo.java)

# OverlayScrollPane
ScrollPane that displays the scrollbars overlaid above the content.

**Note**: `OverlayScrollPane` does not extend from `JScrollPane`. You can access the underlying scroll pane through `oscroll.getScrollPane()`. 

![OverlayScrollPane](https://raw.githubusercontent.com/weisJ/darklaf/master/img/overlayScrollPane.gif)

### Usage
````java
OverlayScrollPane oscroll = new OverlayScrollPane(comp);
oscroll = new OverlayScrollPane(comp, JScrollPane.VERTICAL_SCROLLBAR_AS_NEEDED, JScrollPane.HORIZONTAL_SCROLLBAR_AS_NEEDED);

JScrollPane scrollPane = oscroll.getScrollPane();

oscroll.setVerticalScrollBarPolicy(JScrollPane.VERTICAL_SCROLLBAR_NEVER);
oscroll.setHorizontalScrollBarPolicy(JScrollPane.HORIZONTAL_SCROLLBAR_ALWAYS);

JScrollBar hs = oscroll.getHorizontalScrollBar();
JScrollBar vs = oscroll.getVerticalScrollBar();

oscroll.setViewportView(otherComponent);
````

See [OverlayScrollPane](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/index.html?com/github/weisj/darklaf/components/OverlayScrollPane.html)

Demo: [OverlayScrollPaneDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/scrollPane/OverlayScrollPaneDemo.java)
# JTabFrame
Component that acts as a tabbed pane just for a complete frame around a content area. There are eight slots where a component can be open at a time and an additional slot in the middle that which always holds the same view.
JTabFrame aims to replicate the component used in IntelliJ.

![JTabFrame](https://raw.githubusercontent.com/weisJ/darklaf/master/img/tabFrame.gif)

### Usage
````java
JTabFrame tabFrame = new JTabFrame();

tabFrame.addTab(comp, "Tab 1", Alignment.NORTH); // Add a tab to the top left.

TabbedPopup tabbedPopup = new TabbedPopup("Tabbed Popup:");
tabbedPopup.getTabbedPane().addTab("Tab 1", panel);
tabbedPopup.getTabbedPane().addTab("Tab 2", panel);

// Adds a popup that contains a tabbed pane. with two tabs
tabFrame.addTab(tabbedPopup, "Tabbed Popup Tab", null, Alignment.NORTH);

JLabel customTab = new JLabel("Custom Tab");
customTab.setForeground(Color.RED);
tabFrame.setUserTabComponent(customTab, Alignment.NORTH, 0);

tabFrame.setAcceleratorAt(1, Alignment.NORTH, 0); // Tab can be activated by "ALT + 1"

tabFrame.setTabEnabled(Alignment.NORTH, 0, false); // Disables the tab.

````
See [JTabFrame](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tabframe/JTabFrame.html), [PanelPopup](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tabframe/PanelPopup.html), [TabbedPopup](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tabframe/TabbedPopup.html)

Demo: [TabFrameDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/tabFrame/TabFrameDemo.java)

# NumberedTextComponent
A component that adds line numbering to a `JTextComponent`. Icons can be added to the gutter next to the line numbers and events for clicking the can be received.
The given text component will be automatically wrapped inside a `JScrollPane`.

![NumberedTextComponent](https://raw.githubusercontent.com/weisJ/darklaf/master/img/numberingPane.gif)

### Usage
````java
JTextArea textArea = new JTextArea();
textArea.setText(...);
NumberedTextComponent numberedPane = new NumberedTextComponent(textArea);

NumberingPane numbering = numberedPane.getNumberingPane(); // Get the panel containing the 
Position linePos = numbering.addIconAtLine(5, icon); // Adds the icon at line 5. The icon is rendered next to the numbering
Position offsetPos = numbering.addIconAtOffset(15, icon); // Adds the icon at the offset. The line is automatically determined.

Icon icon2 = numbering.getIcon(linePos); // icon2 == icon
numbering.removeIconAt(linePos); // Remove the icon.

List<Map.Entry<Position, Icon>> icons = numbering.getIconsInRange(10, 20 // == {offsetPos : icon}

IndexListener indexListener = new CustomIndexListener();
numbering.addIndexListener(indexListener);
numbering.removeIndexListener(indexListener);

IconListener iconListener = new CustomIconListener();
numbering.addIconListener(offsetPos, iconListener); // Same as numbering.addIconListener(15, iconListener);
numbering.removeIconListener(offsetPos, iconListener);

...

class CustomIndexListener implements IndexListener {
    
    public void indexClicked(final int index, final int offset, final MouseEvent e) {
        System.out.println("Clicked line " + index);
        System.out.println("The clicked line starts at offset " + offset);
    }
}

class CustomIconListener implements IconListener {
    
    public void iconClicked(final MouseEvent e) {
        System.out.println("Icon was clicked");
    }
}

````

See [NumberedTextComponent](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/text/NumberedTextComponent.html)

Demo: [TabFrameDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/tabFrame/TabFrameDemo.java)

# VolumeSlider
Slider variant that has a volume slider visual. This is a wrapper around
````java
JSlider slider = new JSlider();
slider.putClientProperty(DarkSliderUI.KEY_VARIANT, DarkSliderUI.VARIANT_VOLUME);
slider.putClientProperty(DarkSliderUI.KEY_INSTANT_SCROLL, true);
````

See [Properties/JSlider](https://github.com/weisJ/darklaf/wiki/Properties#jslider) for all properties.

![Volume Slider](https://raw.githubusercontent.com/weisJ/darklaf/master/img/volumeSlider.gif)

### Usage
````java
VolumeSlider volume = new VolumeSlider();
volume.setShowVolumeIcon(true); // Shows a volume indicator icon that doubles as a mute buttons.
````

See [VolumeSlider](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/VolumeSlider.html)

Demo: [SliderDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/slider/SliderDemo.java)

# SearchTextField & SearchTextFieldWithHistory
Text fields that have a search field appearance. Additionally the search field with history has a popup menu that lists the previous searches. A search is performed by pressing `enter`.

![SearchTextField(WithHistory)](https://raw.githubusercontent.com/weisJ/darklaf/master/img/searchField.png)

### Usage
````
SearchTextField search = new SearchTextField();
search.addSearchListener(new CustomSearchListener());

SearchTextFieldWithHistory searchWithHistory = new SearchTextFieldWithHistory();
searchWithHistory.addEntry("Blubb"); // Manually populate history.
searchWithHistory.setCapacity(10); // Only 10 entries allowed. Older entries will be discared.

int length = searchWithHistory.getLength(); // == 1

searchWithHistory.addEntry("Fizz");
List<String> entries = searchWithHistory.getHistry(); // Get whole history. == ["Fizz", "Blubb"]
searchWithHistory.clearHistory();

searchWithHistory.setMaximumHeight(100); // Popup will only be allowed a height of <= 100.

...

class CustomSearchListener implements SearchListener {
    
    public void searchPerformed(final SearchEvent e) {
        System.out.println("Searched for " + e.getText());
    }
}
````

See [SearchTextField](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/text/SearchTextField.html), [SearchTextFieldWithHistory](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/text/SearchTextFieldWithHistory.html), [SearchEvent](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/text/SearchEvent.html)

Demo: [TextFieldDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/text/TextFieldDemo.java)

# QuickColorChooser
A component that displays the currently selected color and opens a popup color chooser when pressed.

![QuickColorChooser](https://github.com/weisJ/darklaf/wiki/popup_color_chooser.png)

### Usage

````java
Color initial = Color.RED;

// Without checkbox.
QuickColorChooser chooser1 = new QuickColorChooser("Chooser color", initial, color -> {
    System.out.println("Selected color: " + color);
});

boolean selected1 = chooser1.isSelected(); // Always false
Color selectedColor = chooser1.getColor(); // Color.RED

// With checkbox.
QuickColorChooser chooser2 = new QuickColorChooser("Chooser color", initial, (selected, color) -> {
    System.out.println("Selected color: " + color);
    System.out.println("Choser is " + (!selected ? "not " : "") + "selected");
});

boolean selected2 = chooser2.isSelected(); // true if selected.

// Attach an color chooser to any component.
QuickColorChooser.attachToComponent(
    componentToAttach, // If component is pressed the color chooser will open.
    color -> System.out.println("Selected color: " + color), // Callback if color changes
    () -> Color.GREEN, // Supplies the initial color when opened.
    () -> true // Checks whether the chooser can be opened.
);

````

See [QuickColorChooser](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/color/QuickColorChooser.html)

Demo: [ButtonDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/button/ButtonDemo.java)

# LoadingIndicator
Component that displays a loading animation.

![Loading Indicator](https://user-images.githubusercontent.com/31143295/80867171-f6af0300-8c92-11ea-8fad-0a997d789cfd.gif)

### Usage
````java
LoadingIndicator indicator = new LoadingIndicator("Load Indicator");
indicator.setRunning(true); // Start the animation.
indicator.setRunning(false); // Stop the animation.

indicator.setEnabled(false); // Hide the loading animation.
````

See [LoadingIndicator](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/loading/LoadingIndicator.html)

Demo: [LoadIndicatorDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/label/LoadIndicatorDemo.java)

# HelpButton & HelpMenuItem
Button and MenuItem that display a help icon.

![Help Button](https://github.com/weisJ/darklaf/wiki/help_button.png)

### Usage

````java
HelpButton helpButton = new HelpButton();

HelpMenuItem helpMenuItem = new HelpMenuItem("Help");
````

Demo: [HelpButtonDemo](https://github.com/weisJ/darklaf/blob/master/core/src/test/java/com/github/weisj/darklaf/ui/button/HelpButtonDemo.java)

# ScrollPopupMenu
A popup menu that wraps its content in a scroll pane if the content size becomes too big.

![ScrollPopupMenu](https://github.com/weisJ/darklaf/wiki/scroll_popup_menu.png)

### Usage
````java
ScrollPopupMenu popupMenu = new ScrollPopupMenu(200); // The popup will have a maximum height of 200.
````

See [ScrollPopupMenu](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/ScrollPopupMenu.html)

# JSplitButton
A button which has a custom popup menu.
If there is no `ActionListener` or `Action` installed on the button the it will simply open the popup menu. Otherwise it gains a separate drop-down button which toggles the popup.

### Usage
````java
JSplitButton button = new JSplitButton("Button Test");
JPopupMenu menu = button.getActionMenu();
// Popuplate menu.
````