Many settings are available to you to change the default appearance of the picker dialog. Each method returns the dialog instance to allow method chaining.

- **`setSearchEnabled(int visibility, Locale lang)`**: Set whether search is enabled or not. By default, search is only enabled if system language is available.
    - `visibility`: 
        - `IconDialog.VISIBILITY_ALWAYS`: Always show search. `lang` sets the language to use if the system language is not available.
        - `IconDialog.VISIBILITY_NEVER`: Never show search. `lang` is always set to null.
        - `IconDialog.VISIBILITY_IF_LANG_AVAILABLE`: Show search only if the language is available. `lang` sets the language of the app, or null to use the system language.
    - To know whether these settings will enable search, you can call `IconHelper.isSearchAvailable()`.
<br>

- **`setTitle(int visibility, String title)`**: Set the dialog's title text and visibility. By default, the title is "Select icon" and title is only shown if search isn't.
    - `visibility`: 
        - `IconDialog.VISIBILITY_ALWAYS`: Always show the title
        - `IconDialog.VISIBILITY_NEVER`: Never show the title
        - `IconDialog.VISIBILITY_IF_NO_SEARCH`: Only show the title if search is not enabled.
    - `title`: Dialog title, can be null
<br>
        
- **`setShowHeaders(boolean show, boolean sticky)`**: Set whether to show headers and if they are sticky or not. By default both are enabled.
    - `show`: Whether to show headers or not
    - `sticky`: If headers are shown, whether to make them sticky or not, i.e: that they will appear on top of the list when scrolled.
<br>
    
- **`setShowSelectButton(boolean show)`**: Set whether to show a button to confirm selection.
    - `show`: Whether to show the "Select" button or not. If multiple selection is allowed, this is forced to true. If clear button isn't shown either, the whole button bar won't be shown.
<br>

- **`setShowClearButton(boolean show)`**: Set whether to show a button to clear selection.
    - `show`: Whether to show the "Clear" button or not. If select button isn't shown either, the whole button bar won't be shown.
<br>
    
- **`setMaxSelection(int max, boolean showMessage)`**: Set the maximum number of icons that can be selected.
    - `max`: Maximum number, or `IconDialog.MAX_SELECTION_NONE` for no maximum. By default this is 1.
    - `showMessage`: If true, a message will be shown when maximum selection is reached. User will need to deselect icons to select others. If false, no message will be shown and first selected icon will be deselect to allow new selection. By default this is false.
<br>
    
- **`setLoadIconDrawables(boolean load)`**: Set whether all icon drawables will be preloaded when dialog is shown to allow a smoother. When the dialog is shown, a background thread loads all icon drawables. By default this is enabled. Loaded drawables can be freed with `IconHelper#freeIconDrawables()`.
    - `load`: Whether to load or not.
<br>

- **`setIconFilter(BaseIconFilter filter)`**: Set a custom IconSearcher class to search and sort for icons. By default, icons are sorted by category, then by labels and then by ID. Search is normalized and multiple terms can be used by separated with ` `, `,` or `;`.
    - `filter`: Custom filter<br><br>
The default implementation of `BaseIconFilter` allows a few settings for searching and sorting. All these methods also allow chaining. The default icon filter can be accessed with `IconDialog#getIconFilter()`<br><br>
    - **`setDisabledIcons(int... icons)`**: Disable specific icons to be hidden in the list.
        - `icons`: array or varargs of icon IDs.
    <br>

    - **`setDisabledCategories(int... categories)`**: Disable specific categories to be hidden in the list.
        - `categories`: array or varargs of category IDs. The IDs of default categories can be obtained with all the `IconHelper.CATEGORY_*` constants.
    <br>
    
    - **`setNormalizeSearch(boolean normalize)`**: Set whether to normalize search text, removing all diacritics all unicode characters, hyphens, apostrophes and more. By default, text is normalized.
        - `normalize`: whether search is normalized or not.
    <br> 
    
    - **`setTermSplitPattern(String pattern)`**: Set the pattern on which search is split to create search terms. By default this pattern is `[ ,;]`.
        - `pattern`: regex pattern to use, or null to disable term splitting.
    <br> 
    
    - **`setIdSearchEnabled(boolean enabled)`**: Set whether to allow searching by ID. By default this is not enabled. If enabled, searching for `#100` will show only icon with id 100.
        - `enabled`: whether to enable or not.
    <br> 