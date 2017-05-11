# Payments

### Payments aids in the management of in-app payments, acting as a proxy for the modules exposing a single API for both Android and iOS - [Documentation](http://trimethyl.github.io/trimethyl/module-http.html). 

> All methods return Promises.

## App Store products

You need to create the products in iTunesconnect and Android developer console to be able to use/test this module. Make sure to test it using the sandbox environment

## Methods

### `setup`

Initialises payments and checks whether the device is enabled to make purchases or not.

```javascript
var Pay = require('T/payments');

Pay.setup()
.then(function() {
    // You can make purchases
})
.catch(function() {
    // Error. Device not enabled
}) 
```
> It is advisable to call `setup` only once

### `getProducts`

**arguments**

argument | type | description | optional | os
--- | ---| --- | ---- | ----
products | array | Array of product ids | for android | ios, android
subProducts | array | Array of related products | for android | android only

Returns list of products available for purchase

```javascript
Pay.getProducts(["com.caffeina.product1", "com.caffeina.subscription"])
.then(function(products) {
    // products here
})
.catch(function() {
    // Error
}) 
```
### `getProduct`

**arguments**

argument | type | description | optional | os
--- | ---| --- | ---- | ----
product | string | product id | required | ios, android
subProduct | array | array of related products | optional | android only

Returns details of the queried product

```javascript
Pay.getProduct("com.caffeina.product1")
.then(function(details) {
    // details here
})
.catch(function() {
    // Error
}) 
```

### `getPurchase`

**arguments**

argument | type | description | optional | os
--- | ---| --- | ---- | ----
product | string | product id | required | ios, android

Returns details of a purchase for a specific product id

```javascript
Pay.getPurchase("com.caffeina.product1")
.then(function(details) {
    // details here
})
.catch(function() {
    // Error
}) 
```

### `restorePurchases`

Makes a request to the store to get all the items, the user has already purchased before.

> Suggested to be a button as this may require the user to enter their password.

> On **Android** it will return `Pay.getProducts()`

```javascript
Pay.restorePurchases()
.then(function(e) {
    // details here
    // IOS, e is the store response
    // Android, e is the list of products
})
.catch(function() {
    // Error
}) 
```

### `purchase`

**arguments**

argument | type | description | optional | os
--- | ---| --- | ---- | ----
product | string | product id | required | ios, android
opt | object | detailed below | required | ios, android

**opt**

key | type | description | optional | os
--- | ---| --- | ---- | ----
data | object | custom data you want to associate to the purchase, may be the user id | optional | ios, android
type | string | one of ["inapp", "subscription"] | required | android only

Tries to make a purchase for the given product id

```javascript
Pay.purchase("com.caffeina.product1", {})
.then(function(details) {
    // details here
})
.catch(function() {
    // Error
}) 
```
## Dependencies

Modules:

* `ti.storekit` | iOS
* `ti.inappbilling` | Android

Trimethyl

* `ext/Q` | Promises
* `util` | Utilities
