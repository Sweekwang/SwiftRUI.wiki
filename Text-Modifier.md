# Introduction
**Text Modifier** is a custom **ViewModifier** in SwiftUI designed to provide a consistent and theme-aware styling for text elements within an application. It offers a streamlined way to **apply common text styling attributes, such as font and color,** ensuring uniformity across the app's user interface.

## Purpose
The primary purpose of the TitleText modifier is to:

1. **Enhance Text Styling: **It provides a simple and reusable way to apply a consistent style to text views, particularly for titles or headings.
2. **Support Theming:** By integrating with the app's environment theme, it allows text elements to automatically adapt to theme changes, such as switching between light and dark modes.
3. **Customization:** While it offers default styling, it also allows for customization of font and color, making it versatile for different UI needs.

## Example Usage
This applies the default title styling (defined by the app's theme) to the text.

```
Text("Your Title")
    .titleText()

```

You can also customized it to your apps needs. This applies a headline font and red color to the text, overriding the default theme settings.

```
Text("Your Title")
    .titleText(font: .headline, foregroundColor: .red)

```

## Available Modifier.