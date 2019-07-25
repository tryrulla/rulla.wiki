**NOTE: WIP**

----

The next generation of Rulla should solve the some design problems in the [old version](https://github.com/tryrulla/rulla-old-version).

## Translating

The old version is only inb English. The new version should be translatable in any language. The interface will be translated using Laravel's native translation system and the models will be translated with [spatie/laravel-translatable](https://github.com/spatie/laravel-translatable).

## Items and item types

### Old version problems

* items cant have
* items should be able to be located in other instances
  * for example, you might want to be able to locate computer parts (eg. a graphics card, a network card) inside a computer, but you want to be able to reserve the computer, not just individual parts

### The new version

Instead of old item instances, item types and locations, the new version will have two: `items` (numbered `I123456`) and `types` (numbered `T123456`).

#### Item types

| column | type | notes | description |
|---|---|---|---|
| id | unsigned big integer | auto increment, primary key, not null | self explanatory? |
| parent | unsigned big integer | references `id` | references the parent type, required, for example `computer part <-- network card <-- (some specific network card model)`. required unless `system` is true |
| name | json | [translatable string](#Translating) | the primary display name for this item |
| system | boolean | if true, only modification that can be made is translating name (so no custom fields) | indicates base fields (location slot, item, etc). will not have a parent |

## Administrative tools

There are no administrative tools in the old version.

* There is no administrative tools:
  * It should be possible to limit user's ability to view/edit/reserve an item.