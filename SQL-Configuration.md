Use the default `JsonGameSerializer` for a local world.

The MySQL implementation is `SqlGameSerializer`. Its connection settings are under `database` in `data/luna.jsonc`. The checked-in schema currently declares `PRIMARY KEY (id)` in `prices`, where the actual identifier column is `item_id`. If you are testing MySQL support, correct that definition in your schema copy and verify the import, account saves, and price history on a disposable database. Changing serializers requires a separate migration for existing saves.

[Schema and setup files](https://github.com/luna-rs/luna/tree/master/data/net/sql) · [Server settings](Server-Configuration)
