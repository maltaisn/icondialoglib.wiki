The library does no error checking for errors in XML files. Common errors include empty labels, duplicate IDs, missing attributes, missing labels and bad label reference. Moreover, you may want to know about duplicate and unused labels or labels with the same value.

So if you have a lot of icons and can't find the source of a crash or want to check for duplicates, you can use the python script I made for that, [`analyse_xml.py`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/icons/analyse_xml.py).

# Extra icons
Uncomment the part to validate extra icons and comment the part to validate default icons.
```python
is_extra_icons = True
icons_file = os.path.join(current_path, "yourapp\\app\\src\\main\\res\\xml\\icons.xml")
label_file = "labels.xml"
label_path = os.path.join(current_path, "yourapp\\app\\src\\main\\res\\xml")
label_lang = ["", "-fr"]
```

Set the correct paths for your icons file and labels file, with all language to analyse (suffixes to `res/xml`). Run the script to validate. Many different messages can appear:

There are three levels of messages:
- `INFO`: won't cause a crash, just to help with consistency
- `WARNING`: won't cause a crash, but should be fixed
- `ERROR`: will cause a crash, must be fixed

The different messages are:
- Duplicate icon IDs: two icons use the same ID
- Empty labels, i.e: `",`, `,,` or `,"` in the `labels` attribute of `<icon>`
- Duplicate labels: the same icon has the same label multiple times
- Unused labels
- Missing labels
- Duplicate labels
- Unescaped quotes: apostrophes should replaced with backticks `` ` `` and double quotes with `&quot;`
- Label or aliases with the same value: could be replaced with references
- Unknown references
- References to another reference

# Translating
To validate labels when translating, don't uncomment anything in the script but add the new language to `default_lang`, eg: `-ge`. Make sure the paths are correct and run the script. The messages are the same as the ones above.

<hr>

This script is experimental and was made very hastily for my own validation purposes. I tried to extend it a little to include extra icons validation too, but it's not perfect.