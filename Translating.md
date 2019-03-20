Yes the library allows searching for icons, but this isn't of much use if the user can't search in their preferred language. If you got some time on your hands and want to help, here's a quick tutorial on how to translate the library.

To help you translating the labels, there's a collection of images for all labels that show the icons using the label. It can be downloaded [here](https://github.com/maltaisn/icondialoglib/files/2957686/label-images.zip). Here's a preview:

<img src="https://user-images.githubusercontent.com/33690959/54215269-0a5f3f00-44be-11e9-8e50-b08c5e8cccb0.png" alt="Label image"/>

# strings.xml
- Basic action strings for the button and title, nothing hard
- Category names, should be under 30 characters long for no display problems. The meaning of the name is very general, it shouldn't be precise, as many categories include very different icons.
- Some strings are [ChoiceFormats](https://docs.oracle.com/javase/7/docs/api/java/text/ChoiceFormat.html), they look like this: `{0,choice,0#<Text for 0>|1#<Text for 1>|1&lt;<Text for {0}>}`. They are used to provide different values depending on the number. 

# icd_labels.xml
Translating this file should take from 3 to 5 hours depending on the language.

- All labels need to be translated. Untranslated labels won't fallback to the default values, they will only be ignored that's very bad for search.
- Keep labels by alphabetical order of name.
- Use aliases sparingly. Do not include all possible synonyms, only the 2-3 most relevant. 90% of the labels shouldn't even need aliases. Aliases are meant to be use exclusively for synonyms, not for additional labels that would fit the context of an icon.
- Make references to other labels that have a related meaning. For example, in the default set, `chess_king` references `king` because they are related. `fork` and `fork_content` however each have their value because they are unrelated, one is an ustensil while the other is an action in VCS. This rule is only for consistency, it doesn't actually matter.
- Due to an Android bug, apostrophes aren't supported. To get around this, all `` ` `` backtick characters are automatically converted to apostrophes when labels are loaded.

Even more information can be found at the [Portuguese translation pull-request](https://github.com/maltaisn/icondialoglib/pull/1#issuecomment-391907085).

### References
References can be made with `@label/name` to copy the whole label value, including all aliases if there are. This reference can be made from a label with or without aliases. To reference a specific alias in a label, it is possible to do `@label/name$alias`, `alias` being the index of the alias in the referenced label. Make sure no never make a reference to another label who already makes a reference, this is not supported.

# icondialog/build.gradle
As there is no way to know which locales are available for a resource in Android, an array must be created manually. This array is created in the gradle file at the line

    def lang = ["en", "fr"]

Add the translated language locale code there. This is used by the dialog to know if search is available or not.

# Validation
If you want to validate the labels and look for unescaped apostrophes, labels with the same value or bad references, you can take a look at the wiki page [Validating XML files](https://github.com/maltaisn/icondialoglib/wiki/Validating-XML).

<hr>

For languages with a different alphabet, the search and label normalization method will need to be changed, because right now it only keep 0-9 and A-Z characters.

For more information, take a look at the default values in [`xml/icd_labels.xml`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src/main/res/xml/icd_labels.xml) and the French translation in [`xml-fr/icd_labels.xml`](https://github.com/maltaisn/icondialoglib/blob/master/icondialog/src/main/res/xml-fr/icd_labels.xml). If you find a label  that is used by icons for two different meanings and two different words in your language, open an issue.