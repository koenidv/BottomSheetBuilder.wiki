For a quick start, you could show a bottom sheet with a title and a few entries with icons.

To do that, use the following code and your own resources:
```java
int[] strings = {
    R.string.info,
    R.string.delete,
    R.string.cancel
};

int[] icons = {
    R.drawable.info,
    R.drawable.delete,
    R.drawable.cancel
};

BottomSheetBuilder bottomSheet = new BottomSheetBuilder(this);
bottomSheet
    .setTitle(R.string.actions_title)
    .addItems(strings, icons)
    .setOnItemClickListener(new BottomSheetBuilder.onItemClickListener() {
        @Override
        public void onItemClicked(View view, int which, String tag) {
            //Do something
        }
    })
    .show();
```

For more info, please refer to [Theming](theming) and [Using tags](using-tags).