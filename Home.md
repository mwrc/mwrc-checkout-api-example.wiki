##MWRC Checkout API

### Introduction
Welcome to the MWRC Checkout API documenation.

The MWRC Checkout API allows you to create a shopping cart within the MWRC platform and finalize that order with customer billing information in a programmatic way using conventional HTTP requests. The endpoints allow you to easily make calls to retrieve information or to execute actions.

All of the functionality that you are familiar with in the MWRC checkout process is available through this API, allowing you to create a robust shopping experience using the MWRC back-end.

###Format
All API responses will be in JSON format unless there is nothing to return. If that is the case, only an HTTP status code will be returned.

###Config
There is a configuration file that can be seen here: [config.inc.php] (https://github.com/mwrc/mwrc-checkout-api-example/blob/master/includes/config.inc.php). Removing `devel2` from the URL endpoints will connect to the live server.

###API Endpoints
* [View Shopping Cart] (/mwrc/mwrc-checkout-api/wiki/View-Shopping-Cart)
 * `http://[RETAILER-SUBDOMAIN].mwrc.net/services/cart.php?action=view`
* [Create Shopping Cart] (/mwrc/mwrc-checkout-api/wiki/Create-Shopping-Cart) 
 * `https://[RETAILER-SUBDOMAIN].mwrc.net/services/cart.php?action=create`
* [Place Order] (/mwrc/mwrc-checkout-api/wiki/Place-Order) 
 * `https://[RETAILER-SUBDOMAIN].mwrc.net/services/cart.php?action=checkout`