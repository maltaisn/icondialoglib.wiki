In case you want to customize the icons with more that just disabling certain categories and icons, you can also add your own icons and labels by XML. This can be done just like how it's done for the library in [`icd_icons.xml`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src/main/res/xml/icd_icons.xml) and [`icd_labels.xml`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src/main/res/xml/icd_labels.xml).

# Icons XML file
The root element is `list`.

### Category tag
Icons grouped under a `category` tag will be defined using that category. The category tag has two attributes
- `id`: required, the ID of the category. Can be the same as a default category to override its name.
- `name`: optional, the name of the category. MUST be a string reference.

### Icon tag
The `icon` tag defines an icon. 
- `id`: required, ID of the icon. Can be the same as a default icon to override it.
- `category`: required, icon category ID. If icon is under a `category` tag, it can be omitted.
- `labels`: required, the list of label names used by this icon. Each label is separated by commas. The order is important, it defines the order of appearance within a category.
- `path`: SVG path data for the icon.

If overwriting an icon, the only required tag is the ID.

# Labels XML file
The root element is `list`.

### Label tag
- `name`: required, the label name. MUST be lowercase.

COMING SOON...