We follow the [Git Flow](https://jeffkreeftmeijer.com/git-flow/) model.

## Production and Development Branches

The `trunk` branch should always contain the latest stable/production code, and the `develop` branch is used for the next normal release.

The `develop` branch is the staging area for the next major or minor release.

### Release Branches

We use Release branches for preparing Major/Minor releases.

Release branches should be created with `develop` as the base branch.

Release branches should be created with the prefix `release/` e.g. `release/4.9.0`. [example](https://github.com/woocommerce/automatewoo/pull/444).

Release branches should be merged into both `master` and `develop`.

### Hotfix Branches

We use Hotfix branches for preparing Patch releases.

Hotfix branches should be created with `master` as the base branch.

Hotfix branches should be created with the prefix `hotfix/` e.g. `hotfix/4.9.4`. [example](https://github.com/woocommerce/automatewoo/pull/462)

Hotfix branches should be merged into both `master` and `develop`.

### Feature Branches

We use Feature branches for preparing new planned features. 

Feature branches should be created with `develop` as the base branch.

Feature branches should be merged back into `develop`.

### Fixes

When naming other branches for specific fixes, it’s important to ensure the branch is clearly understandable by everyone on the team, as well as others outside of the team who may need to scan the branch list to quickly find the one branch they’re looking for.

Where possible we use the following structure:

`(add/fix/update/remove)/(issue-number)-short-slug`

e.g. `fix/1122-incorrect-order-status`

Fix branches should be merged into the agreed Release or Hotfix branch.

The beginning/prefix identifies what is being done (e.g. adding, fixing, updating or removing something) or identifies the type of thing being worked on (e.g. feature, release, hotfix etc.) in cases where gitflow is being followed.

After the prefix the issue number can be added – this is useful for those who prefer to identify pull request using the issue number as it helps with scanning the list quickly.

Lastly you can add a short slug (WordPress style) – this is useful for those who don’t remember what every issue number means. Something that’s 2-3 words long that is sufficiently descriptive and unique so as to not cause confusion is fine. Remember, it also may need to be typed in, from time to time, so consider that when writing this. Don’t spend too long thinking of the perfect slug. If it means something to you and to others on the project, that’s good enough.
