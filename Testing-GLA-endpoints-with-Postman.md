Notice you can use [this guide](https://github.com/woocommerce/google-listings-and-ads/wiki/Hack-for-working-locally-with-APIs) (the 3 first filters) instead of steps 2and 4 

## 1. Create a free account and Install [Postman](https://www.postman.com/)

## 2. Getting the `cookie` as well as `x-wp-nonce`

This is necessary for auth purposes since postman is not using Wordpress at all. For getting both fields you should just enter into Google Listing and Ads dashboard for example, and then inspect some network call in order to get the fields. 

<img width="1792" alt="Screenshot 2022-05-06 at 11 29 15" src="https://user-images.githubusercontent.com/5908855/167087369-38f77a9d-ce81-4d87-a27e-c95be0067125.png">

You can right click with the mouse over the field and select "copy value"

<img width="448" alt="Screenshot 2022-05-06 at 11 31 57" src="https://user-images.githubusercontent.com/5908855/167087455-c441082c-0d4e-4743-ad56-d2597772db0f.png">

## 3. Create the request in Postman

Open Postman and create a new request. The url is like

http://localdomain.test/wp-json/wc/gla/route-to-test

For example if my domain is https://ab11-94-43-39-97.ngrok.io and the route is `mc/review` I should write

https://ab11-94-43-39-97.ngrok.io/wp-json/wc/gla/mc/review

## 4. Paste the `cookie` and `x-wp-nonce` in Postman

Go to headers tab and create the next fields:

Field name: cookie
Field value: cookie value you copied in step 2

Field name: x-wp-nonce
Field value:  x-wp-nonce value you copied in step 2

<img width="1234" alt="Screenshot 2022-05-06 at 11 33 59" src="https://user-images.githubusercontent.com/5908855/167088484-b337a554-728f-4616-8f21-645662625972.png">

## 5. Run the request