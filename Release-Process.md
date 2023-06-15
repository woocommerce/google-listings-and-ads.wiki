This is the comprehensive guide for AutomateWoo and related releases. *Please* add or update it with any notes or changes.

## Release basics

We start to use GitHub workflow to automate the process. You will still need to use `woorelease` locally and do a few steps manually in GitHub.

1. Go to [Actions > Prepare New Release](https://github.com/woocommerce/google-listings-and-ads/actions/workflows/prepare-release.yml).
2. Open the _"Run workflow"_ dropdown, fill in the details, and click _"Run workflow"_ button.
   ![image](https://github.com/woocommerce/google-listings-and-ads/assets/17435/782fafa1-eef0-464b-ad43-8caf87d9d00f)


3. Wait for the new release PR to be created by the _github-actions[bot]_.
4. Follow the steps from the new PR. Some more hints and troubleshooting are provided below.
4. ❗ While running smokre tests remember: if this release has updated composer packages, we should test [Composer package conflicts with other plugins](https://github.com/woocommerce/google-listings-and-ads/wiki/Smoke-tests#composer-package-conflicts-with-other-plugins).

### Prerequisites and Reading

#### GitFlow

We use the GitFlow branching model. Check out the https://automatap2.wordpress.com/how-we-work/working-with-code/#base-branch if you haven't already.

#### Woorelease

*woorelease* is used to deploy to WooCommerce.com: <https://github.com/woocommerce/woorelease>

**⚠ IMPORTANT** Some Woorelease pre-configuration is necessary:
- Download the `woorelease.zip` from [the latest release](https://href.li/?https://github.com/woocommerce/woorelease/releases/latest), then unzip the archive and install the `woorelease.phar` to use locally.      
- <https://github.com/woocommerce/woorelease/wiki/Prerequisites>
   - Retrieve the Ventures WooCommerce.com API Keys (Secret store → "Team Ventures – WooCommerce.com").
   - Generate your own [GitHub API Keys](https://github.com/settings/tokens).
   - Ensure you have your SSH keys [added to GitHub](https://github.com/settings/keys), as Woorelease uses SSH to clone repos.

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