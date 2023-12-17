The [Feature Flags option](https://www.mousehuntgame.com/preferences.php?tab=mousehunt-improved-settings#mousehunt-improved-settings-mousehunt-improved-settings-overrides-override-flags) accepts a comma separated list of feature flags. This allows you to enable/disable certain things that are not exposed in the options page such as beta features.

### List of Flags

- `debug` Enables debugging features & `console.log`s.
  - `debug-dialog` (for popups), `debug-navigation` (for page changes and travel), `debug-request` (for ajax requests), `debug-events` (for all other events), or `debug-all` (for all of the above) will output debug information helpful for development.
- `lgs-reminder-exact` Will change the Lucky Golden Shield Duration & Reminder display to include seconds.
- `lol-gottem` Enables an easter egg to troll yourself.
- `twitter` Adds a no-op `twttr` object to the window and a no-op `hg.classes.SocialLink`. This is to avoid console errors if you're using an extension such as [Ghostery](https://www.ghostery.com/) that blocks social media trackers.
- `no-{module-id}` Disables a module from loading. The same as disabling it with the option, but this also allows you to disable features that are not usually toggle-able, such as:
  - `no-fixes` if you don't want the bundled fixes to vanilla MH.
  - `no-custom-shield` to disable the upscaled shield image.
  - `no-links` to remove the added links in the Help and Kingdom menus.
  - `no-update-notifications` to remove the update notifications added to the inbox.
- `birthday-horn` Changes your horn to the Birthday themed horn.
- `halloween-horn` Changes your horn to the Halloween themed horn.
- `lunar-new-year-horn` Changes your horn to the Lunar New Year themed horn.