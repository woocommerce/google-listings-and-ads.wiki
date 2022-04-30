# GLA Manual Smoke Tests


Use this guide to smoke-test the plugin (for compatibility or other reasons). If there's a common use case or cause of errors not included, please add it!

After each step during testing, be sure to check the debug logs and the browser console for errors, warnings, or notices.

- Prerequisites: Wordpress.com and Google accounts, WooCommerce store with existing products and categories. (For example, see [Importing WooCommerce Sample Data](https://woocommerce.com/document/importing-woocommerce-sample-data/) ).


- [ ] Install extension / Uninstall extension

## Onboarding Wizard

### Set up your accounts

- [ ] Connect wordpress.com
- [ ] Connect Google account
- [ ] Connect Google Account. Then change the URL and connect that account. You should be able to claim the website.
- [ ] Set up Google Merchant Center (Connect existing account).
- [ ] Set up Google Merchant Center (Create a new account).
- [ ] The "next" button should not be enabled until all accounts are connected.
- [ ] Verify the UI: FAQ can expand; check that doc links and tooltips are working.
- [ ] Onboarding: Verify that you can navigate back using the menu at the top.

### Choose your audience
- [ ] The default language is preselected
- [ ] Select countries.
- [ ] Checking the "All countries" option hides the country select textbook.

### Configure your product listings
- [ ] The "Continue" button is disabled if no shipping time is entered on a simple shipping setup
- [ ] If the "My shipping settings are simple. I can manually estimate flat shipping rates" option is checked
	- [ ] The "Estimated shipping rates" field is displayed 
	- [ ] If the "Estimated shipping rates" field is 0, the "Free shipping for all orders" tag is displayed
	- [ ] If the "Estimated shipping rates" field is >0, the "I offer free shipping for orders over a certain price" field is displayed
	- [ ] If the "I offer free shipping for orders over a certain price" field is "Yes", the "Minimum order to qualify for free shipping" field is displayed
- [ ] If the "My shipping settings are complex. I will enter my shipping rates and times manually in Google Merchant Center" option is selected; both the shipping rate and Shipping time are hidden, and the "Continue" button is enabled

### Confirm store requirements

- [ ] Verify phone number
- [ ] Confirm Pre-Launch Checklist
- [ ] The "Complete setup" button is disabled until the Pre-Launch Checklist is checked and the Store address is valid
- [ ] Complete onboarding


After onboarding is complete:

- [ ] Navigate all Google Listings & Ads tabs (Reports, Product Feed, Settings) - The content loads with no errors or warnings

## Google Listings & Ads > Dashboard
- [ ] Navigate to Marketing -> Google Listing & Ads -> Dashboards 
- [ ] Edit free listings and make sure it can save successfully. 
- [ ] Create a campaign by clicking the "Add paid campaign" button and ensure the journey works.
	- [ ] The "Country select" field works; you can search and select countries.
	- [ ] The FAQ display and expand/collapse correctly.
	- [ ] The "Launch paid campaign" button is disabled until the "Daily average cost" field has been filled.
- [ ] Create an Ads campaign and confirm that the data is in Google Ads
- [ ] Edit an Ads campaign and confirm that the data is in Google Ads
- [ ] Disable a campaign from the "Programs" table and ensure the campaign has been paused in Google ads.
- [ ] Remove a campaign from the "Programs" table and ensure the campaign has been removed in Google ads.
- [ ] Filter dashboard by date range


## Google Listings & Ads > Reports
- [ ] Filter reports by data range.
### Programs tab
- [ ] Try some values in the "Show" field:
	- [ ] "Single program"
	- [ ] "Comparison" between 2 or more programs
#### Products tab
- [ ] Try some values in the "Show" field:
	- [ ] Single product
	- [ ] Comparison view between 2 or more products


## Google Listings & Ads > Product Feed
- [ ] Select a product in the "Product Feed" table and update the channel visibility
- [ ] Click on the pagination link on the Product table to ensure this works
- [ ] Click on the pagination link on the "Issues to resolve" table to ensure this works


## Google Listings & Ads > Settings
- [ ] Perform Phone number update
- [ ] Disconnect Google Ads only
- [ ] Disconnect all google accounts.
- [ ] Reconnect by going through the onboarding steps

## Sync Products
- [ ] Visit wp-admin/admin.php?page=connection-test-admin-page.
- [ ] Go to the "Product Sync" section (at bottom of the page) and tick the option async for `Sync All Products` and `Delete All Synced Products`.
- [ ] If you have products in Google MC try to delete them using `Delete All Synced Products`.
- [ ] Check that they are deleted in the Google MC (it can take some minutes).
- [ ] Sync the products again using `Sync All Products`.
- [ ] Check that the products have been synced again.
- [ ] Edit any synced product (change the title) and confirm that the changes are reflected in the Merchant Center.
