### Prepping for release


0. Use [WooRelease](https://github.com/woocommerce/woorelease) higher than `2.0.4`
   ```sh
   git clone https://github.com/woocommerce/woorelease.git
   cd woorelease
   git checkout develop
   npm install && npm run build
   ```
   Then unzip `woorelease.zip` and install the `woorelease.phar` somewhere to use locally.

   :information_source: Probably in the future, we will experiment with the adoption of [Jetpack Changelogger](https://github.com/Automattic/jetpack/tree/master/projects/packages/changelogger), to follow the [WooCommerce approach](https://github.com/woocommerce/woocommerce/issues/31135).
1. Create a release branch off of develop branch
```bash
git checkout develop
git checkout -b release/x.x.x
```
2. Remove older changelog entries from `readme.txt` (keep the last two versions, since we will be adding a third during the release).
3. If a newer version of WordPress has been tested, we can bump the "Tested up to" header in the `readme.txt` and `google-listings-and-ads.php` files.
4. If there are new database migration classes (under `src/DB/Migration/`) modify their applicable version set in the `get_applicable_version` class of each migration class to be the same value as the version that is to be released. 
:warning: Notice that `x.x.x` is not a valid version and should be set manually with the new version. So for example, if we are releasing version 1.12.0 and there is a file `Migration20211228T1640692399.php` inside `src/DB/Migration/` you should enter to that file and in the method `get_applicable_version` return `1.12.0`.



### Gather changelog from `develop`
Unfortunately, woorelease does not support git-flow, and gathering changelog from PRs targeting other branches you release from.
So we need to trick it a little to gather at least entries from `develop` branch:

1. Run
   ```
   woorelease cl:generate --product_version=x.x.x https://github.com/woocommerce/google-listings-and-ads/tree/develop
   ```
2. Copy the entries and store them somewhere to be used in the final release.

:warning: That still misses the entries from other branches, forks, and PR-to-PRs. You may redo this step for other branches, or inspect the list of all commits for _"Merge pull request …"_, and check manually.

### Simulated release
```
product_version=<new version to be released>

# The following is optional for when a newer version of WC or WP has been released.
# More info: https://github.com/woocommerce/woorelease/wiki/Usage
wc_tested=<latest compatible WC version>
wp_tested=<latest compatible WP version>

# Branch should be a release branch as we are using git flow
wr simulate --product_version=x.x.x --wc_tested=y.y --generate_changelog https://github.com/woocommerce/google-listings-and-ads/tree/release/x.x.x
```
_Note: Select y when prompted "Would you like to add/delete them in the svn working copy?"_

#### Check build
1. Check temporary folder for `google-listings-and-ads.zip`
2. Install zip file on a test site
3. Confirm it activates without warnings/errors and is showing the right versions
4. Run a few basic smoke tests

### Final release

1. Run:
   ```
   # Use same parameters as simulate command
   wr release --product_version=x.x.x --wc_tested=y.y --generate_changelog https://github.com/woocommerce/google-listings-and-ads/tree/release/x.x.x
   ```
2. When prompted for changelog entries add [the ones copied from the `develop` branch](https://github.com/woocommerce/woorelease/issues/325).


### Merge release branch back to `trunk` and `develop`

You can do it locally and then push to remote by:
- `git flow release finish -n x.x.x` if you're using [Git Flow command][git-flow-cheatsheet], then push to remote by `git push origin --tags`

Or, create the PRs to merge the release branch into `trunk` and `develop`.

### Troubleshooting

- How to examine whether your WPORG account has write access to this repo?
    - Log in your account and go to https://wordpress.org/plugins/google-listings-and-ads/advanced/
    - Check if the **Committers** list is displayed at the right sidebar and your account is listed on it
- Where is the temporary working folder for release processes? (`git`/`svn`/`npm build` operations and `google-listings-and-ads.zip` file)
    - Get the folder path used for temporary files by `php -r 'echo sys_get_temp_dir()."/google-listings-and-ads\n";'`
- What if the WPORG release process fails after `wr release`?
    - Retry by the `wporg:release` command of WooRelease tool
        ```
        # Both --folder and --zip_file should point to the temporary folder just used for `wr release` in your system
        # --folder=/<temporary folder in your system>/google-listings-and-ads
        # --zip_file=/<temporary folder in your system>/google-listings-and-ads/google-listings-and-ads.zip

        wr wporg:release --product_version=x.x.x --folder=/<tmp_folder>/google-listings-and-ads --zip_file=/<tmp_folder>/google-listings-and-ads/google-listings-and-ads.zip --release https://github.com/woocommerce/google-listings-and-ads/tree/release/x.x.x
        ```
- What if keep getting svn timeout errors?
    - Set svn config `http-timeout` to a longer timeout
    - Manually commit smaller chunks first, especially the changes in the `vendor` folder
        - Find a proper folder to checkout svn repo
            - `svn checkout https://plugins.svn.wordpress.org/google-listings-and-ads --depth immediates`
            - `svn update --set-depth infinity google-listings-and-ads/trunk`
        - Unzip the built `google-listings-and-ads.zip` file. And according to the commit chunks, move unzipped files to `trunk` folder partially
        - Commit file creations/updates via `svn`. Some useful commands:
            - `svn status | grep '^!' | awk '{print $2}' | xargs svn delete`
            - `svn status | grep '^?' | awk '{print $2}' | xargs svn add`
            - `svn ci -m '<the commit message>'`
        - If a whole folder is going to delete, it could be done quickly by `svn delete https://plugins.svn.wordpress.org/google-listings-and-ads/trunk/vendor/the/folder/path/to/be/delete --message "Delete <the commit message>"`
        - After committing these large amounts of file changes, use the above method to retry release

[git-flow-cheatsheet]: https://danielkummer.github.io/git-flow-cheatsheet/