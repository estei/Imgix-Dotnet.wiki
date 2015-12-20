# Automatic
[Api Documentation - Automatic](https://www.imgix.com/docs/reference/automatic)

This namespace contains the Imgix automatic operations.

## Auto (auto)
[Api Documentation - Automatic - auto](https://www.imgix.com/docs/reference/automatic#param-auto)

Auto adds the `auto` parameter to the url. 

```csharp
//auto=format
var autoImage = Image.Auto(AutoOperation.Format);
//auto=redeye
var autoImage = Image.Auto(AutoOperation.Redeye);
//auto=enhance
var autoImage = Image.Auto(AutoOperation.Enhance);

```

