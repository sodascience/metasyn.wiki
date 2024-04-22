# Maintainer guide/help page

This page is meant to help maintainers with maintaining the metasyn package. The user/development documentation is available on [readthedocs](https://metasyn.readthedocs.io/en/latest/index.html).

### How to create a new release

#### 1. Update your local branch

```bash
git checkout main && git pull
```

#### 2. Edit `docs/source/conf.py` 

Change the version there and commit the change.

#### 3. Edit `docs/source/usage/cli.py`

Change the versions from the old to the new ones in this file.

#### 4. Create a new tag

For release x.y.z use:

```bash
git tag -a "v{x}.{y}.{z}" -m "Version {x}.{y}.{z}"
```

Where you replace the `{x}` with the actual version number.

#### 5. Push the tag to GitHub

```bash
git push --tags
```

#### 6. Create a new release

Then go to the [https://github.com/sodascience/metasyn/releases](releases) page on GitHub and push the `Draft a new release` button at the top.

There you select the tag you have created (v{x}.{y}.{z}) and use the title `Version {x}.{y}.{z}`. You should then summarize the major/minor changes in the release below.