## How to create a new release

#### 1. Check out the develop branch

```bash
git checkout develop && git pull
```

#### 2. Check whether the GMF version needs to be updated

This needs to be done if the schema has changed. Minor version for small added features, major update for breaking changes.

#### 3. Edit documentation for the new version

Change the versions from the old to the new ones in these files:
- in `docs/source/conf.py`
- in `docs/source/cli.rst`

Commit these files with the message `Bump version to X.Y.Z` (replace X.Y.Z with the new version) and push. This commit may be done directly on the develop branch.

#### 4. Merge from develop into main

- Create a pull request ([click!](https://github.com/sodascience/metasyn/compare/main...develop)) from develop into main. Give it the name "Release X.Y.Z"
- Merge it (DON'T SQUASH!, use a merge commit)

#### 5. Create a new release

Then go to the [https://github.com/sodascience/metasyn/releases](releases) page on GitHub and push the `Draft a new release` button at the top.

Create a new tag __from the main branch__ with the new version, e.g., like so:

![image](https://github.com/user-attachments/assets/85d53d21-18f1-451e-93c2-4ed3a7303f82)

Use the title `Version X.Y.Z`. You should then summarize the major/minor changes in the release text, feel free to use the autofill but also describe it in natural language.


#### 6. Rebase develop on main and push with the new tag

```
git fetch
git checkout develop
git rebase main
git push
```