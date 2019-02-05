## Please note that this wiki has been deprecated - All our documentation and FAQs are now located in our Open Collective Docs.

## No longer in use 

First you need to setup a business account in your country. For the US, go to https://www.paypal.com/us/webapps/mpp/account-selection.

When you are done with the process, you need to create api keys that we will securely store in our database.

You should be able to access your developer account now: https://developer.paypal.com/developer/applications/

![guide](https://cloud.githubusercontent.com/assets/1458008/14116970/52d5c79e-f5da-11e5-8228-c44445757974.png)

Then send us an email with your PayPal account email address, clientId and secret for both the Sandbox and Live environment (see the toggle button top right on the last screen to switch between the two environments).

Finally, add the credentials to a new connected account row that will be linked to the host.

```js
{
      provider: 'paypal',
      clientId: 'xxx',
      secret: 'xxx'
}

```