The [`BaseIconFilter`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src\main\java\com\maltaisn\icondialog\BaseIconFilter.java) and [`IconFilter`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src\main\java\com\maltaisn\icondialog\IconFilter.java) icon filter provide default behavior for sorting and searching icons. It is possible to customize this behavior by subclassing any of the two classes. 

For example, you may want to show your custom category with ID 100 before default ones, but because you cannot have an ID less than 0 and categories are shown by order of ID, it is not possible without subclassing. Here's how you could do it:
```java
public class PriorityIconFilter extends IconFilter {

    private static final int CUSTOM_CATEGORY_ID = 100;

    @Override
    public int compare(Icon icon1, Icon icon2) {
        // NOTE: Return -1 to show icon1 before icon2, otherwise 1
        int categoryId1 = icon1.getCategory().getId();
        int categoryId2 = icon2.getCategory().getId();
        if (categoryId1 == CUSTOM_CATEGORY_ID && categoryId2 != CUSTOM_CATEGORY_ID) {
            return -1;
        } else if (categoryId1 != CUSTOM_CATEGORY_ID && categoryId2 == CUSTOM_CATEGORY_ID) {
            return 1;
        } else {
            // Neither or both icons belong to the custom category
            return super.compare(icon1, icon2);
        }
    }
}
```

You can also customize search results by overriding `List<Icon> getIconsForSearch(@Nullable String search)`. For more documentation on the subject, look at the [`IconFilter`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src\main\java\com\maltaisn\icondialog\IconFilter.java) source code or visit the wiki page [Data objects](https://github.com/maltaisn/icondialoglib/wiki/Data-classes).