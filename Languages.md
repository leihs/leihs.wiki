## Existing ones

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

## Desire for a new one

A developer can extend leihs with a new language following [this guide](Translation-Guide#translating-to-a-new-language).

## Configuration

Each leihs instance can activate/deactivate the existing languages as well as set its default one in the admin interface under Settings → Languages (`/admin/settings/languages/`). Exactly one language must be the default, and it must be active.
