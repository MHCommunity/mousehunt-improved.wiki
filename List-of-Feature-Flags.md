The [Feature Flags option](https://www.mousehuntgame.com/preferences.php?tab=mousehunt-improved-settings#mousehunt-improved-settings-mousehunt-improved-settings-overrides-override-flags) accepts a comma separated list of feature flags. This allows you to enable/disable certain things that are not exposed in the options page such as enabling beta/experimental features.

## Beta Features

- `better-maps-helper` Adds the map to the Camp menu dropdown and shows an ~~helpful`` unfinished display of the map data.
- `journal-icons` Adds a small item image to a few different loot drops in the journal.
- `journal-icons-all` Adds a small item image to all loot drops in the journal.
<!-- - `journal-list` Updates the loot drops to be a bulleted list. (Requires Better Journal).-->
- `raffle` Adds a 'Return Raffles` button to the Daily Draw inbox. 
<!-- - `ssdb-teeth` Adds a toothlet counter to the Signature Series Denture Base. -->

## Module Changes
- `lgs-reminder-exact` Will change the Lucky Golden Shield Duration & Reminder display to include seconds.
- `disable-mh-improved-tooltips` Don't show the question mark icon and tooltips on Mouse and Item views.

## Debug & Developers
- `debug` Enables debugging features & `console.log`s. See [CONTRIBUTING.md](https://github.com/MHCommunity/mousehunt-improved/blob/main/CONTRIBUTING.md#helpful-feature-flags) for more.
- `debug-dialog` Enables debugging dialog related things.
- `debug-events` Enables debugging `eventRegistry` related things.
- `debug-navigation` Enables debugging page and tab changes.
- `debug-request` Enables debugging remote requests and Ajax alls.
- `debug-all` Enables all debugging flags.
- `social-noop` Replaces `hg.classes.SocialLink` and `twttr` objects with noops.
- `no-cache` Disables caching of remote data. Should only be used for debugging, as otherwise you will need to pull down multiple copies of the same data.

## Fun
- `lol-gottem` Enables an easter egg to troll yourself.

## Userscript Integrations
- `no-better-ui-profile-plus` Disables the Profile+ style tweaks.
- `no-travel-menu-hiding` Disables the hiding of the Hyperspeed Travel links in the Travel menu.

## Disable Modules
- `no-{module-id}` Disables a module from loading. The same as disabling it with the option, but this also allows you to disable features that are not usually toggle-able, such as:
  - `no-fixes` if you don't want the bundled fixes to vanilla MH.
  - `no-links` to remove the added links in the Help and Kingdom menus.
  - `no-update-notifications` to remove the update notifications.
