_Leverage typography to ensure your design and content are presented consistently._

**Text Modifier** is a custom **ViewModifier** in SwiftUI designed to provide a consistent and theme-aware styling for text elements within an application. It offers a streamlined way to **apply common text styling attributes, such as font and color,** ensuring uniformity across the app's user interface.

The primary purpose of the Text modifier is to:

1. **Enhance Text Styling:** It provides a simple and reusable way to apply a consistent style to text views, particularly for titles or headings.
2. **Support Theming:** By integrating with the app's environment theme, it allows text elements to automatically adapt to theme changes, such as switching between light and dark modes.
3. **Customization:** While it offers default styling, it also allows for customization of font and color, making it versatile for different UI needs.

## Usage
The Typography component adheres to the default Apple font scale, offering a curated selection of type sizes designed to harmonize and create a consistent layout. However, customization is straightforward with the provided theme component, allowing for easy adjustments to the font to better suit your specific design needs.

### Customization
The Typography Modifier utilizes the font components, enabling updates to these components to apply various font types. This allows for flexible font customization across different text elements within your application.



## Example Usage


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