# **NOTE: WIP**

----

The next generation of Rulla should solve the some design problems in the [old version](https://github.com/tryrulla/rulla-old-version).

## Translating

The old version is only in English. The new version should be translatable in any language. The interface will be translated using Laravel's native translation system and the models will be translated with [spatie/laravel-translatable](https://github.com/spatie/laravel-translatable).

## Items and item types

### Old version problems

* items cant have any custom structured data
  * cable length, etc
* items should be able to be located in other instances
  * for example, you might want to be able to locate computer parts (eg. a graphics card, a network card) inside a computer, but you want to be able to reserve the computer, not just individual parts

### Item types

In the new version, instead of item instances, item types and locations, the new version will have only two models: `items` (numbered `I123456`) and `types` (numbered `T123456`).

| column | type | notes | description |
|---|---|---|---|
| id | unsigned big integer | auto increment, primary key, not null | self explanatory? |
| parent | unsigned big integer | references `id` | references the parent type, required, for example `computer part <-- network card <-- (some specific network card model)`. required unless `system` is true |
| name | json | [translatable string](#Translating), english not null | the primary display name for this item |
| system | boolean | not null, default false. | used for system-defined base fields. will not have a parent. if true, only modification that can be made is translating name (so no custom fields) |

#### System types

First 100 type numbers are reserved for system types. It's likely that we will not be using all 100 reserved IDs, but better be safe than sorry.

| ID | English name | Short description |
|---|---|---|
| 1 | Item | A base item. Basically item instance from old version |
| 2 | Location | A base storage location. A shelf, box or other place that can store items. |
| 3 - 100 | *Unused* | *Unused* |

### Items

| column | type | notes | description |
|---|---|---|---|
| id | unsigned big integer | auto increment, primary key, not null | self explanatory? |
| type | unsigned big integer | references `types`.`id` | the type of this item |
| name | json | [translatable string](#Translating) | a text identifier for this item |
| location | unsigned big integer | references `id` | the storage ("permanent") location for this item. should be a subtype of [system type Location](#System-types) or other type specified to be a storage for this type |

### TypeStoredAt

This is a helper model that allow controlling where items can be stored. Of course a graphics card should be allowed to be stored in a shelf. However, you should be allowed to have a graphics card in a computer. I know, crazy. Right? You cab do that using `TypeStoredAt` (or the graphical user interface, it's simpler).

| column | type | notes | description |
|---|---|---|---|---|
| id | unsigned big integer | auto increment, primary key, not null | self explanatory? |
| stored_type_id | unsigned big integer | references `types`.`id` | the type that should be allowed to stored on somewhere (from that example: graphics card) |
| storage_type_id | unsigned big integer | references `types`.`id` | the type that the item may be stored on (from that example: computer) |

## Administrative tools

There are no administrative tools in the old version.

* There is no administrative tools:
  * It should be possible to limit user's ability to view/edit/reserve an item.