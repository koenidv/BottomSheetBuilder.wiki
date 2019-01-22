BottomSheetBuilder provides various ways to theme your bottom sheet.

## Color

### Setting the title's text color

Setting the color of the title text is easy. Just use

```java
bottomSheet.setTitleColor(Color.GREEN);
```

### Adding items with color

Note that you must either specify exactly one color, which will be used for all items, or exactly as many colors as you specify strings. Otherwise, no color will be applied. 

```java
int[] colors = {
    Color.BLUE,
    getColor(R.color.colorAccent),
    0xFF4444FF
};

bottomSheet.addItems(strings, colors);
```
or
```java
bottomSheet.addItems(strings, icons, colors);
```

### Adding color to existing items

You can also add color to existing items.
If you don't pass any position as vararg argument, the color will be applied to all items.

```java
bottomSheet.setItemColor(Color.RED, 0, 1, 2);
```
or 
```java
bottomSheet.setItemColor(getColor(R.color.colorAccent));
```

---
## Dimensions

### Item Height
The default item height is 48dp.

To set the item's height in dp:
```java
bottomSheet.setItemHeight(48);
```

Or to set it in pixels:
```java
bottomSheet.setItemHeightPx(144);
```

### Item Padding
The default item padding is 16dp.
This sets the start, end and icon padding of every item. The last item has an additional half of the specified padding as bottom padding.

To set the item's padding in dp:
```java
bottomSheet.setItemPadding(16);
```

Or to set it in pixels:
```java
bottomSheet.setItemPaddingPx(48);
```

---
## Using a custom style

You can also use a custom style to specify a background and more.

Simply add the style when creating the BottomSheetBuilder using
```java
int style = R.style.CustomBottomSheetStyle
BottomSheetBuilder bottomSheet = new BottomSheetBuilder(this, style);
```

or call
```java
bottomSheet.setStyle(style);
```