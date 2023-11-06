# Maintainer guide/help page

This page is meant to help maintainers with maintaining the metasyn package. The user/development documentation is available on [readthedocs](https://metasyn.readthedocs.io/en/latest/index.html).

### How to create a new release

To create a new release you first need to update your local branch:

```bash
git checkout main && git pull
```

Then you need to edit `docs/source.conf.py` to change the version there and commit the change.

Then you need to create a new tag for the new release. For release x.y.z use:

```bash
git tag -a "v{x}.{y}.{z}" -m "Version {x}.{y}.{z}"
```

Where you replace the `{x}` with the actual version number.

Then push the tags to GitHub:

```bash
git push --tags
```

Then go to the [https://github.com/sodascience/metasyn/releases](releases) page on GitHub and push the `Draft a new release` button at the top.

There you select the tag you have created (v{x}.{y}.{z}) and use the title `Version {x}.{y}.{z}`. You should then summarize the major/minor changes in the release below.