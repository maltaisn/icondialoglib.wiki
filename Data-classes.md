The icon dialog has a few data classes that defines icons, labels and categories. If you don't plan on using a custom icon filter, all you need is probably `Icon.getId()` and `Icon.getDrawable()`.

## Icon
The dialog returns `Icon` objects for each selected icon. Alternatively, it is possible to get it from an ID with `IconHelper.getIcon(int id)`. For each ID, there is only one instance of an `Icon` object, so it is possible to compare them with `icon1 == icon2` as two same icons refer to the same object. To get the total number of icons, use `IconHelper.getIconCount()`.

- **`getId()`**: Get the icon ID. This is the data to save to be able to retrieve to icon later. Icon IDs won't ever change across different versions.
- **`getCategory()`**: Get the `Category` object.
- **`getLabels()`**: Get the array of `Label` objects.
- **`getDrawable()`**: Get the icon's `VectorDrawable`.

## Category
Each icon has a category. Again, two category references with the same ID necessarily point to the same object. A category object can be also be obtained with `IconHelper.getCategory(int id)`.
- **`getId()`**: Get the category ID.
- **`getName()`**: Get the category name.

## Label
Each icon defines a list of labels to allow search. There are 3 types of labels: grouping labels, normal labels and labels with aliases. Grouping labels have no value, they are only used to sort icons. The two other types have either a single or multiple values. Two label references with the same name necessarily point to the same object. Labels can also be obtained with `IconHelper.getLabel(String name)`.

- **`getName()`**: Label name, constant
- **`getValue()`**: If label is a normal label, its value.
- **`getAliases()`**: If label has aliases, the list of their values.
- **`getOverwrittenLabel()`**: If extra icons are defined and this label has been overwritten, returns a label object containing the data of the overwritten label
- **`isGroupLabel()`**: Checks if label is a group label, i.e only used for icon ordering and grouping.

Labels implement `Comparable` and can compared to a name String or another Label. (only name is compared)

### LabelValue
Label values and aliases are instances of `LabelValue` objects. When labels are loaded, a raw value is stored, but a normalized value is also found to be used for search.

- **`getValue()`**: Returns the raw value.
- **`getNormalizedValue()`**: Returns the normalized value.