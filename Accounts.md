## Accounts

The following examples explain how the accounts functions can be utilised and what is available in the SDK.

### Supported functions

* Create New Accounts
* Retrieve Accounts (all, paginated, by ID, with 'where' clause)
* Update Accounts
* Delete Accounts

These functions are explained further below.

### Entity Helper

The entity helper that has been created for the accounts functions exists in the following place:

`client.core.accounts`

This helper contains the following functions:

* `newAccount(data[, options])`
* `getAccount(id[, modifiedAfter])`
* `getAccounts([options])`
* `deleteAccount(id)`
* `saveAccounts(accounts[, options])`

### Creating a new account

This code assumes you've already created a client using the xero-node sdk. 

```javascript

var data = {
    Code: '999',
    Name: 'My Bank Account',
    Type: 'BANK',
    BankAccountNumber: '062-021-0000000',
};

var accountObj = xeroClient.core.accounts.newAccount(data);

accountObj.save()
    .then(function(accounts) {
        //Account has been created 
        var myAccount = accounts.entities[0];
    })
    .catch(function(err) {
        //Some error occurred
    });
```

Some points to note with the code snippet above:

* The `.newAccount()` function doesn't actually make any API call to Xero.  It only creates an object according to the account schema that _can_ be saved using the `.save()` function at some point in future.
* The `.save()` function returns a promise that can be met using the `.then()` function, and rejections can be caught using the `.catch()` function.
* The promise that is returned by the `.save()` function contains a response object.  This has a bunch of information about the state of the response, but also contains an `entities` array.  This array is what actually contains the object that was just created. 
* For single object saving, this `entities` array should only ever contain one element, but some objects support a multiple object save and in this case the `entities` array will contain all of the objects that were created.

### Retrieving Accounts

This example shows how to retrieve all accounts.

```javascript

xeroClient.core.accounts.getAccounts()
   .then(function(accounts) {
      //We've got some accounts
      accounts.forEach(function(account){
         //do something useful
         console.log(account.Name);
      });
   })
```

* When using the getAccounts method, as no object is being saved there is no `entities` array.  Instead you are provided an array of account objects that you can use directly in your application.