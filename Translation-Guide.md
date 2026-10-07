# Languages

## Available languages

leihs comes with a set of predefined languages, seeded into the `languages` table (see [database/db/seeds.sql](https://github.com/leihs/leihs_database/blob/master/db/seeds.sql)):

```
leihs=# select * from languages;
     name      | locale | default | active
---------------+--------+---------+--------
 English (UK)  | en-GB  | t       | t
 English (US)  | en-US  | f       | t
 Deutsch       | de-CH  | f       | t
 Züritüütsch   | gsw-CH | f       | t
 Castellano    | es     | f       | f
 Français (CH) | fr-CH  | f       | f
```

Not every application is translated into every language; see [Translating the applications](#translating-the-applications).

## Configuration

Each leihs instance can activate/deactivate the existing languages as well as set its default one in the admin interface under Settings → Languages (`/admin/settings/languages/`). Exactly one language must be the default, and it must be active. Users choose their language in the user menu.

# Contributing translations

Translations are contributed as a pull request to the respective repositories (see [Contributing](Contributing)):

* To **improve an existing translation**, edit the translation files of the respective application.
* To **add a new language**, add the translations for it to the translation files of the applications listed below. Name the language in the pull request (e.g. `it-CH`, Italiano).

Only the translation files need to be changed. All further steps to activate a new language (adding it to the database, creating its mail templates, configuring the applications, compiling assets, etc.) are done by us before merging.

Please keep the keys and placeholders (e.g. `{{count}}`, `%{name}`, `{name}`) unchanged and translate only the texts.

# Translating the applications

Each application of leihs keeps its own translation files. Paths are relative to the respective submodule of the [leihs repository](https://github.com/leihs/leihs).

## borrow

* File: [`src/common/leihs/borrow/translations.cljc`](https://github.com/leihs/leihs-borrow/blob/master/src/common/leihs/borrow/translations.cljc)
* Format: a Clojure map; each text has an entry per locale. Texts use the ICU message format.

  ```clojure
  {:terms {:contract {:de-CH "Vertrag" :en-GB "Contract" :fr-CH "Contrat"}}}
  ```
* Missing texts fall back to German for `gsw-CH` and to English otherwise.

## lending

* Files of the application: [`resources/public/lending/assets/locales/<language>/translation.json`](https://github.com/leihs/leihs-lending/tree/master/resources/public/lending/assets/locales) (`de`, `en`), nested JSON as used by [i18next](https://www.i18next.com/):

  ```json
  "common": { "load-error": "Konnte nicht geladen werden", "cancel": "Abbrechen" }
  ```
* File of the printed contract: [`resources/i18n/translations.edn`](https://github.com/leihs/leihs-lending/blob/master/resources/i18n/translations.edn)

  ```clojure
  {:contract.quantity {:de-CH "Menge" :en-GB "Quantity" :fr-CH "Quantité"}}
  ```

## inventory

* Files: [`resources/public/inventory/assets/locales/<language>/translation.json`](https://github.com/leihs/leihs-inventory/tree/master/resources/public/inventory/assets/locales) (`de`, `en`, `fr-CH`), i18next JSON as in lending:

  ```json
  "limit_result": "Resultat limitiert auf {{count}} Einträge"
  ```
* `bin/sync-locales` adds keys missing in the English file compared to the German one.

## admin and my

* Files: [`ui/src/locale/translations.json`](https://github.com/leihs/leihs-admin/blob/master/ui/src/locale/translations.json) in the admin repository and the identical file in the [my repository](https://github.com/leihs/leihs-my/blob/master/ui/src/locale/translations.json); keep both in sync.
* Format: each text has an entry per language code:

  ```json
  "app_name_borrow": { "de": "Ausleihen", "en": "Borrow", "fr": "Emprunter", "es": "Borrow", "gsw": "Uuslehne" }
  ```
* These files cover the navigation bar and the sign-in and password pages. The admin interface itself is English only.

## procure

* Files: [`client/src/locale/<language>.json`](https://github.com/leihs/leihs-procure/tree/master/client/src/locale) (`de`, `en`):

  ```json
  "form_btn_save": "Speichern"
  ```
* `xx.json` and `zz.json` are generated pseudo-locales for development; don't edit them.

## legacy

The legacy application (lending and inventory management under `/manage`) uses [gettext](https://www.gnu.org/software/gettext/).

* Files: [`locale/<locale>/leihs.po`](https://github.com/leihs/leihs_legacy/tree/master/locale), e.g. `locale/de_CH/leihs.po`, and the template `locale/leihs.pot`.
* Format:

  ```
  msgid "Approve"
  msgstr "Genehmigen"
  ```
  The `msgid` is the English text; untranslated texts are shown in English.
* .po files can be edited with a wide variety of specialized editing tools. We recommend [poedit](https://poedit.net/) because it works the same way on many different operating systems.
* For a new language, copy the template into a new directory named by the [ISO-639 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes), optionally followed by an underscore and a region code, e.g.:

      $ cp locale/leihs.pot locale/it_CH/leihs.po

* To merge new texts of the template into an existing translation, install gettext and run e.g.:

      msgmerge locale/de_CH/leihs.po locale/leihs.pot > locale/de_CH/leihs.po.new

  Examine `leihs.po.new` and rename it to `leihs.po` if you're happy with the merged result. Newly found texts might be marked as fuzzy; translate them and remove the fuzzy flag. `bin/translation-todos` lists fuzzy and untranslated entries.

You don't need to compile the JavaScript translations (`bin/recompile-i18n`); we take care of that.

# Mail templates

The emails sent by leihs (e.g. order received, approved, reminders) are based on mail templates, which exist per language. They are part of the data of a leihs instance and are not translated via pull requests:

* The global templates, from which the templates of new inventory pools are created, are edited by admins under Mail Templates (`/admin/mail-templates/`).
* The templates of an inventory pool are edited under the inventory pool (`/admin/inventory-pools/:id/mail-templates/`).

The templates for a new language are created by us when the language is added.

# For developers

How texts are marked for translation in the code:

* borrow: `(t :borrow.some.key)` (`src/client/leihs/borrow/lib/translate.clj`)
* lending, inventory: `(let [[t] (useTranslation)] (t "some.key"))` (react-i18next, configured in `i18n.config.js`)
* lending contract: `(t :contract.quantity locale)` (`src/leihs/lending/server/i18n.clj`)
* admin, my: `t('some_key')` (`ui/src/locale/translate.js`)
* procure: `t('some_key')` (`client/src/locale/translate.js`)
* legacy: `_("Some text")` in Ruby, ERB and HAML ([fast_gettext](https://github.com/grosser/fast_gettext)), `_jed("Some text")` in JavaScript and CoffeeScript ([Jed](https://messageformat.github.io/Jed/)). After changing .po files, run `bin/recompile-i18n` and commit the generated files; CI checks that they are in sync. Do **not** use the `rake gettext:find` task, as it destroys texts found in HAML views.
