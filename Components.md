# Custom Components

# TristateCheckBox
A checkbox that has an intermediate indeterminate state.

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

````


See [TristateCheckBox](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tristate/TristateCheckBox.html), [TristateCheckBoxMenuItem](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tristate/TristateCheckBoxMenuItem.html), [TristateButtonModel](https://javadoc.io/static/com.github.weisj/darklaf-core/2.1.1/com/github/weisj/darklaf/components/tristate/TristateButtonModel.html)
# OverlayScrollPane

![Missing]()
### Usage

# JTabFrame

![Missing]()
### Usage

# NumberedTextComponent

![Missing]()
### Usage

# LoadingIndicator
