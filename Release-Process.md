### Prepping for release
Use WooRelease 2.0.4 or higher

1. Remove older changelog entries from `readme.txt` (keep the last two versions, since we will be adding a third during release)
2. If a newer version of WordPress has been tested, we can bump the "Tested up to" header in the readme.txt file
3. Commit changes to trunk/release branch

### Simulated release
```
product_version=<new version to be released>

# The following is optional for when a newer version of WC has been released
wc_tested=<latest compatible WC version>

# Branch can be either directly from trunk or a release branch
wr simulate --product_version=x.x.x --wc_tested=y.y --generate_changelog https://github.com/woocommerce/google-listings-and-ads/tree/trunk
```
_Note: Select y when prompted "Would you like to add/delete them in the svn working copy?"_

#### Check build
1. Check temporary folder for `google-listings-and-ads.zip`
2. Install zip file on a test site
3. Confirm it activates without warnings/errors and is showing the right versions
4. Run a few basic smoke tests

### Final release
```
# Use same parameters as simulate command
wr release --product_version=x.x.x --wc_tested=y.y --wp_tested=z.z --generate_changelog https://github.com/woocommerce/google-listings-and-ads/tree/trunk
```
