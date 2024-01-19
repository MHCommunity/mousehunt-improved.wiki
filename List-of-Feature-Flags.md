The [Feature Flags option](https://www.mousehuntgame.com/preferences.php?tab=mousehunt-improved-settings#mousehunt-improved-settings-mousehunt-improved-settings-overrides-override-flags) accepts a comma separated list of feature flags. This allows you to enable/disable certain things that are not exposed in the options page such as enabling beta/experimental features.

## Beta Features

- `better-maps-helper` Adds the map to the Camp menu dropdown and shows an unhelpful display of the map data.
- `favorite-setups` Save and arm setups.
- `journal-icons` Adds a small item image to a few different loot drops in the journal.
- `raffle` Adds a 'Return Raffles` button to the Daily Draw inbox. 

#### Custom Horn
  - `birthday-horn` Changes your horn to the Birthday themed horn.
  - `great-winter-hunt-horn` Changes your horn to the Great Winter Hunt themed horn.
  - `halloween-horn` Changes your horn to the Halloween themed horn.

## Fun
- `lol-gottem` Enables an easter egg to troll yourself.

## Module Changes
- `lgs-reminder-exact` Will change the Lucky Golden Shield Duration & Reminder display to include seconds.
- `disable-mh-improved-tooltips` Don't show the question mark icon and tooltips on Mouse and Item views.

## Disable Modules
- `no-{module-id}` Disables a module from loading. The same as disabling it with the option, but this also allows you to disable features that are not usually toggle-able, such as:
  - `no-fixes` if you don't want the bundled fixes to vanilla MH.
  - `no-links` to remove the added links in the Help and Kingdom menus.
  - `no-update-notifications` to remove the update notifications.

## Debug & Developers
- `debug` Enables debugging features & `console.log`s. See [CONTRIBUTING.md](https://github.com/MHCommunity/mousehunt-improved/blob/main/CONTRIBUTING.md#helpful-feature-flags) for more.
- `twitter` Replaces `hg.classes.SocialLink` and `twttr` objects with noops.

## Other
- `no-travel-menu-hiding` Disabled the hiding of the Hyperspeed Travel links in the Travel menu.
