Thin wrapper view around `AppCompatImageView` to allow setting an icon by XML.

- `app:icdIcon="id"`: can be used to set an icon to the ImageView by its ID. An invalid ID will show nothing.
- `setIcon(Icon icon)`: set icon to show from an `Icon` instance.
- `setIcon(int iconId`: set icon to show from an icon ID.

This view has a limited use for now. Preview cannot be shown in the layout editor, and it might be impossible, because the library uses reflection to get icon drawables.