All data objects used by the dialog are managed by the singleton class `IconHelper`. You can get an instance with `IconHelper.getInstance(Context)`.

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

