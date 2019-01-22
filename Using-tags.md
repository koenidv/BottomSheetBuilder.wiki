You can use tags to recognize a bottom sheet later.

Set the tag you wish while creating the BottomSheetBuilder
```java
BottomSheetBuilder bottomSheet = new BottomSheetBuilder(this, "tag");
```
or 
```java
BottomSheetBuilder bottomSheet = new BottomSheetBuilder(this, style, "tag");
```

or after it has been creating using
```java
bottomSheet.setTag("tag");
```

**The tag will be passed as last argument with every `onItemClicked` and `onDismissed`.**
If you didn't set a tag, the argument will be null.

