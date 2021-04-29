Note: This is still a work in progress as the process will change once we have the plugin submitted to WordPress.org

### Set temporary environment variables (change as needed):

```
export VERSION=0.5.4
export WC_VERSION=5.2
export BRANCH=https://github.com/woocommerce/google-listings-and-ads/tree/trunk
export FOLDER=/tmp/google-listings-and-ads
```

### Prep the release with the following steps:

1. `wr vb:change --product_version=$VERSION --wc_tested=$WC_VERSION --generate_changelog $BRANCH`
2. `wr cl:generate --product_version=$VERSION --folder=$FOLDER $BRANCH`
3. Manually patch version in package.json and lock file (until [#418](https://github.com/woocommerce/google-listings-and-ads/issues/418) is fixed)
4. Fix `changelog.txt` header (WooRelease doesn't detect it as a WordPress.org extension yet)
5. `cd $FOLDER`
6. `git commit -am "Release version $VERSION"`
7. `git push`

To patch test versions we will need to complete the following two manual steps:

Hide the ConnectionTest page in the menu by changing it to a submenu with no parent, modify src/ConnectionTest.php

```
		add_submenu_page(
			'',
			'Connection Test',
			...
```

Set report logger default to true in src/Logging/DebugLogger.php

### Build and release with the following steps:

1. `wr build --folder=$FOLDER $BRANCH`
2. Test the generated zip file on a new site
3. `wr gh:release --product_version=$VERSION --folder=$FOLDER --zip_file=${FOLDER}/google-listings-and-ads.zip $BRANCH`