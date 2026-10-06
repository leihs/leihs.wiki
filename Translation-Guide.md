# Translation

Each application of leihs keeps its own translations:

| Application | Translation files | Format |
|---|---|---|
| legacy (manage, old inventory) | `legacy/locale/*/leihs.po` | gettext, see below |
| borrow | `borrow/src/common/leihs/borrow/translations.cljc` | Clojure map, keyed by locale (`de-CH`, `en-GB`, `fr-CH`, …) |
| lending | `lending/resources/i18n/translations.edn` | EDN map, keyed by locale |
| inventory | `inventory/resources/public/inventory/assets/locales/{de,en,fr-CH}/translation.json` | i18next JSON; `inventory/bin/sync-locales` syncs the keys of all locales with `en` |
| admin, my (shared UI parts like the navigation) | `admin/ui/src/locale/translations.json`, `my/ui/src/locale/translations.json` | JSON, keyed by language |
| procure | `procure/client/src/locale/{de,en}.json` | JSON |

Mail templates exist per language and are seeded into the database (`database/db/seeds.sql`).

The rest of this page describes the gettext based translation of the legacy application. All paths are relative to `legacy/`.

## Marking strings for translation while developing

In our HTML, ERB and HAML files, just use the usual gettext methods (e.g. `_("foo")`) to mark strings for translation. See Michael Grosser's [fast_gettext](https://github.com/grosser/fast_gettext) for more documentation on gettext, e.g. how to automatically adapt plurals in strings.

In JavaScript and CoffeeScript files, we use [Jed](https://messageformat.github.io/Jed/) for gettext-like translation.

## Locale files

The locale files are located in the `locale` directory. To translate leihs to your language, edit the appropriate .po file in the `locale` directory. For example, to translate to Spanish, edit `locale/es/leihs.po`.

.po files can be edited with a wide variety of specialized editing tools. We recommend [poedit](https://poedit.net/) because it works the same way on many different operating systems.

## Adding missing translations in existing .po files

Do **not** use the `rake gettext:find` task, as it destroys strings found in HAML views.

Instead, install gettext on your system to get the msgfmt and msgmerge utilities. Add any new strings that you've added to leihs to the locale/leihs.pot file. Then Merge with the existing target language that you want to translate to. For example:

    msgmerge de_CH/leihs.po leihs.pot > de_CH/leihs.po.new

Now examine leihs.po.new and rename it to leihs.po if you're happy with the merged result. Then go on to open the .po file for your language in a text editor or your favorite .po file editor. Newly found strings might be marked as fuzzy. Translate the strings, unfuzzy them and save the file.

If you have your own fork of leihs, push your contribution to your fork and send us a pull request. You don't need to worry about any further steps, we'll take care of the rest.

## Translating JavaScript

JavaScript is a special case, as we needed to alias the gettext `_()` method in our templates. Instead, if you introduce a new string to any JavaScript template, please call the `_jed()` function on it. So anything you would use `_()` for in Ruby needs to be done with `_jed()` in JavaScript. Please check out the [Jed](https://messageformat.github.io/Jed/) documentation to find out more about what options you have in translating JavaScript strings.

Now consult _Adding missing translations in existing .po files_ to find out how to add translations to the system. This is generally enough to cover the JavaScript strings.

If you want to be extra nice and have Node.js installed on your system, you can now immediately convert the .po files to .json files for Jed to use:

    $ bundle exec rake app:i18n:po2json

## Translating to a new language

If your language does not exist yet, create a new directory according to the [ISO-639 standard language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) for your language, optionally followed by an underscore and a region code for your region. For example, to translate to Romanian, create the directory `locale/ro`.

Next, copy the translation template file locale/leihs.pot into the new directory using a .po extension, not .pot! For example:

    $ cp locale/leihs.pot locale/ro/leihs.po

The new locale has also to be added to the list of the available ones in the rails initializers [gettext.rb](https://github.com/leihs/leihs_legacy/blob/master/config/initializers/gettext.rb#L14) and [i18n.rb](https://github.com/leihs/leihs_legacy/blob/master/config/initializers/i18n.rb#L1) as well as to `config/locales/*.yml`. It has also either to be added to the list of seeded languages in [database/db/seeds.sql](https://github.com/leihs/leihs_database/blob/master/db/seeds.sql) or inserted in the `languages` table for a particular leihs instance (see [Languages](Languages)).

Now continue as described under _Adding missing translations in existing .po files_.

Finally, add the translations for the new locale to the translation files of the other applications listed at the top of this page.