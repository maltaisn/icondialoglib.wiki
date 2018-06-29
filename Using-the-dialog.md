Here's an example activity that shows an icon dialog on a button click and saves the result.

```java
public class MainActivity extends AppCompatActivity implements IconDialog.Callback {
    
    private Icon[] selectedIcons;

    @Override
    protected void onCreate(Bundle state) {
        super.onCreate(state);
        setContentView(R.layout.activity_main);

        IconDialog iconDialog = new IconDialog();

        Button button = findViewById(R.id.button);
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                iconDialog.setSelectedIcons(selectedIcons);
                iconDialog.show(getSupportFragmentManager(), "icon_dialog");
            }
        });
    }

    @Override
    public void onIconDialogIconsSelected(Icon[] icons) {
        selectedIcons = icons;
    }

}
```

To set the initial selection of the dialog, there are two methods:
- **`setSelectedIcons(int... iconIds)`**: Set the initial selection with an array of icon IDs. Can be null or empty to set no selection.
- **`setSelectedIcons(Icon... icons)`**: Set the initial selection with an array of icon objects. Can be null or empty to set no selection.

The calling Activity or Fragment needs to implement `IconDialog.Callback` to receive results. This interface has only one method that returns an array of `Icon`, used for both single and multiple selection modes. If calling from a Fragment, you must call `setTargetFragment(YourFragment.this, 0)` on the dialog as well. 

For more information on the `Icon` object, visit the wiki page: [Icon object](https://github.com/maltaisn/icondialoglib/wiki/Icon-object)

## Changing the language
To handle language changes, you can register a broadcast receiver and call `IconHelper.reloadLabels()` to update labels for the new language. The same can be done if changing the language directly in the app.

## Dialog settings
Many settings are available for the dialog, see [Dialog settings](https://github.com/maltaisn/icondialoglib/wiki/Dialog-settings).