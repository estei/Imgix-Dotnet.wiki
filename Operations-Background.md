# Background
[Api Documentation - Background](https://www.imgix.com/docs/reference/background)

This namespace contains the background adjustment functions.

## BackgroundColor (bg)
[Api Documentation - Background - bg](https://www.imgix.com/docs/reference/background#param-bg)

BackgroundColor adds the `bg` parameter to the url adjusting the background color of the image.
Takes 3-value (rgb), 4-value (argb), 6-value (rgb), or 8-value (argb) hexadecimal colors as a string.

```csharp
//bg=354651
var bgImage = Image.BackgroundColor("354651");
```