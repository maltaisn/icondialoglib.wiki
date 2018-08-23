All data objects used by the dialog are managed by the singleton class `IconHelper`. You can get an instance with `IconHelper.getInstance(Context)`.

This class provides methods to get all [data classes](https://github.com/maltaisn/icondialoglib/wiki/Data-classes):
- **`getIcon(int id)`**: Get an icon by its ID, returns null if ID is invalid.
- **`getLabel(String name)`**: Get a label by its name, returns null if name is invalid.
- **`getCategory(int id)`**: Get a category by its ID (one of `IconHelper.CATEGORY_*`), returns null if ID is invalid.
- `getIconCount()`: Get the total number of icons.

However, these 4 methods require the data to be loaded...

### Asynchronous loading
On the first time `getInstance` is called, the instance is created and data begins to load from the XML files on a separate thread. During the loading time, `getIcon`, `getLabel`, `getCategory`, `getIconCount` will return null and `loadIconDrawables` will throw an exception, because data isn't loaded yet. However you can add extra icons during the loading process.

When data is done loading, the class calls every `LoadCallback` attached with `addLoadCallback(LoadCallback)`. If you are unsure whether data is loaded or not, always use attach a callback. Callbacks attached after data is loaded get called right away. Example:

```java
public void doSomething(Context context) {
    IconHelper iconHelper = IconHelper.getInstance(context);
    iconHelper.addLoadCallback(new IconHelper.LoadCallback() {
        @Override
        public void onDataLoaded() {
            // This happens on UI thread, and is guaranteed to be called.
            imageView.setImageDrawable(iconHelper.getIcon(232).getDrawable())
        }
    });
}
```

You can also check if data is loading with `isDataLoaded()`.

### Preloading icon drawables
To preload icon drawables in memory, you can use `loadIconDrawables()` which works asynchronously. To stop the operation, use `stopLoadingDrawables()`. To enable garbage collection of loaded drawables, use `freeIconDrawables()`. This is used internally by the dialog with the option **`setLoadIconDrawables(boolean load)`**.

