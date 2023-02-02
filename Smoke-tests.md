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

### Choose your audience and product listings

- [ ] The default language is preselected
- [ ] Select countries.
- [ ] Checking the "All countries" option hides the country select textbook.
- [ ] If the "My shipping settings are simple. I can manually estimate flat shipping rates" option is checked
	- [ ] The "Estimated shipping rates" field is displayed 
	- [ ] If the "Estimated shipping rates" field is 0, the "Free shipping for all orders" tag is displayed
	- [ ] If the "Estimated shipping rates" field is >0, the "I offer free shipping for orders over a certain price" field is displayed
	- [ ] If the "I offer free shipping for orders over a certain price" field is "Yes", the "Minimum order to qualify for free shipping" field is displayed
- [ ] If the "My shipping settings are complex. I will enter my shipping rates and times manually in Google Merchant Center" option is selected; both the shipping rate and Shipping time are hidden, and the "Continue" button is enabled
- [ ] The "Continue" button is disabled if no shipping time is entered on a simple shipping setup

### Confirm store requirements

- [ ] Verify phone number
- [ ] Confirm Pre-Launch Checklist
- [ ] The "Continue" button is disabled until the Pre-Launch Checklist is checked and the Store address is valid

### Complete your campaign

- [ ] The number of syncable products in the Product feed status section is shown
- [ ] The ad previews automatically rotate and the bestselling product, shop name, shop URL, and shop logo are composited with the reviews if applicable
- [ ] Verify the UI: FAQ can expand
- [ ] Complete onboarding without setting up paid ads
- [ ] Clicking on "Create a paid ad campaign" can show Google Ads, Ads audience, and Set your budget sections; The audience and budget sections should be shown in disabled
- [ ] Connect an existing Google Ads account
- [ ] Disconnect Google Ads account
- [ ] Create a new Google Ads account and connect it
- [ ] After a Google Ads account is connected, the audience and budget sections should be shown in enabled, and the countries selected in step 2 should be preselected in ads audience
- [ ] Ads audience selector only allows selecting the same set of the countries selected in step 2
- [ ] Changing ads audience should also display the suggested budget range below according to the selected countries
- [ ] Setting different budget values lower or higher than the suggestion should also display or hide the corresponding tip below
- [ ] Before setting up the billing method, there should be a billing information card for opening Google's billing setting page by a button or an alternative link
   - [ ] Button should open the billing setting page via a pop-up window aligned to the center of the current browser window
   - [ ] Alternative link should open the billing setting page via a new browser tab
- [ ] After completing the billing setting and waiting for a while, the billing information card should change to a setup successful message.
- [ ] The "Complete setup" button is disabled if any paid ads setup is not yet completed
- [ ] Complete onboarding with paid ads

After onboarding is complete:

- [ ] Navigate all Google Listings & Ads tabs (Reports, Product Feed, Settings) - The content loads with no errors or warnings

## Google Listings & Ads > Dashboard

- [ ] Navigate to Marketing -> Google Listing & Ads -> Dashboards 
- [ ] Edit free listings and make sure it can save successfully.
- [ ] Go into Edit free listings page and click on the top left back button. It should bring you back to the Dashboard page.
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

### Products tab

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

## Sync Products with Google Merchant Center

Note that the following operations with Google MC can take some minutes.

The Mismatched URL will block product synchronization. To test this part in a local environment, please try making the following adjustments to the local env first:
1. Add this code snippet to *google-listings-and-ads.php* for skipping the URL matching check.
   ```php
   add_filter( 'woocommerce_gla_ready_for_syncing', '__return_true' );
   ```
1. Clear related transients from DB.
   ```sql
   DELETE FROM wp_options where option_name LIKE '%gla_url_matches%';
   ```

- [ ] Visit wp-admin/admin.php?page=connection-test-admin-page.
- [ ] Go to the "Product Sync" section (at bottom of the page) and tick the option async for `Sync All Products` and `Delete All Synced Products`.
- [ ] If you have products in Google MC try to delete them using `Delete All Synced Products`.
- [ ] Check that they are deleted in the Google MC.
- [ ] Sync the products again using `Sync All Products`.
- [ ] Check that the products have been synced again.
- [ ] Edit any synced product (change the title) and confirm that the changes are reflected in the Merchant Center.

## Gtag events

- [ ] Successfully run e2e tests in local env.
   - Currently, the `npm run start:hot` script would cause **gtag-events.js** to not be loaded. Please use `npm run dev` or `npm start` instead. See https://github.com/woocommerce/google-listings-and-ads/issues/1842

### (Optional) Test Gtag events manually

- [ ] Complete the onboarding of a Merchant and an Ads account.
- [ ] Check in the page source code to confirm that the events are being output on the page.
  - [ ] Visit a frontend page and confirm the global Gtag snippet is present (with comment "Global site tag").
  - [ ] Visit a frontend page and confirm the `page_view` event is present.
  - [ ] Visit a single product page and confirm the `view_item` event is present.
  - [ ] Visit the cart page (containing products) and confirm the `page_view` event is present with additional cart details.
  - [ ] Visit the order completed page and confirm the `conversion` and `purchase` events are present.
- [ ] Check if a request is sent to `https://www.google.com/pagead` with the `add_to_cart` event.
  - [ ] Check the request when adding to cart from a single product page.
  - [ ] Check the request when adding a related product to cart from a single product page.
  - [ ] Check the request when adding to cart from a regular shop page.
  - [ ] Check the request when adding to cart from a block shop page (All Products Block).
- [ ] Confirm tracking parameters show up in Google Ads account (can be delayed up to 24 hours).
  - [ ] Go to the [Ads dashboard](https://ads.google.com/).
  - [ ] Go to Settings > Audience Manager
  - [ ] In the left sidebar go to "Your data sources" and then click "Details" on the "Google Ads tag" card. 
![image](https://user-images.githubusercontent.com/11388669/172356310-013d23ae-cf84-4412-9d81-3947d9b5623c.png)
  - [ ] Confirm the parameters are included and there are no issues showing up.

## Google connection between multiple sites

Note that this test requires to set up one local WooCommerce Connect Server and two WP sites that using the same Google account in GLA plugin.

### Individual refresh tokens

- Set up one WC Connect Server and two WP sites locally
    - Note that the two sites should be using public domains.
- Connect GLA using the same Google account in both sites.
    - The consent screen should appears on both sites. Like this:
    - <img width="451" alt="Screenshot 2023-01-17 at 16 27 27" src="https://user-images.githubusercontent.com/914406/212847914-ebdea1b2-43b7-4e71-b6c9-856edc542472.png">
    - Note the slight difference of the consent screen for the second site which connects to Google. But we will get the individual refresh token anyway.
- Check the table `wcc_token`, each site should have their own refresh token in `refresh_token` column.
- In table `wcc_token`, modify the `token_expires` column for both sites to make the access token expired.
- Go to both sites' GLA settings page and reload the page, it's showing connected.
- In table `wcc_token`, the columns `access_token` and `token_expires` have been updated.

### Disconnect one site does not affect the other site

- Disconnect site A from its GLA settings page. (Or using connection test page to disconnect Google)
- From the database site A's record should be removed in `wcc_token` table.
- Site B should be still connected and functioning normally.
- Reconnect site A and site A should work normally, its tokens should be stored in `wcc_token` table again.