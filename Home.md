# Welcome to the ITDeptUtahCountyGovernment/knex wiki!

This wiki contains notes about the usage of our fork of knex - the kind of things you might find in a README or as additional notes on usage (plus, this keeps us from cluttering the README with unneeded merge conflicts when pulling in the lastest version from upstream).

If you're looking for the documentation for knex, you're [looking for this page.](https://knexjs.org/)

If you're looking for the GitHub wiki of the upstream knex project, you're trying to get to the [wiki page on the upstream repo.](https://github.com/knex/knex/wiki)

## Home

The purpose of this knex fork is to provide a location for us to maintain and host a version of knex with bug fixes that are critical for our projects. It also serves as a space for the active development of our fixes so that they can be contributed back to the upstream knex project. The intention is to shift to using the upstream project directly once the PRs containing our fixes are merged upstream. At that point, this repo will likely serve as a way for us to prepare any future fixes we may need to contribute upstream down the road.

To use this fork in your project, it is recommended to install this package as an alias for knex:

```
$ npm install knex@npm:@itdeptutahcountygovernment/knex
```

To use the package, you require it and use it as if it were the upstream package (since it is installed as an alias):

```js
const knex = require('knex');
```

## Upgrading from Versions 0.21.x to 2.x

There are a couple of special considerations to make when upgrading our forked version of knex in a project. See the [upgrading page](https://github.com/ITDeptUtahCountyGovernment/knex/wiki/Upgrading-Knex-Versions) for details on how to make the needed changes for the upgrade.