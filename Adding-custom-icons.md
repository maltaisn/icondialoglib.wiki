In case you want to customize the icons with more that just disabling certain categories and icons, you can also add your own icons and labels by XML. This can be done just like how it's done for the library in [`icd_icons.xml`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src/main/res/xml/icd_icons.xml) and [`icd_labels.xml`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src/main/res/xml/icd_labels.xml).

When you have the two XML files, you can call **`IconHelper.addExtraIcons(int iconsXml, int labelsXml)`** with the two files to add the extra icons. Note that this method can only be called once.

# Icons XML file
The root element is `<list>`.

### Category tag
Icons grouped under a `<category>` tag will be defined using that category. The category tag has two attributes
- `id`: required, the ID of the category. Can be the same as a default category to override its name.
- `name`: optional, the name of the category. MUST be a string reference.

### Icon tag
The `<icon>` tag defines an icon. 
- `id`: required, ID of the icon. Can be the same as a default icon to override it.
- `category`: required, icon category ID. If icon is under a `<category>` tag, it can be omitted.
- `labels`: required, the list of label names used by this icon. Each label is separated by commas. You can use labels from the default set in your custom icons. The order is important, it defines the order of appearance within a category. In the rare case where a correct order can't be achieved by ordering labels, you can also use grouping labels beginning with an underscore `_`. The grouping labels are used for sorting but don't have any value.
- `path`: SVG path data for the icon.

If overwriting an icon, the only required tag is the ID.

## Example
```xml
<?xml version="1.0" encoding="utf-8"?>
<list>

    <!-- This category is already included in the default set
         The icons here will be added to the existing category
         The category name attribute can be overwritten or omitted -->
    <category id="13" name="@string/category_science">
        <!-- This icon overwrites the already included icon with id 714 -->
        <!-- Overwriting can be used to change labels, path or category -->
        <icon id="714" labels="logic_gate,bit_xor" path="M2 4c3 6 3 10 0 16h2c3-6 3-10 .1-16zm4 0c3 6 3 10 0 16h3c5 0 9-3 13-8-4-5-8-8-13-8zm3 2c3.8 0 7 2.1 10.3 6-3.4 3.9-6.5 6-10.3 6 1.5-4 1.5-8 0-12z"/>

        <!-- These extra icons don't exist in the default set -->
        <!-- As you can see here, the label "logic_gate" is reused from the default labels -->
        <icon id="3000" labels="logic_gate,bit_not" path="M2 4v16l14.2-7a3 3 0 0 0 2.8 2 3 3 0 0 0 3-3 3 3 0 0 0-3-3 3 3 0 0 0-2.8 2L2 4zm2 3.3l9.7 4.7L4 16.7V7.3zM19 11c.5 0 1 .5 1 1s-.5 1-1 1a1 1 0 0 1-1-1c0-.5.5-1 1-1z"/>
        <icon id="3001" labels="logic_gate,bit_or" path="M2 4c3 6 3 10 0 16h6c5 0 11-4 14-8-3-4-9-8-14-8H2zm3 2h3c3.5 0 8.3 3 11.3 6-3 3-7.8 6-11.3 6H5c1.4-4.1 1.4-7.9 0-12z"/>
        <icon id="3002" labels="logic_gate,bit_nor" path="M2 4c3 6 3 10 0 16h3c4.4 0 8-2.3 11.6-6.3A3 3 0 0 0 19 15a3 3 0 0 0 3-3 3 3 0 0 0-3-3 3 3 0 0 0-2.4 1.3C13 6.3 9.4 4 5 4H2zm3 2c3.8 0 7 2.1 10.3 6C12 15.9 8.8 18 5 18c1.5-4 1.5-8 0-12zm14 5c.5 0 1 .5 1 1s-.5 1-1 1a1 1 0 0 1-1-1c0-.5.5-1 1-1z"/>
        <icon id="3003" labels="logic_gate,bit_and" path="M2 4v16h12a8 8 0 0 0 8-8 8 8 0 0 0-8-8H2zm2 2h10a6 6 0 0 1 6 6 6 6 0 0 1-6 6H4V6z"/>
        <icon id="3004" labels="logic_gate,bit_nand" path="M2 4v16h8a8 8 0 0 0 7.6-5.4c.4.2.9.4 1.4.4a3 3 0 0 0 3-3 3 3 0 0 0-3-3 3 3 0 0 0-1.4.4A8 8 0 0 0 10 4H2zm2 2h6a6 6 0 0 1 6 6 6 6 0 0 1-6 6H4V6zm15 5c.5 0 1 .5 1 1s-.5 1-1 1a1 1 0 0 1-1-1c0-.5.5-1 1-1z"/>
        <icon id="3005" labels="logic_gate,bit_xnor" path="M2 4c3 6 3 10 0 16h2c3-6 3-10 .1-16H2zm4 0c3 6 3 10 0 16h3c3.2 0 5.8-3.2 7.7-6a3 3 0 0 0 2.3 1 3 3 0 0 0 3-3 3 3 0 0 0-3-3 3 3 0 0 0-2.3 1c-2-2.8-4.5-6-7.7-6H6zm3 2c3 0 5 4 6.5 6C14 14 12 18 9 18c1.6-4 1.6-8 0-12zm10 5c.5 0 1 .5 1 1s-.5 1-1 1a1 1 0 0 1-1-1c0-.5.5-1 1-1z"/>
    </category>

    <!-- This category doesn't exist in the default set -->
    <!-- Any unused ID can be used. The name must be a string reference -->
    <category id="100" name="@string/category_3d">
        <icon id="3010" labels="food,bread,3d" path="M10 22h11v-5.09c.6-.67 1-1.49 1-2.41 0-.9-.37-1.72-.96-2.38L14.1 4.2a5.2 5.2 0 0 0-1.18-1.02A8.27 8.27 0 0 0 8.5 2c-1.7 0-3.24.42-4.43 1.18C2.88 3.94 2 5.11 2 6.5c0 .92.4 1.74 1 2.41V14zm5.5-10a6.4 6.4 0 0 1 3.35.87c.8.5 1.15 1.09 1.15 1.63 0 .5-.32 1.04-1 1.52V20h-7v-3.98c-.68-.48-1-1.02-1-1.52 0-.54.35-1.12 1.15-1.63.8-.51 2-.87 3.35-.87z"/>
        <icon id="3011" labels="game,dice,luck,3d" path="M21,16.5C21,16.88 20.79,17.21 20.47,17.38L12.57,21.82C12.41,21.94 12.21,22 12,22C11.79,22 11.59,21.94 11.43,21.82L3.53,17.38C3.21,17.21 3,16.88 3,16.5V7.5C3,7.12 3.21,6.79 3.53,6.62L11.43,2.18C11.59,2.06 11.79,2 12,2C12.21,2 12.41,2.06 12.57,2.18L20.47,6.62C20.79,6.79 21,7.12 21,7.5V16.5M5.5,14.32C4.95,14 4.5,14.2 4.5,14.75C4.5,15.3 4.95,16 5.5,16.32C6.05,16.63 6.5,16.43 6.5,15.88C6.5,15.33 6.05,14.63 5.5,14.32M5.5,10.32C4.95,10 4.5,10.2 4.5,10.75C4.5,11.3 4.95,12 5.5,12.32C6.05,12.63 6.5,12.43 6.5,11.88C6.5,11.33 6.05,10.63 5.5,10.32M9.5,16.58C8.95,16.27 8.5,16.46 8.5,17C8.5,17.57 8.95,18.27 9.5,18.58C10.05,18.89 10.5,18.7 10.5,18.15C10.5,17.59 10.05,16.89 9.5,16.58M7.5,13.45C6.95,13.14 6.5,13.33 6.5,13.88C6.5,14.43 6.95,15.14 7.5,15.45C8.05,15.76 8.5,15.57 8.5,15C8.5,14.46 8.05,13.76 7.5,13.45M9.5,12.58C8.95,12.27 8.5,12.46 8.5,13C8.5,13.57 8.95,14.27 9.5,14.58C10.05,14.89 10.5,14.7 10.5,14.15C10.5,13.59 10.05,12.89 9.5,12.58M18.5,14.32C17.95,14.63 17.5,15.33 17.5,15.88C17.5,16.43 17.95,16.63 18.5,16.32C19.05,16 19.5,15.3 19.5,14.75C19.5,14.2 19.05,14 18.5,14.32M18.5,10.32C17.95,10.63 17.5,11.33 17.5,11.88C17.5,12.43 17.95,12.63 18.5,12.32C19.05,12 19.5,11.3 19.5,10.75C19.5,10.2 19.05,10 18.5,10.32M14.5,16.58C13.95,16.89 13.5,17.59 13.5,18.15C13.5,18.7 13.95,18.89 14.5,18.58C15.05,18.27 15.5,17.57 15.5,17C15.5,16.46 15.05,16.27 14.5,16.58M14.5,12.58C13.95,12.89 13.5,13.59 13.5,14.15C13.5,14.7 13.95,14.89 14.5,14.58C15.05,14.27 15.5,13.57 15.5,13C15.5,12.46 15.05,12.27 14.5,12.58M16.5,7.77C17.04,7.45 17.09,6.96 16.62,6.69C16.14,6.41 15.31,6.45 14.76,6.77C14.21,7.09 14.16,7.58 14.64,7.85C15.11,8.13 15.95,8.09 16.5,7.77M9.07,8.1C9.61,7.78 9.67,7.3 9.19,7C8.71,6.74 7.88,6.78 7.34,7.1C6.79,7.43 6.73,7.91 7.21,8.19C7.69,8.46 8.5,8.43 9.07,8.1M12.78,7.94C13.33,7.61 13.38,7.13 12.9,6.85C12.43,6.58 11.59,6.61 11.05,6.94C10.5,7.26 10.45,7.74 10.92,8C11.4,8.3 12.23,8.26 12.78,7.94Z"/>
        <icon id="3012" labels="math,geometry,cube,3d,full" path="M21,16.5C21,16.88 20.79,17.21 20.47,17.38L12.57,21.82C12.41,21.94 12.21,22 12,22C11.79,22 11.59,21.94 11.43,21.82L3.53,17.38C3.21,17.21 3,16.88 3,16.5V7.5C3,7.12 3.21,6.79 3.53,6.62L11.43,2.18C11.59,2.06 11.79,2 12,2C12.21,2 12.41,2.06 12.57,2.18L20.47,6.62C20.79,6.79 21,7.12 21,7.5V16.5M12,4.15L6.04,7.5L12,10.85L17.96,7.5L12,4.15Z"/>

        <!-- This icon is overwritten and it's category is changed
             Path is inherited from default icon -->
        <icon id="665" labels="math,geometry,cube,3d"/>
    </category>

    <!-- This is the soccerball icon
     Path and labels are inherited from default icon, only category is changed
     As you can see, category can also be directly defined on an icon outside a category tag -->
    <icon id="517" category="100"/>

</list>
```

# Labels XML file
The root element is `<list>`. To make several translations for the label file, you can do it like any other Android resource.

### Label tag
- `name`: required, the label name. MUST be lowercase.

The body of the tag is the value of the label. If this label has multiple value, you can also define aliases. To overwrite a default label, simply use the same name as the label with a different value.

### Alias tag
The alias tag has no attribute, only a value in its body. The tag must be under a `<label>` tag.

## Label references
Label values can make a reference to another label or alias. This can be used in a similar way as Android resource references, to have only one value for multiple labels. 

- `@label/name` makes reference to a label within your custom labels.
- `@icd:label/name` makes reference refers a default label.

When a label with aliases is referenced, all of its alias will be copied to the referencing label or alias. If you wish to make a reference to a specific alias however, you do it with `@label/name$alias`, `alias` being the index of the alias in the label. It is also possible to reference the overwritten label from the overwriting label.

## Example
```xml
<?xml version="1.0" encoding="utf-8"?>
<list>

    <label name="bit_not">NOT</label>
    <label name="bit_or">OR</label>
    <label name="bit_nor">NOR</label>
    <label name="bit_and">AND</label>
    <label name="bit_nand">NAND</label>
    <label name="bit_xor">XOR</label>
    <label name="bit_xnor">XNOR</label>

    <!-- Labels can also be overwritten -->
    <label name="3d">Three-Deee</label>

    <!-- Labels with synonyms can be defined with aliases to
         avoid using multiple labels with the same meaning.
         Here, "luck" is also overwritten from default one,
         referencing the default value as the first alias -->
    <label name="luck">
        <alias>@icd:label/luck</alias>
        <alias>Fortune</alias>
    </label>

    <!-- This label has one alias that inherits the value of the overwritten parent
         In English, this parent already has two aliases: die and dice, both are copied
         The second alias references another default label without aliases, the value is copied
         So, this overwriting label has three aliases: die, dice and cube
    -->
    <label name="dice">
        <alias>@label/dice</alias>
        <alias>@icd:label/cube</alias>
    </label>

    <!-- This label overwrites a default label but isn't used by extra icons
         First alias is copied from the default "adjust" label alias at index 0
         Second alias is copied from this file's "3d" label -->
    <label name="adjust">
        <alias>@icd:label/adjust$0</alias>
        <alias>@label/3d</alias>
    </label>

</list>
```

# Validating XML files
The library does no error checking for errors in XML files. Common errors include empty labels, duplicate IDs, missing attributes, missing labels and bad label reference. Moreover, you may want to know about duplicate and unused labels or labels with the same value. There an experimental python script that can be used validate both files, more info on wiki page [Validating XML files](https://github.com/maltaisn/icondialoglib/wiki/Validating-XML).