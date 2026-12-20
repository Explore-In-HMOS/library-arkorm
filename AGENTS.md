# ArkORM

Type-safe ORM library (HAR) for HarmonyOS over ArkData `relationalStore` (SQLite), inspired by Android Room. Entities and databases are declared with ArkTS decorators; a fluent query builder, eager and lazy relations, foreign keys, callback transactions, type converters, batch insert, pagination, raw SQL and automatic plus manual migrations sit on top. Published on OHPM as `@explore-in-hmos/arkorm`; `example/` is a phone demo app that uses the published package. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Type | HAR module `ArkORM` (`type: "har"`); the repo root is the module, `example/` is a separate DevEco project |
| Package | `@explore-in-hmos/arkorm` 1.0.0 (`oh-package.json5`, `main: Index.ets`) |
| Install | `ohpm install @explore-in-hmos/arkorm` |
| Platform | Library `deviceTypes: ["default"]`; example app `["phone"]`, bundle `com.hmosdemos.mobile.arkorm` |
| Language | ArkTS (strict mode); no `reflect-metadata`, no `Proxy` |
| SDK | Library: follows the host project. Example: target 6.1.1(24), compatible 6.1.0(23), hvigor model 6.1.1 |
| Kits | ArkData (`relationalStore`), Ability Kit (`common.Context`), Performance Analysis Kit (`hilog` logger) |
| Permissions | None |
| Dependencies | None at runtime; example dev deps `@ohos/hypium` 1.0.25, `@ohos/hamock` 1.0.0 |

## Public API (`Index.ets`)

| Group | Exports |
|---|---|
| Entity decorators | `Table`, `Column`, `PrimaryKey`, `Unique`, `Index`, `TypeConverter`, `ForeignKey`, `OneToMany`, `ManyToOne`, `EagerLoad` (+ their `*Options`) |
| Database | `Database(options)`: `entities`, `name`, `version`, `securityLevel` (default S1), `encrypt`, `customDir`, `destructiveMigration`, `migrations`, `onCreate`, `onUpgrade` |
| Core | `ArkORM.init(context, DbClass)`, `getDatabase(DbClass)`, `close(DbClass)`, `setDebugLog(bool)`; `ArkORMDatabase.from<T>(Entity)`, `transaction(cb)`, `rawQuery<T>(sql, args, Entity)`, `rawResultSet(sql, args)`, `rdbStore`; `MetadataRegistry`/`metadataRegistry`, `DatabaseMeta` |
| DAO and query | `BaseDao` (`insert`, `insertAll`, `update`, `delete`, `eager`, `load`, `where`...), `QueryBuilder`, `Condition`, `PageResult` |
| Conversion | `PropertyConverter`, `DateConverter`, `EntitySerializer`, `EntityDeserializer` |
| Relations, migration | `RelationLoader`, `Migration`, `MigrationFn`, `MigrationEngine`, `SchemaDiff`, `Logger` |
| Types | `ColumnType`, `columnTypeToSqlite`, `OnConflictStrategy`, `ForeignKeyAction`, metadata types |

## Layout

| Path | Role |
|---|---|
| `Index.ets` | Package entry; every public export |
| `src/main/ets/annotation/` | Decorators, which stage metadata into `MetadataRegistry` |
| `src/main/ets/core/` | `ArkORM` facade, `DatabaseManager` (opens `RdbStore`), `DdlGenerator`, registries |
| `src/main/ets/dao/BaseDao.ets`, `query/` | CRUD and the fluent query builder |
| `src/main/ets/relation/`, `serializer/`, `migration/` | Relation loading, row/entity mapping, schema diff and migrations |
| `src/main/ets/util/` | `AsyncLock`, `Logger` |
| `src/test/` | Local unit tests (metadata, DDL) |
| `src/ohosTest/ets/test/` | Device tests: CRUD, relations, migration |
| `example/` | Demo app: `entity/` (User, Post, converter), `database/` (AppDatabase, Migrations v1-v3, DbService), `pages/Index.ets` |

## ArkTS constraints that shape the API

- Entity classes are passed as `Function` values with an explicit type argument: `db.from<User>(User)`.
- No method decorators for transactions: use `db.transaction(async tx => ...)`; a throw rolls back.
- Relation targets are thunks (`targetEntity: () => User`) to avoid circular imports.
- Lazy loading is `db.from<T>(T).load(entity, 'rel')`, not `entity.load()`.
- `@Database` classes are never instantiated; they are identity keys for `init`/`getDatabase`.

## Build, test and publish

1. Library: add the folder as a module of a host DevEco Studio project and run `hvigorw assembleHar --mode module -p module=ArkORM@default`; tests run from DevEco (local `src/test`, device `src/ohosTest`).
2. Example: open `example/` in DevEco Studio 6.1 or later; `signingConfigs` is empty, use Automatically generate signature; `hvigorw assembleHap --mode module -p product=default`; run on a phone or emulator.
3. Publishing: bump `version`, update `CHANGELOG.md` (Semantic Versioning), then `ohpm publish <har>`; OHPM publisher is `wearable-advocate`. The example depends on `^1.0.0` from OHPM, not on the local source.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Every new public type goes through `Index.ets`; keep import paths in docs as `@explore-in-hmos/arkorm`.
- Never commit signing material or OHPM publish credentials.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
