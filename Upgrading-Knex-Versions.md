# Upgrading Notes

Upgrading from any forked 0.21.x versions to another forked 0.21.x version requires no special considerations. When upgrading to any version newer than this, whether in our fork or upstream, there are a few special considerations that need to be made. The considerations for various upgrades are detailed on this page.

## New Alias Installation Recommendation for Forked (Scoped) Version of Package

Since the goal is to use the upstream package directly, only relying on forked package versions temporarily; to minimize code changes when a switch-over happens, (or in cases where we may have to temporarily fall back into an internal fork if an upstream PR for fixes takes too long) it is recommended to install our fork of knex under the `knex` alias when it is used. When upgrading and the project currently uses the package through the scoped name (`@itdeptutahcountygovernment/knex`), uninstall the scoped package and install the new version using the command stated on the wiki's [home page](https://github.com/ITDeptUtahCountyGovernment/knex/wiki). You will then need to replace the following import/require statements:

```js
require('@itdeptutahcountygovernment/knex');
```
with this:
```js
require('knex');
```
or the equivalent ESM syntax if `import` is being used instead.

If upgrading when the project already uses the `knex` name (whether upstream or our fork), just follow the regular installation method described on the [home page](https://github.com/ITDeptUtahCountyGovernment/knex/wiki).

## Upgrading to 2.x+ From a Forked 0.21.x Version

**Knex 2.x requires a minimum nodejs version of 12.x or greater.** If the project is not running node 12+, it must first upgrade its version of nodejs before upgrading knex.

### Change Description

There has been a bug in the upstream knex project that was caused by inconsistent formatting of Oracle triggers and sequences that are auto-generated in migrations. To alleviate the issue in 0.21.x versions of our forked package, a quick-fix change was made so that trigger and sequence names were all uppercased to better match the formatting being applied in our apps through wrapIdentifier. However, this did not fix the underlying issue and the quick fix created a breaking change compared to the upstream project's behavior such that attempting to use the upstream package for migrations would result in migration failures. This is due to the way that knex wraps database names so that Oracle treats them as case-sensitive.

Version 2.x of our fork corrects the initial bug in a way that does not break compatibility with the upstream project's behavior. However, reverting the behavior back to the upstream behavior (with bug fixes) creates a breaking change for applications using an older version of our fork. The breaking change results in sequences not being dropped when the associated table is removed by a knex migration, where older versions would correctly do so.

### Required Code Changes

When upgrading to 2.x+, an additional SQL statement will need to be added to the rollback portion of migrations that created tables in Oracle using an older version of our knex fork **if the name of the table's related sequence in the database is _not_ in lower_snake_case**. If the related sequence name is already in lower_snake_case for all tables, no remediation is needed. A table created by knex can have its related sequence identified via its name, which is `<table_name>_seq` (ignoring case).

The SQL statement to add to the rollback portion of migration files of affected tables is a manual call to drop the sequence. An example of this SQL call in a knex migration is provided below for reference.

```js
await knex.raw('drop sequence EXAMPLE_SEQUENCE_NAME');
```