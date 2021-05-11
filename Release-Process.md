Note: This is still a work in progress as the process will change once we have the plugin submitted to WordPress.org

### Set temporary environment variables (change as needed):

```
export VERSION=0.5.4
export WC_VERSION=5.2
export BRANCH=https://github.com/woocommerce/google-listings-and-ads/tree/trunk
export FOLDER=/tmp/google-listings-and-ads
```

**Note**: `FOLDER` is the temporary folder that gets created when you run the `wr vb:change` command (it will output the location after a successful run). On Mac OS systems this folder might be located under `/private/var/folders` so make sure to update that variable accordingly.

### Prep the release with the following steps:

1. `wr vb:change --product_version=$VERSION --wc_tested=$WC_VERSION --generate_changelog $BRANCH`
2. `wr cl:generate --product_version=$VERSION --folder=$FOLDER $BRANCH`
3. Manually patch version in package.json and lock file (until [#418](https://github.com/woocommerce/google-listings-and-ads/issues/418) is fixed)
4. `cd $FOLDER`
5. Verify the codebase generated in $FOLDER (make sure the version constants are set correctly, the changelog is generated in both `readme.txt` and `changelog.txt` files, etc.)
6. `git commit -am "Release version $VERSION"`
7. `wr build --folder=$FOLDER $BRANCH` to create a build from the local code
8. Test the generated zip file on a new site
9. `git push`

### Release to GitHub:
1. `wr gh:release --product_version=$VERSION --folder=$FOLDER --zip_file=${FOLDER}/google-listings-and-ads.zip $BRANCH`

### Release to WordPress.org:
1. `wr wporg:release --product_version=$VERSION --folder=$FOLDER --zip_file=$FOLDER/google-listings-and-ads.zip --release $BRANCH`