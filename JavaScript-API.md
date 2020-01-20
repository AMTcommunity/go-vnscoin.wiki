<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Web3 JavaScript app API for 0.2x.x](#web3-javascript-app-api-for-02xx)
  - [Getting Started](#getting-started)
    - [Using callbacks](#using-callbacks)
    - [Batch requests](#batch-requests)
    - [A note on big numbers in web3.js](#a-note-on-big-numbers-in-web3js)
  - [Web3.js API Reference](#web3js-api-reference)
      - [web3](#web3)
        - [Example](#example)
      - [web3.version.api](#web3versionapi)
        - [Returns](#returns)
        - [Example](#example-1)        
      - [web3.version.node](#web3versionnode)
        - [Returns](#returns-1)
        - [Example](#example-2)
      - [web3.version.network](#web3versionnetwork)
        - [Returns](#returns-2)
        - [Example](#example-3)
      - [web3.version.vnscoin](#web3versionvnscoin)
        - [Returns](#returns-3)
        - [Example](#example-4)
      
      - [web3.isConnected](#web3isconnected)
        - [Parameters](#parameters)
        - [Returns](#returns-4)
        - [Example](#example-5)
      - [web3.setProvider](#web3setprovider)
        - [Parameters](#parameters-1)
        - [Returns](#returns-5)
        - [Example](#example-6)
      - [web3.currentProvider](#web3currentprovider)
        - [Returns](#returns-6)
        - [Example](#example-7)
      - [web3.reset](#web3reset)
        - [Parameters](#parameters-2)
        - [Returns](#returns-7)
        - [Example](#example-8)
      - [web3.sha3](#web3sha3)
        - [Parameters](#parameters-3)
        - [Returns](#returns-8)
        - [Example](#example-9)
      - [web3.toHex](#web3tohex)    
        - [Parameters](#parameters-4)
        - [Returns](#returns-9)
        - [Example](#example-10)
      - [web3.toAscii](#web3toAscii)
        - [Parameters](#parameters-5)
        - [Returns](#returns-10)
        - [Example](#example-11)
      - [web3.fromAscii](#web3fromascii)
        - [Parameters](#parameters-6)
        - [Returns](#returns-11)
        - [Example](#example-12)
      - [web3.toDecimal](#web3toDecimal)
        - [Parameters](#parameters-7)
        - [Returns](#returns-12)
        - [Example](#example-13)
      - [web3.fromDecimal](#web3fromdecimal)
        - [Parameters](#parameters-8)
        - [Returns](#returns-13)
        - [Example](#example-14)
      - [web3.fromWei](#web3fromWei)
        - [Parameters](#parameters-9)
        - [Returns](#returns-14)
        - [Example](#example-15)
      - [web3.toWei](#web3towei)
        - [Parameters](#parameters-10)
        - [Returns](#returns-15)
        - [Example](#example-16)      
      - [web3.toBigNumber](#web3toBigNumber)
        - [Parameters](#parameters-11)
        - [Returns](#returns-16)
        - [Example](#example-17)
      - [web3.isAddress](#web3isaddress)
        - [Parameters](#parameters-12)
        - [Returns](#returns-17)
        - [Example](#example-18)

    - [web3.vns](#web3vns)
        - [Example](#example-19)
      - [web3.vns.defaultAccount](#web3vnsdefaultaccount)
        - [Returns](#returns-18)
        - [Example](#example-20) 
      - [web3.vns.defaultBlock](#web3vnsdefaultBlock)
        - [Returns](#returns-19)
        - [Example](#example-21)             
      - [web3.vns.syncing](#web3vnssyncing) 
        - [Returns](#returns-20)
        - [Example](#example-22)  
      - [web3.vns.isSyncing](#web3vnsisSyncing)
        - [Returns](#returns-21)
        - [Example](#example-23)  
                  
      - [web3.vns.coinbase](#web3vnscoinbase)
        - [Returns](#returns-22)
        - [Example](#example-24)
      - [web3.vns.mining](#web3vnsmining)
        - [Returns](#returns-23)
        - [Example](#example-25)
      - [web3.vns.hashrate](#web3vnshashrate)
        - [Returns](#returns-24)
        - [Example](#example-26)
      - [web3.vns.gasPrice](#web3vnsgasprice)
        - [Returns](#returns-25)
        - [Example](#example-27)
      - [web3.vns.accounts](#web3vnsaccounts)
        - [Returns](#returns-26)
        - [Example](#example-28)
      - [web3.vns.blockNumber](#web3vnsblocknumber)
        - [Returns](#returns-27)
        - [Example](#example-29)
      - [web3.vns.register](#web3vnsregister)
        
      - [web3.vns.getBalance](#web3vnsgetbalance)
        - [Parameters](#parameters-13)
        - [Returns](#returns-28)
        - [Example](#example-30) 
      - [web3.vns.getStorageAt](#web3vnsgetStorageAt)
        - [Parameters](#parameters-14)
        - [Returns](#returns-29)
        - [Example](#example-31)      
      - [web3.vns.getCode](#web3vnsgetcode)
        - [Parameters](#parameters-15)
        - [Returns](#returns-30)
        - [Example](#example-32) 
      - [web3.vns.getBlock](#web3vnsgetBlock)
        - [Parameters](#parameters-16)
        - [Returns](#returns-31)
        - [Example](#example-33)
      - [web3.vns.getBlockTransactionCount](#web3vnsgetblocktransactioncount)
        - [Parameters](#parameters-17)
        - [Returns](#returns-32)
        - [Example](#example-34) 
      - [web3.vns.getUncle](#web3vnsgetUncle)
        - [Parameters](#parameters-18)
        - [Returns](#returns-33)
        - [Example](#example-35)             
      - [web3.vns.getTransaction](#web3vnsgettransaction)
        - [Parameters](#parameters-19)
        - [Returns](#returns-34)
        - [Example](#example-36) 
      - [web3.vns.getTransactionFromBlock](#web3vnsgetTransactionFromBlock)
        - [Parameters](#parameters-20)
        - [Returns](#returns-35)
        - [Example](#example-37)        
      - [web3.vns.getTransactionReceipt](#web3vnsgetTransactionReceipt)
        - [Parameters](#parameters-21)
        - [Returns](#returns-36)
        - [Example](#example-38)               
      - [web3.vns.getTransactionCount](#web3vnsgettransactioncount)
        - [Parameters](#parameters-22)
        - [Returns](#returns-37)
        - [Example](#example-39)       
      - [web3.vns.sendRawTransaction](#web3vnssendrawtransaction)
        - [Parameters](#parameters-23)
        - [Returns](#returns-38)
        - [Example](#example-40)        
      - [web3.vns.call](#web3vnscall)
        - [Parameters](#parameters-24)
        - [Returns](#returns-39)
        - [Example](#example-41)         
      - [web3.vns.estimateGas](#web3vnsestimateGas)
        - [Parameters](#parameters-25)
        - [Returns](#returns-40)
        - [Example](#example-42)        
      - [web3.vns.filter](#web3vnsfilter)
        - [Parameters](#parameters-26)
        - [Returns](#returns-41)       
        - [Example](#example-43)
      - [web3.vns.contract](#webvnscontract)
        - [Parameters](#parameters-27)
        - [Returns](#returns-42)
        - [Example](#example-44)         
      - [Contract Methods](#contract-methods)
        - [Parameters](#parameters-28)
        - [Returns](#returns-43)
        - [Example](#example-45)
      - [Contract Events](#contract-events)
        - [Parameters](#parameters-29)
        - [Callback return](#callback-return)
        - [Example](#example-46)
      - [Contract allEvents](#contract-allEvents)
         - [Parameters](#parameters-30)
         - [Callback return](#callback-return-1)
         - [Example](#example-47)              
      - [web3.vns.namereg](#web3vnsnamereg) 
      - [web3.vns.sign](#web3vnssign)
        - [Parameters](#parameters-31)
        - [Returns](#returns-44)
        - [Example](#example-48)  
      - [web3.vns.sendTransaction](#web3vnssendTransaction)
        - [Parameters](#parameters-32)
        - [Returns](#returns-45)
        - [Example](#example-49)                    
        
    - [personal](#personal)
        - [personal.newAccount](#personalnewAccount)
             - [Parameters](#parameters-33)
             - [Returns](#returns-46)
             - [Example](#example-50)
        - [personal.listAccounts](#personallistAccounts)
        - [personal.getListAccounts](#personalgetListAccounts)
             - [Returns](#returns-47)
             - [Example](#example-51)
        - [personal.listWallets](#personallistWallets)
        - [personal.getListWallets](#personalgetListWallets)
             - [Returns](#returns-48)
             - [Example](#example-52)
        - [personal.unlockAccount](#personalunlockAccount)
             - [Parameters](#parameters-34)
             - [Returns](#returns-49)
             - [Example](#example-53)
        - [personal.lockAccount](#personallockAccount)
             - [Parameters](#parameters-35)
             - [Returns](#returns-50)
             - [Example](#example-54)
        - [personal.importRawKey](#personalimportRawKey)
             - [Parameters](#parameters-36)
             - [Returns](#returns-51)
             - [Example](#example-55)
        - [personal.sendTransaction](#personalsendTransaction)
             - [Parameters](#parameters-37)
             - [Returns](#returns-52)
             - [Example](#example-56)
        
        - [personal.sign](#personalsign)
             - [Parameters](#parameters-38)
             - [Returns](#returns-53)
             - [Example](#example-57)
        
        - [personal.signTransaction](#personalsignTransaction)
             - [Parameters](#parameters-39)
             - [Returns](#returns-54)
             - [Example](#example-58)
        
        - [personal.ecRecover](#personalecRecover)
             - [Parameters](#parameters-40)
             - [Returns](#returns-55)
             - [Example](#example-59)
        
        - [personal.openWallet](#personalopenWallet)
             - [Parameters](#parameters-41)
             - [Returns](#returns-56)
             - [Example](#example-60) 
                                                                                                                                                                     
    - [web3.shh](#web3shh)
        - [Example](#example-61)
      - [web3.shh.filter](#web3shhfilter)
        - [Parameters](#parameters-42)
      - [web3.vns.iban.fromAddress](#web3vnsibanfromaddress)
      - [web3.vns.iban.fromBban](#web3vnsibanfrombban)
      - [web3.vns.iban.createIndirect](#web3vnsibancreateindirect)
      - [web3.vns.iban.isValid](#web3vnsibanisvalid)
      - [web3.vns.iban.isDirect](#web3vnsibanisdirect)
      - [web3.vns.iban.isIndirect](#web3vnsibanisindirect)
      - [web3.vns.iban.checksum](#web3vnsibanchecksum)
      - [web3.vns.iban.institution](#web3vnsibaninstitution)
      - [web3.vns.iban.client](#web3vnsibanclient)
      - [web3.vns.iban.address](#web3vnsibanaddress)
      - [web3.vns.iban.toString](#web3vnsibantostring)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
 # Web3 JavaScript app API for 0.2x.x
 **NOTE: These docs are for web3.js version 0.2x.x. If you’re using web3.js 1.0 please refer to [this documentation](http://web3js.readthedocs.io/en/1.0/index.html).**
 To make your app work on Vnscoin, you can use the `web3` object provided by the [web3.js library](https://github.com/Vnscoin/web3.js). Under the hood it communicates to a local node through [RPC calls](https://github.com/AMTcommunity/go-vnscoin/wiki/JSON-RPC). web3.js works with any Vnscoin node which exposes an RPC layer.
 `web3` contains the `vns` object - `web3.vns` (for specifically Vnscoin blockchain interactions) and the `shh` object - `web3.shh` (for Whisper interaction). Over time we'll introduce other objects for each of the other web3 protocols. Working  [examples can be found here](https://github.com/Vnscoin/web3.js/tree/master/example).
 If you want to look at some more sophisticated examples using web3.js check out these [useful app patterns].
 ## Getting Started
 * [Adding web3](#adding-web3)
* [Using Callbacks](#using-callbacks)
* [Batch requests](#batch-requests)
* [A note on big numbers in web3.js](#a-note-on-big-numbers-in-web3js)
* [-> API Reference](#web3js-api-reference)
 ### Adding web3
 First you need to get web3.js into your project. This can be done using the following methods:
 - npm: `npm install web3`  

Then you need to create a web3 instance, setting a provider.
To make sure you don't overwrite the already set provider when in mist, check first if the web3 is available:
 ```js
if (typeof web3 !== 'undefined') {
  web3 = new Web3(web3.currentProvider);
} else {
  // set the provider you want from Web3.providers
  web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8585"));
}
```
 After that you can use the [API](web3js-api-reference) of the `web3` object.
 ### Using callbacks
 As this API is designed to work with a local RPC node, all its functions use synchronous HTTP requests by default.
 If you want to make an asynchronous request, you can pass an optional callback as the last parameter to most functions.
All callbacks are using an [error first callback](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/) style:
 ```js
web3.vns.getBlock(48, function(error, result){
    if(!error)
        console.log(JSON.stringify(result));
    else
        console.error(error);
})
```
 ### Batch requests
 Batch requests allow queuing up requests and processing them at once.
 **Note** Batch requests are not faster! In fact making many requests at once will in some cases be faster, as requests are processed asynchronously. Batch requests are mainly useful to ensure the serial processing of requests.
 ```js
var batch = web3.createBatch();
batch.add(web3.vns.getBalance.request('0x0000000000000000000000000000000000000000', 'latest', callback));
batch.add(web3.vns.contract(abi).at(address).balance.request(address, callback2));
batch.execute();
```
 ### A note on big numbers in web3.js
 You will always get a BigNumber object for number values as JavaScript is not able to handle big numbers correctly.
Look at the following examples:
 ```js
"101010100324325345346456456456456456456"
// "101010100324325345346456456456456456456"
101010100324325345346456456456456456456
// 1.0101010032432535e+38
```
 web3.js depends on the [BigNumber Library](https://github.com/MikeMcl/bignumber.js/) and adds it automatically.
 ```js
var balance = new BigNumber('131242344353464564564574574567456');
// or var balance = web3.vns.getBalance(someAddress);
 balance.plus(11).toString(10); // toString(10) converts it to a number string
// "131242344353464564564574574567467"
```
 The next example wouldn't work as we have more than 20 floating points, therefore it is recommended to always keep your balance in *wei* and only transform it to other units when presenting to the user:
```js
var balance = new BigNumber('13124.234435346456466666457455567456');
 balance.plus(11).toString(10); // toString(10) converts it to a number string, but can only show upto 20 digits
// "13135.23443534645646666646" // your number will be truncated after the 20th digit
```
 ## Web3.js API Reference
 * [web3](#web3)
  * [version](#web3versionapi)
     * [api](#web3versionapi)
     * [node/getNode](#web3versionnode)
     * [network/getNetwork](#web3versionnetwork)
     * [vnscoin/getVnscoin](#web3versionvnscoin)
     * [whisper/getWhisper](#web3versionwhisper)
  * [isConnected()](#web3isconnected)
  * [setProvider(provider)](#web3setprovider)
  * [currentProvider](#web3currentprovider)
  * [reset()](#web3reset)
  * [sha3(string, options)](#web3sha3)
  * [toHex(stringOrNumber)](#web3tohex)
  * [toAscii(hexString)](#web3toascii)
  * [fromAscii(textString)](#web3fromascii)
  * [toDecimal(hexString)](#web3todecimal)
  * [fromDecimal(number)](#web3fromdecimal)
  * [fromWei(numberStringOrBigNumber, unit)](#web3fromwei)
  * [toWei(numberStringOrBigNumber, unit)](#web3towei)
  * [toBigNumber(numberOrHexString)](#web3tobignumber)
  * [isAddress(hexString)](#web3isaddress)
  * [net](#web3net)
    * [listening/getListening](#web3netlistening)
    * [peerCount/getPeerCount](#web3netpeercount)
  * [vns](#web3vns)
    * [defaultAccount](#web3vnsdefaultaccount)
    * [defaultBlock](#web3vnsdefaultblock)
    * [syncing/getSyncing](#web3vnssyncing)
    * [isSyncing](#web3vnsissyncing)
    * [coinbase/getCoinbase](#web3vnscoinbase)
    * [hashrate/getHashrate](#web3vnshashrate)
    * [gasPrice/getGasPrice](#web3vnsgasprice)
    * [accounts/getAccounts](#web3vnsaccounts)
    * [mining/getMining](#web3vnsmining)
    * [blockNumber/getBlockNumber](#web3vnsblocknumber)
    * [register(hexString)](#web3vnsregister) (Not implemented yet)
    * [unRegister(hexString)](#web3vnsunregister) (Not implemented yet)
    * [getBalance(address)](#web3vnsgetbalance)
    * [getStorageAt(address, position)](#web3vnsgetstorageat)
    * [getCode(address)](#web3vnsgetcode)
    * [getBlock(hash/number)](#web3vnsgetblock)
    * [getBlockTransactionCount(hash/number)](#web3vnsgetblocktransactioncount)
    * [getUncle(hash/number)](#web3vnsgetuncle)
    * [getBlockUncleCount(hash/number)](#web3vnsgetblockunclecount)
    * [getTransaction(hash)](#web3vnsgettransaction)
    * [getTransactionFromBlock(hashOrNumber, indexNumber)](#web3vnsgettransactionfromblock)
    * [getTransactionReceipt(hash)](#web3vnsgettransactionreceipt)
    * [getTransactionCount(address)](#web3vnsgettransactioncount)
    * [sendTransaction(object)](#web3vnssendtransaction)
    * [sendRawTransaction(object)](#web3vnssendrawtransaction)
    * [sign(object)](#web3vnssign)
    * [call(object)](#web3vnscall)
    * [estimateGas(object)](#web3vnsestimategas)
    * [filter(array (, options) )](#web3vnsfilter)
        - [watch(callback)](#web3vnsfilter)
        - [stopWatching(callback)](#web3vnsfilter)
        - [get()](#web3vnsfilter)
    * [Contract(abiArray)](#web3vnscontract)
    * [contract.myMethod()](#contract-methods)
    * [contract.myEvent()](#contract-events)
    * [contract.allEvents()](#contract-allevents)
    
    * [namereg](#web3vnsnamereg)
    * [sendIBANTransaction](#web3vnssendibantransaction)
    * [iban](#web3vnsiban)
      * [fromAddress](#web3vnsibanfromaddress)
      * [fromBban](#web3vnsibanfrombban)
      * [createIndirect](#web3vnsibancreateindirect)
      * [isValid](#web3vnsibanisvalid)
      * [isDirect](#web3vnsibanisdirect)
      * [isIndirect](#web3vnsibanisindirect)
      * [checksum](#web3vnsibanchecksum)
      * [institution](#web3vnsibaninstitution)
      * [client](#web3vnsibanclient)
      * [address](#web3vnsibanaddress)
      * [toString](#web3vnsibantostring)
 
  * [shh](#web3shh)
    
    * [filter(object/string)](#web3shhfilter)
      * [watch(callback)](#web3shhfilter)
      * [stopWatching(callback)](#web3shhfilter)
      * [get(callback)](#web3shhfilter)
 ### Usage
 #### web3
The `web3` object provides all methods.
 ##### Example
 ```js
var Web3 = require('web3');
// create an instance of web3 using the HTTP provider.
// NOTE in mist web3 is already available, so check first if it's available before instantiating
var web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8585"));
```
 ###### Example using HTTP Basic Authentication
```js
var Web3 = require('web3');
var web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8585", 0, BasicAuthUsername, BasicAuthPassword));
//Note: HttpProvider takes 4 arguments (host, timeout, user, password)
```
 ***
 #### web3.version.api
 ```js
web3.version.api
```
 ##### Returns
 `String` - The vnscoin js api version.
 ##### Example
 ```js
var version = web3.version.api;
console.log(version); // "0.2.1"
```
 ***
 #### web3.version.node
     web3.version.node
    // or async
    web3.version.getNode(callback(error, result){ ... })
 ##### Returns
 `String` - The client/node version.
 ##### Example
 ```js
var version = web3.version.node;
console.log(version); // "Gvns/v2.0.1-unstable-425c18d3/linux-amd64/go1.9.3"
```
 ***
 #### web3.version.network
     web3.version.network
    // or async
    web3.version.getNetwork(callback(error, result){ ... })
 ##### Returns
 `String` - The network protocol version.
 ##### Example
 ```js
var version = web3.version.network;
console.log(version); // 1314595
```
 ***
 #### web3.version.vnscoin
     web3.version.vnscoin
    // or async
    web3.version.getVnscoin(callback(error, result){ ... })
 ##### Returns
 `String` - The vnscoin protocol version.
 ##### Example
 ```js
var version = web3.version.vnscoin;
console.log(version); // 63
```
 ***
#### web3.isConnected
     web3.isConnected()
 Should be called to check if a connection to a node exists
 ##### Parameters
none
 ##### Returns
 `Boolean`
 ##### Example
 ```js
if(!web3.isConnected()) {
  
   // show some dialog to ask the user to start a node
 } else {
 
   // start web3 filters, calls, etc
  
}
```
 ***
 #### web3.setProvider
     web3.setProvider(provider)
 Should be called to set provider.
 ##### Parameters
none
 ##### Returns
 `undefined`
 ##### Example
 ```js
web3.setProvider(new web3.providers.HttpProvider('http://localhost:8585'));
```
 ***
 #### web3.currentProvider
     web3.currentProvider
 Will contain the current provider, if one is set. This can be used to check if mist etc. has set already a provider.
 ##### Returns
 `Object` - The provider set or `null`;
 ##### Example
 ```js
// Check if mist etc. already set a provider
if(!web3.currentProvider) {web3.setProvider(new web3.providers.HttpProvider("http://localhost:8585"));}
    
 ```
 ***
 #### web3.reset
     web3.reset(keepIsSyncing)
 Should be called to reset state of web3. Resets everything except manager. Uninstalls all filters. Stops polling.
 ##### Parameters
 1. `Boolean` - If `true` it will uninstall all filters, but will keep the [web3.vns.isSyncing()](#web3vnsissyncing) polls
 ##### Returns
 `undefined`
 ##### Example
 ```js
web3.reset();
```
***
 #### web3.sha3
     web3.sha3(string [, options])
 ##### Parameters
 1. `String` - The string to hash using the Keccak-256 SHA3 algorithm
1. `Object` - (optional) Set `encoding` to `hex` if the string to hash is encoded in hex. A leading `0x` will be automatically ignored.
 ##### Returns
 `String` - The Keccak-256 SHA3 of the given data.
 ##### Example
 ```js
var hash = web3.sha3("Some string to be hashed");
console.log(hash); // "0xed973b234cf2238052c9ac87072c71bcf33abc1bbd721018e0cca448ef79b379"
 var hashOfHash = web3.sha3(hash, {encoding: 'hex'});
console.log(hashOfHash); // "0x85dd39c91a64167ba20732b228251e67caed1462d4bcf036af88dc6856d0fdcc"
```
 ***
 #### web3.toHex
     web3.toHex(mixed);
 
Converts any value into HEX.
 ##### Parameters
 1. `String|Number|Object|Array|BigNumber` - The value to parse to HEX. If its an object or array it will be `JSON.stringify` first. If its a BigNumber it will make it the HEX value of a number.
 ##### Returns
 `String` - The hex string of `mixed`.
 ##### Example
 ```js
var str = web3.toHex({test: 'test'});
console.log(str); // '0x7b2274657374223a2274657374227d'
```
 ***
 #### web3.toAscii
     web3.toAscii(hexString);
 Converts a HEX string into a ASCII string.
 ##### Parameters
 1. `String` - A HEX string to be converted to ascii.
 ##### Returns
 `String` - An ASCII string made from the given `hexString`.
 ##### Example
 ```js
var str = web3.toAscii("0x766e73636f696e00000000000000000000000000000000000000000000000000");
console.log(str); // "vnscoin"
```

 ***
 #### web3.fromAscii
     web3.fromAscii(string);
 Converts any ASCII string to a HEX string.
 ##### Parameters
 1. `String` - An ASCII string to be converted to HEX.
 ##### Returns
 `String` - The converted HEX string.
 ##### Example
 ```js
var str = web3.fromAscii('vnscoin');
console.log(str); // "0x766e73636f696e"
```
 ***
 #### web3.toDecimal
     web3.toDecimal(hexString);
 Converts a HEX string to its number representation.
 ##### Parameters
 1. `String` - A HEX string to be converted to a number.
 ##### Returns
 `Number` - The number representing the data `hexString`.
 ##### Example
 ```js
var number = web3.toDecimal('0x15');
console.log(number); // 21
```
 ***
 #### web3.fromDecimal
     web3.fromDecimal(number);
 Converts a number or number string to its HEX representation.
 ##### Parameters
 1. `Number|String` - A number to be converted to a HEX string.
 ##### Returns
 `String` - The HEX string representing of the given `number`.
 ##### Example
 ```js
var value = web3.fromDecimal('21');
console.log(value); // "0x15"
```
 ***
 #### web3.fromWei
     web3.fromWei(number, unit)
 Converts a number of wei into the following vnscoin units:
 - `Gwei`
- `Kwei`
- `Mwei`/`babbage`/`vnser`/`femtovnser`
- `vnser`
- `finney`/`gvnser`/grand/`gwei`
- `kvnser`/`kwei`/`lovelace`/`mvnser`/`micro`
- `microvnser`/`milli`/`millivnser`
- `mwei`/`nano`/`nanovnser`
- `novnser`
- `picovnser`/`shannon`
- `szabo`
- `tvnser`
- `wei`
 ##### Parameters
 1. `Number|String|BigNumber` - A number or BigNumber instance.
2. `String` - One of the above vnser units.
 ##### Returns
 `String|BigNumber` - Either a number string, or a BigNumber instance, depending on the given `number` parameter.
 ##### Example
 ```js
var value = web3.fromWei('21000000000000', 'finney');
console.log(value); // "0.021"
```
 ***
 #### web3.toWei
     web3.toWei(number, unit)
 Converts an Vnscoin unit into wei. Possible units are:
 - `kwei`/`ada`
- `mwei`/`babbage`
- `gwei`/`shannon`
- `szabo`
- `finney`
- `vnser`
- `kvnser`/`grand`/`einstein`
- `mvnser`
- `gvnser`
- `tvnser`
 ##### Parameters
 1. `Number|String|BigNumber` - A number or BigNumber instance.
2. `String` - One of the above vnser units.
 ##### Returns
 `String|BigNumber` - Either a number string, or a BigNumber instance, depending on the given `number` parameter.
 ##### Example
 ```js
var value = web3.toWei('1', 'vnser');
console.log(value); // "1000000000000000000"
```
 ***
 #### web3.toBigNumber
     web3.toBigNumber(numberOrHexString);
 Converts a given number into a BigNumber instance.
 See the [note on BigNumber](#a-note-on-big-numbers-in-web3js).
 ##### Parameters
 1. `Number|String` - A number, number string or HEX string of a number.
 ##### Returns
 `BigNumber` - A BigNumber instance representing the given value.
 ##### Example
 ```js
var value = web3.toBigNumber('200000000000000000000001');
console.log(value); // instanceOf BigNumber
console.log(value.toNumber()); // 2.0000000000000002e+23
console.log(value.toString(10)); // '200000000000000000000001'
```
 ***
 #### web3.isAddress
     web3.isAddress(HexString);
 Checks if the given string is an address.
 ##### Parameters
 1. `String` - A HEX string.
 ##### Returns
 `Boolean` - `false` if it's not on a valid address format. Returns `true` if it's an all lowercase or all uppercase valid address. If it's a mixed case address, it checks using `web3.isChecksumAddress()`.
 ##### Example
 ```js
var isAddress = web3.isAddress("0x8888f1f195afa192cfee860698584c030f4c9db1");
console.log(isAddress); // true
```
 ***
 
 ### web3.vns
 Contains the Vnscoin blockchain related methods.
 ##### Example
 ```js
var vns = web3.vns;
```
 ***
 #### web3.vns.defaultAccount
     web3.vns.defaultAccount
 This default address is used for the following methods (optionally you can overwrite it by specifying the `from` property):
 - [web3.vns.sendTransaction()](#web3vnssendtransaction)
- [web3.vns.call()](#web3vnscall)
 ##### Values
 `String`, 20 Bytes - Any address you own, or where you have the private key for.
 *Default is* `undefined`.
 ##### Returns
 `String`, 20 Bytes - The currently set default address.
 ##### Example
 ```js
var defaultAccount = web3.vns.defaultAccount;
console.log(defaultAccount); // undefined
 // set the default account
web3.vns.defaultAccount = '0x8888f1f195afa192cfee860698584c030f4c9db1';
```
 ***
 #### web3.vns.defaultBlock
     web3.vns.defaultBlock
 This default block is used for the following methods (optionally you can override it by passing the defaultBlock parameter):
 - [web3.vns.getBalance()](#web3vnsgetbalance)
- [web3.vns.getCode()](#web3vnsgetcode)
- [web3.vns.getTransactionCount()](#web3vnsgettransactioncount)
- [web3.vns.getStorageAt()](#web3vnsgetstorageat)
- [web3.vns.call()](#web3vnscall)
- [contract.myMethod.call()](#contract-methods)
- [contract.myMethod.estimateGas()](#contract-methods)
 ##### Values
 Default block parameters can be one of the following:
 - `Number` - a block number
- `String` - `"earliest"`, the genesis block
- `String` - `"latest"`, the latest block (current head of the blockchain)
- `String` - `"pending"`, the currently mined block (including pending transactions)
 *Default is* `latest`
 ##### Returns
 `Number|String` - The default block number to use when querying a state.
 ##### Example
 ```js
var defaultBlock = web3.vns.defaultBlock;
console.log(defaultBlock); // 'latest'
 // set the default block
web3.vns.defaultBlock = 231;
```
 ***
 #### web3.vns.syncing
     web3.vns.syncing
    // or async
    web3.vns.getSyncing(callback(error, result){ ... })
 This property is read only and returns the either a sync object, when the node is syncing or `false`.
 ##### Returns
 `Object|Boolean` - A sync object as follows, when the node is currently syncing or `false`:
   - `startingBlock`: `Number` - The block number where the sync started.
   - `currentBlock`: `Number` - The block number where at which block the node currently synced to already.
   - `highestBlock`: `Number` - The estimated block number to sync to.
 ##### Example
 ```js
var sync = web3.vns.syncing;
console.log(sync);
/*
{
  currentBlock: 3272426,
  highestBlock: 3275340,
  knownStates: 0,
  pulledStates: 0,
  startingBlock: 3272378
}
*/
```
 ***
 #### web3.vns.isSyncing
     web3.vns.isSyncing(callback);
 This convenience function calls the `callback` everytime a sync starts, updates and stops.
 ##### Returns
 `Object` - a isSyncing object with the following methods:
   * `syncing.addCallback()`: Adds another callback, which will be called when the node starts or stops syncing.
  * `syncing.stopWatching()`: Stops the syncing callbacks.
 ##### Callback return value
 - `Boolean` - The callback will be fired with `true` when the syncing starts and with `false` when it stopped.
- `Object` - While syncing it will return the syncing object:
   - `startingBlock`: `Number` - The block number where the sync started.
   - `currentBlock`: `Number` - The block number where at which block the node currently synced to already.
   - `highestBlock`: `Number` - The estimated block number to sync to.
 ##### Example
 ```js
web3.vns.isSyncing(function(error, sync){
    if(!error) {
        // stop all app activity
        if(sync === true) {
           // we use `true`, so it stops all filters, but not the web3.vns.syncing polling
           web3.reset(true);
        
        // show sync info
        } else if(sync) {
           console.log(sync.currentBlock);
        
        // re-gain app operation
        } else {
            // run your app init function...
        }
    }
});
```
 ***
 #### web3.vns.coinbase
     web3.vns.coinbase
    // or async
    web3.vns.getCoinbase(callback(error, result){ ... })
 This property is read only and returns the coinbase address where the mining rewards go to.
 ##### Returns
 `String` - The coinbase address of the client.
 ##### Example
 ```js
var coinbase = web3.vns.coinbase;
console.log(coinbase); // "0x407d73d8a49eeb85d32cf465507dd71d507100c1"
```
 ***
 #### web3.vns.mining
     web3.vns.mining
    // or async
    web3.vns.getMining(callback(error, result){ ... })
 This property is read only and says whether the node is mining or not.
 ##### Returns
 `Boolean` - `true` if the client is mining, otherwise `false`.
 ##### Example
 ```js
var mining = web3.vns.mining;
console.log(mining); // true or false
```
 ***
 #### web3.vns.hashrate
     web3.vns.hashrate
    // or async
    web3.vns.getHashrate(callback(error, result){ ... })
 This property is read only and returns the number of hashes per second that the node is mining with.
 ##### Returns
 `Number` - number of hashes per second.
 ##### Example
 ```js
var hashrate = web3.vns.hashrate;
console.log(hashrate); // 378
```
 ***
 #### web3.vns.gasPrice
     web3.vns.gasPrice
    // or async
    web3.vns.getGasPrice(callback(error, result){ ... })
 This property is read only and returns the current gas price.
The gas price is determined by the x latest blocks median gas price.
 ##### Returns
 `BigNumber` - A BigNumber instance of the current gas price in wei.
 See the [note on BigNumber](#a-note-on-big-numbers-in-web3js).
 ##### Example
 ```js
var gasPrice = web3.vns.gasPrice;
console.log(gasPrice.toString(10)); // "10000000000"
```
 ***
 #### web3.vns.accounts
     web3.vns.accounts
    // or async
    web3.vns.getAccounts(callback(error, result){ ... })
 This property is read only and returns a list of accounts the node controls.
 ##### Returns
 `Array` - An array of addresses controlled by client.
 ##### Example
 ```js
var accounts = web3.vns.accounts;
console.log(accounts); // ["0x672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f", "0x3ce193e490b7b1e45c50517a0afb1f64467b8ad2"] 
```
 ***
 #### web3.vns.blockNumber
     web3.vns.blockNumber
    // or async
    web3.vns.getBlockNumber(callback(error, result){ ... })
 This property is read only and returns the current block number.
 ##### Returns
 `Number` - The number of the most recent block.
 ##### Example
 ```js
var number = web3.vns.blockNumber;
console.log(number); // 3270775
```
 ***
 #### web3.vns.getBalance
     web3.vns.getBalance(addressHexString [, defaultBlock] [, callback])
 Get the balance of an address at a given block.
 ##### Parameters
 1. `String` - The address to get the balance of.
2. `Number|String` - (optional) If you pass this parameter it will not use the default block set with [web3.vns.defaultBlock](#web3vnsdefaultblock).
3. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - A BigNumber instance of the current balance for the given address in wei.
 See the [note on BigNumber](#a-note-on-big-numbers-in-web3js).
 ##### Example
 ```js
var balance = web3.vns.getBalance("0x258c7031c6edd49084c76504138687792e7935e8");
console.log(balance); // instanceof BigNumber
console.log(balance.toString(10)); // '9369716680000000000'
console.log(balance.toNumber()); // 9369716680000000000
```
 ***
 #### web3.vns.getStorageAt
     web3.vns.getStorageAt(addressHexString, position [, defaultBlock] [, callback])
 Get the storage at a specific position of an address.
 ##### Parameters
 1. `String` - The address to get the storage from.
2. `Number` - The index position of the storage.
3. `Number|String` - (optional) If you pass this parameter it will not use the default block set with [web3.vns.defaultBlock](#web3vnsdefaultblock).
4. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - The value in storage at the given position.
 ##### Example
 ```js
var state = web3.vns.getStorageAt("0x3F5C17c4ee9F3dF536d1EA1e64E370d441245dF4", 0);
console.log(state); // "0x000000000000000000000000672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f"
```
 ***
 #### web3.vns.getCode
     web3.vns.getCode(addressHexString [, defaultBlock] [, callback])
 Get the code at a specific address.
 ##### Parameters
 1. `String` - The address to get the code from.
2. `Number|String` - (optional) If you pass this parameter it will not use the default block set with [web3.vns.defaultBlock](#web3vnsdefaultblock).
3. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - The data at given address `addressHexString`.
 ##### Example
 ```js
var code = web3.vns.getCode("0xb8eb3ed5c5e25c556b42eb23e4dbfa30190d5dc7");
console.log(code); // "0x608060405260043610603f576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff168063954ab4b2146044575b600080fd5b348015604f57600080fd5b5060566074565b60405180826000191660001916815260200191505060405180910390f35b600054815600a165627a7a723058209515073e16123fa2a97f2b56bd06231b121d7bfcce9b830c4baae207c44fbffd0029"
```
 ***
 #### web3.vns.getBlock
      web3.vns.getBlock(blockHashOrBlockNumber [, returnTransactionObjects] [, callback])
 Returns a block matching the block number or block hash.
 ##### Parameters
 1. `String|Number` - The block number or hash. Or the string `"earliest"`, `"latest"` or `"pending"` as in the [default block parameter](#web3vnsdefaultblock).
2. `Boolean` - (optional, default `false`) If `true`, the returned block will contain all transactions as objects, if `false` it will only contains the transaction hashes.
3. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `Object` - The block object:
   - `number`: `Number` - the block number. `null` when its pending block.
  - `hash`: `String`, 32 Bytes - hash of the block. `null` when its pending block.
  - `parentHash`: `String`, 32 Bytes - hash of the parent block.
  - `nonce`: `String`, 8 Bytes - hash of the generated proof-of-work. `null` when its pending block.
  - `sha3Uncles`: `String`, 32 Bytes - SHA3 of the uncles data in the block.
  - `logsBloom`: `String`, 256 Bytes - the bloom filter for the logs of the block. `null` when its pending block.
  - `transactionsRoot`: `String`, 32 Bytes - the root of the transaction trie of the block
  - `stateRoot`: `String`, 32 Bytes - the root of the final state trie of the block.
  - `miner`: `String`, 20 Bytes - the address of the beneficiary to whom the mining rewards were given.
  - `difficulty`: `BigNumber` - integer of the difficulty for this block.
  - `totalDifficulty`: `BigNumber` - integer of the total difficulty of the chain until this block.
  - `extraData`: `String` - the "extra data" field of this block.
  - `size`: `Number` - integer the size of this block in bytes.
  - `gasLimit`: `Number` - the maximum gas allowed in this block.
  - `gasUsed`: `Number` - the total used gas by all transactions in this block.
  - `timestamp`: `Number` - the unix timestamp for when the block was collated.
  - `transactions`: `Array` - Array of transaction objects, or 32 Bytes transaction hashes depending on the last given parameter.
  - `uncles`: `Array` - Array of uncle hashes.
 ##### Example
 ```js
var info = web3.vns.getBlock(3150);
console.log(JSON.stringify(info));
/*
{
    "difficulty": "44640",
    "extraData": "0xd7830108008467766e7387676f312e392e33856c696e7578",
    "gasLimit": 1050436,
    "gasUsed": 0,
    "hash": "0x28c4c7e7f218c5d238630c9eaa055809a1676222a3df2211f2a8d674c7a35408",
    "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "miner": "0xcfa869320f306083dea72037ecfe563c31526eb8",
    "mixHash": "0x0001234d98f517c890f225318ed0f39b6089e69c4b529866177d03a4c9ff8ad2",
    "nonce": "0x4a105c591bf1ebb8",
    "number": 3150,
    "parentHash": "0x1ef7505430daca31927f2066c8beb8961f7ebae583e32e5e5096351b0166cfd7",
    "receiptsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
    "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
    "size": 536,
    "stateRoot": "0x898832436beb03764894f9384d608a78cdddd8dc1e0b6350fe86cec9d963c673",
    "timestamp": 1529495613,
    "totalDifficulty": "82770370",
    "transactions": [
        
    ],
    "transactionsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
    "uncles": [
        
    ]
}
*/
```
 ***
 #### web3.vns.getBlockTransactionCount
     web3.vns.getBlockTransactionCount(hashStringOrBlockNumber [, callback])
 Returns the number of transaction in a given block.
 ##### Parameters
 1. `String|Number` - The block number or hash. Or the string `"earliest"`, `"latest"` or `"pending"` as in the [default block parameter](#web3vnsdefaultblock).
2. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `Number` - The number of transactions in the given block.
 ##### Example
 ```js
var number = web3.vns.getBlockTransactionCount(3270775);
console.log(number); // 1
```
 ***
 #### web3.vns.getUncle
     web3.vns.getUncle(blockHashStringOrNumber, uncleNumber [, returnTransactionObjects] [, callback])
 Returns a blocks uncle by a given uncle index position.
 ##### Parameters
 1. `String|Number` - The block number or hash. Or the string `"earliest"`, `"latest"` or `"pending"` as in the [default block parameter](#web3vnsdefaultblock).
2. `Number` - The index position of the uncle.
3. `Boolean` - (optional, default `false`) If `true`, the returned block will contain all transactions as objects, if `false` it will only contains the transaction hashes.
4. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `Object` - the returned uncle. For a return value see [web3.vns.getBlock()](#web3vnsgetblock).
 **Note**: An uncle doesn't contain individual transactions.
 ##### Example
 ```js
var uncle = web3.vns.getUncle(3257820, 0);
console.log(JSON.stringify(uncle)); // see web3.vns.getBlock
 ```
 ***
 ##### web3.vns.getTransaction
     web3.vns.getTransaction(transactionHash [, callback])
 Returns a transaction matching the given transaction hash.
 ##### Parameters
 1. `String` - The transaction hash.
2. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `Object` - A transaction object its hash `transactionHash`:
   - `hash`: `String`, 32 Bytes - hash of the transaction.
  - `nonce`: `Number` - the number of transactions made by the sender prior to this one.
  - `blockHash`: `String`, 32 Bytes - hash of the block where this transaction was in. `null` when its pending.
  - `blockNumber`: `Number` - block number where this transaction was in. `null` when its pending.
  - `transactionIndex`: `Number` - integer of the transactions index position in the block. `null` when its pending.
  - `from`: `String`, 20 Bytes - address of the sender.
  - `to`: `String`, 20 Bytes - address of the receiver. `null` when its a contract creation transaction.
  - `value`: `BigNumber` - value transferred in Wei.
  - `gasPrice`: `BigNumber` - gas price provided by the sender in Wei.
  - `gas`: `Number` - gas provided by the sender.
  - `input`: `String` - the data sent along with the transaction.
 ##### Example
 ```js
var transaction = web3.vns.getTransaction('0x14290a17b48e93ead66546a46add2b23dfaae72ccf109479b47009b7407b1c1f');
console.log(JSON.stringify(transaction));
/*
{
    "blockHash": "0xb81645a454a0b11d9880602d3a4a08410c402f75ec917d1568773a27b5be1147",
    "blockNumber": 3257820,
    "from": "0x6a1bdceff46d24e0db4f4dfe34f752c8ed2eee76",
    "gas": 21000,
    "gasPrice": "10000000000",
    "hash": "0x14290a17b48e93ead66546a46add2b23dfaae72ccf109479b47009b7407b1c1f",
    "input": "0x",
    "nonce": 32315,
    "r": "0x40f46e8b64ae70a6fcb657914502fb36b89b2bb5dd52fe58abe16d4cd1cd5380",
    "s": "0xb9ca4ea9fcf33cbe04be881f23c827878bc7bc3e6943c015dca11d89a1c4c68",
    "to": "0x4cc5c1d61232fad70de4a117e9de7786685c9373",
    "transactionIndex": 0,
    "v": "0xfe8",
    "value": "395520000000000"
}
*/
 ```
 ***
 #### web3.vns.getTransactionFromBlock
     getTransactionFromBlock(hashStringOrNumber, indexNumber [, callback])
 Returns a transaction based on a block hash or number and the transactions index position.
 ##### Parameters
 1. `String` - A block number or hash. Or the string `"earliest"`, `"latest"` or `"pending"` as in the [default block parameter](#web3vnsdefaultblock).
2. `Number` - The transactions index position.
3. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `Object` - A transaction object, see [web3.vns.getTransaction](#web3vnsgettransaction):
 ##### Example
 ```js
var transaction = web3.vns.getTransactionFromBlock(3257820, 0);
//var transaction = web3.vns.getTransactionFromBlock('0xb81645a454a0b11d9880602d3a4a08410c402f75ec917d1568773a27b5be1147', 0);
console.log(JSON.stringify(transaction)); // see web3.vns.getTransaction
 ```

 ***
 #### web3.vns.getTransactionReceipt
     web3.vns.getTransactionReceipt(hashString [, callback])
 Returns the receipt of a transaction by transaction hash.
 **Note** That the receipt is not available for pending transactions.
 ##### Parameters
 1. `String` - The transaction hash.
2. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `Object` - A transaction receipt object, or `null` when no receipt was found:
   - `blockHash`: `String`, 32 Bytes - hash of the block where this transaction was in.
  - `blockNumber`: `Number` - block number where this transaction was in.
  - `transactionHash`: `String`, 32 Bytes - hash of the transaction.
  - `transactionIndex`: `Number` - integer of the transactions index position in the block.
  - `from`: `String`, 20 Bytes - address of the sender.
  - `to`: `String`, 20 Bytes - address of the receiver. `null` when its a contract creation transaction.
  - `cumulativeGasUsed `: `Number ` - The total amount of gas used when this transaction was executed in the block.
  - `gasUsed `: `Number ` -  The amount of gas used by this specific transaction alone.
  - `contractAddress `: `String` - 20 Bytes - The contract address created, if the transaction was a contract creation, otherwise `null`.
  - `logs `:  `Array` - Array of log objects, which this transaction generated.
  - `status `:  `String` - '0x0' indicates transaction failure , '0x1' indicates transaction succeeded. 
 ##### Example
```js
var receipt = web3.vns.getTransactionReceipt('0x14290a17b48e93ead66546a46add2b23dfaae72ccf109479b47009b7407b1c1f');
//var receipt = web3.vns.getTransactionReceipt('0x9957eb83b59c95e5c4067bcac76546569ddd3abe1d6f6f3616df3650f3731f90');
console.log(JSON.stringify(receipt));
/*
{
    "blockHash": "0xb81645a454a0b11d9880602d3a4a08410c402f75ec917d1568773a27b5be1147",
    "blockNumber": 3257820,
    "contractAddress": null,
    "cumulativeGasUsed": 21000,
    "from": "0x6a1bdceff46d24e0db4f4dfe34f752c8ed2eee76",
    "gasUsed": 21000,
    "logs": [{
                      // logs as returned by getFilterLogs, etc.
       }, ...],
    "logsBloom": "0x000......000",
    "status": "0x1",
    "to": "0x4cc5c1d61232fad70de4a117e9de7786685c9373",
    "transactionHash": "0x14290a17b48e93ead66546a46add2b23dfaae72ccf109479b47009b7407b1c1f",
    "transactionIndex": 0
}
*/
or 
var receipt = web3.vns.getTransactionReceipt('0x9957eb83b59c95e5c4067bcac76546569ddd3abe1d6f6f3616df3650f3731f90');
console.log(JSON.stringify(receipt));
/*
{
    "blockHash": "0x2dd34891a7fb6a27785381c8f573466b305c220e57f58236484c15f642dbf765",
    "blockNumber": 3270861,
    "contractAddress": "0xca3f1508bd370c82b4b25adc22c900730672db7d",
    "cumulativeGasUsed": 187141,
    "from": "0x672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f",
    "gasUsed": 166141,
    "logs": [{
         // logs as returned by getFilterLogs, etc.
        }, ...],
    "logsBloom": "0x000......000",
    "status": "0x1",
    "to": null,
    "transactionHash": "0x9957eb83b59c95e5c4067bcac76546569ddd3abe1d6f6f3616df3650f3731f90",
    "transactionIndex": 1
}
*/

```
 ***
 #### web3.vns.getTransactionCount
     web3.vns.getTransactionCount(addressHexString [, defaultBlock] [, callback])
 Get the numbers of transactions sent from this address.
 ##### Parameters
 1. `String` - The address to get the numbers of transactions from.
2. `Number|String` - (optional) If you pass this parameter it will not use the default block set with [web3.vns.defaultBlock](#web3vnsdefaultblock).
3. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `Number` - The number of transactions sent from the given address.
 ##### Example
 ```js
var number = web3.vns.getTransactionCount("0x3ce193e490b7b1e45c50517a0afb1f64467b8ad2");
console.log(number); // 150
```
 ***
 #### web3.vns.sendRawTransaction
     web3.vns.sendRawTransaction(signedTransactionData [, callback])
 Sends an already signed transaction.
 ##### Parameters
 1. `String` - Signed transaction data in HEX format
2. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - The 32 Bytes transaction hash as HEX string.
 If the transaction was a contract creation use [web3.vns.getTransactionReceipt()](#web3vnsgettransactionreceipt) to get the contract address, after the transaction was mined.
 ##### Example
 ```js
const Tx = require('ethereumjs-tx');//ethereumjs-tx version should use ^1.2.4 ~ ^1.3.7
//const privateKey = Buffer.from(privateKey, 'hex');
const privateKey = Buffer.from('e331b6d69882b4cb4ea581d88e0b604039a3de5967688d3dcffdd2270c0fd109', 'hex')
const rawTxParams = {
        nonce: '0x39',//using `web3.vns.getTransactionCount('address')` to get current nonce
        gasPrice: '0x4a817c888',
        gasLimit: '0x5208',
        gas:"0x15208",
        to: '0x0000000000000000000000000000000000000000',
        value: '0x00',
        data: '0x7f7465737432000000000000000000000000000000000000000000000000000000600057',
        chainId: 2018
}
const tx = new Tx(rawTxParams);
tx.sign(privateKey);
const serializedTx = tx.serialize();    
 //console.log(serializedTx.toString('hex'));
//f889808609184e72a00082271094000000000000000000000000000000000000000080a47f746573743200000000000000000000000000000000000000000000000000000060005726a01575113571b80854963e3b1c441ab7a951fcec717e1e72657e43800a7db52a5ba07b320f6bb76f77a9357b1dfc30c56763c5c706fe1410da376e3f1029866e3902
 web3.vns.sendRawTransaction('0x' + serializedTx.toString('hex'), function(err, hash) {
 if (!err)
    console.log(hash); // "0xda040bc8fcd2b5a8ed32d7a8235535f49c00b8a1d8fb7bf48b4b86ef3aa4427c"
});
```
```
/*
    get privateKey by keythereum

*/
const keythereum = require("keythereum");

//choose the folder where the keystore folder store in
const datadir = "/Users/jack/gvnsData/node";//on macOS
const address='0x3ce193e490b7b1e45c50517a0afb1f64467b8ad2';
const password = "xxx123";

const keyobj=keyth.importFromFile(address,datadir);
const privateKey=keyth.recover(password,keyobj);

console.log(privateKey.toString('hex'));

```
 ***
 #### web3.vns.call
     web3.vns.call(callObject [, defaultBlock] [, callback])
 Executes a message call transaction, which is directly executed in the VM of the node, but never mined into the blockchain.
 ##### Parameters
 1. `Object` - A transaction object see [web3.vns.sendTransaction](#web3vnssendtransaction), with the difference that for calls the `from` property is optional as well.
2. `Number|String` - (optional) If you pass this parameter it will not use the default block set with [web3.vns.defaultBlock](#web3vnsdefaultblock).
3. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - The returned data of the call, e.g. a codes functions return value.
 ##### Example
 ```js
var result = web3.vns.call({
    to: "0xca3f1508bd370c82b4b25adc22c900730672db7d",
    data: "0x3fa4f245"
});
console.log(result); // "0x0000000000000000000000000000000000000000000000000000000000000002"
```
 ***
 #### web3.vns.estimateGas
     web3.vns.estimateGas(callObject [, callback])
 Executes a message call or transaction, which is directly executed in the VM of the node, but never mined into the blockchain and returns the amount of the gas used.
 ##### Parameters
 See [web3.vns.sendTransaction](#web3vnssendtransaction), except that all properties are optional.
 ##### Returns
 `Number` - the used gas for the simulated call/transaction.
 ##### Example
 ```js
var result = web3.vns.estimateGas({
    to: "0xca3f1508bd370c82b4b25adc22c900730672db7d",
    data: "0x3fa4f245"
});
console.log(result); // "21666"
```
 ***
 
 #### web3.vns.filter
 ```js
// can be 'latest' or 'pending'
var filter = web3.vns.filter(filterString);
// OR object are log filter options
var filter = web3.vns.filter(options);
 // watch for changes
filter.watch(function(error, result){
  if (!error)
    console.log(result);
});
 // Additionally you can start watching right away, by passing a callback:
web3.vns.filter(options, function(error, result){
  if (!error)
    console.log(result);
});
```
 ##### Parameters
 1. `String|Object` - The string `"latest"` or `"pending"` to watch for changes in the latest block or pending transactions respectively. Or a filter options object as follows:
  * `fromBlock`: `Number|String` - The number of the earliest block (`latest` may be given to mean the most recent and `pending` currently mining, block). By default `latest`.
  * `toBlock`: `Number|String` - The number of the latest block (`latest` may be given to mean the most recent and `pending` currently mining, block). By default `latest`.
  * `address`: `String` - An address ~or a list of addresses~ to only get logs from particular account(s).
  * `topics`: `Array of Strings` - An array of values which must each appear in the log entries. The order is important, if you want to leave topics out use `null`, e.g. `[null, '0x00...']`. You can also pass another array for each topic with options for that topic e.g. `[null, ['option1', 'option2']]`
 ##### Returns
 `Object` - A filter object with the following methods:
   * `filter.get(callback)`: Returns all of the log entries that fit the filter.
  * `filter.watch(callback)`: Watches for state changes that fit the filter and calls the callback. See [this note](#using-callbacks) for details.
  * `filter.stopWatching()`: Stops the watch and uninstalls the filter in the node. Should always be called once it is done.
 ##### Watch callback return value
 - `String` - When using the `"latest"` parameter, it returns the block hash of the last incoming block.
- `String` - When using the `"pending"` parameter, it returns a transaction hash of the most recent pending transaction.
- `Object` - When using manual filter options, it returns a log object as follows:
    - `logIndex`: `Number` - integer of the log index position in the block. `null` when its pending log.
    - `transactionIndex`: `Number` - integer of the transactions index position log was created from. `null` when its pending log.
    - `transactionHash`: `String`, 32 Bytes - hash of the transactions this log was created from. `null` when its pending log.
    - `blockHash`: `String`, 32 Bytes - hash of the block where this log was in. `null` when its pending. `null` when its pending log.
    - `blockNumber`: `Number` - the block number where this log was in. `null` when its pending. `null` when its pending log.
    - `address`: `String`, 32 Bytes - address from which this log originated.
    - `data`: `String` - contains one or more 32 Bytes non-indexed arguments of the log.
    - `topics`: `Array of Strings` - Array of 0 to 4 32 Bytes `DATA` of indexed log arguments. (In *solidity*: The first topic is the *hash* of the signature of the event (e.g. `Deposit(address,bytes32,uint256)`), except if you declared the event with the `anonymous` specifier.)
    - `type`: `STRING` - `pending` when the log is pending. `mined` if log is already mined.
 **Note** For event filter return values see [Contract Events](#contract-events)
 ##### Example
 ```js
var filter = web3.vns.filter({toBlock:'pending'});
 filter.watch(function (error, log) {
  console.log(JSON.stringify(log)); //  {"address":"0x0000000000000000000000000000000000000000", "data":"0x0000000000000000000000000000000000000000000000000000000000000000", ...}
});
 // get all past logs again.
var myResults = filter.get(function(error, logs){ ... });
 ...
 // stops and uninstalls the filter
filter.stopWatching();
 ```
 ***
 #### web3.vns.contract
     web3.vns.contract(abiArray)
 Creates a contract object for a solidity contract, which can be used to initiate contracts on an address.
You can read more about events [here](https://github.com/AMTcommunity/go-vnscoin/wiki/Vnscoin-Contract-ABI).
 ##### Parameters
 1. `Array` - ABI array with descriptions of functions and events of the contract.
 ##### Returns
 `Object` - A contract object, which can be initiated as follows:
 ```js
var MyContract = web3.vns.contract(abiArray);
 // instantiate by address
var contractInstance = MyContract.at(address);
 // deploy new contract
var contractInstance = MyContract.new([constructorParam1] [, constructorParam2], {data: '0x12345...', from: myAccount, gas: 1000000});
 // Get the data to deploy the contract manually
var contractData = MyContract.new.getData([constructorParam1] [, constructorParam2], {data: '0x12345...'});
// contractData = '0x12345643213456000000000023434234'
```
 And then you can either initiate an existing contract on an address,
or deploy the contract using the compiled byte code:
 ```js
// Instantiate from an existing address:
var myContractInstance = MyContract.at(myContractAddress);
 // Or deploy a new contract:
 // Deploy the contract asynchronous from Solidity file:
...
const fs = require("fs");
const solc = require('solc')
 let source = fs.readFileSync('nameContract.sol', 'utf8');
let compiledContract = solc.compile(source, 1);
let abi = compiledContract.contracts['nameContract'].interface;
let bytecode = compiledContract.contracts['nameContract'].bytecode;
let gasEstimate = web3.vns.estimateGas({data: bytecode});
let MyContract = web3.vns.contract(JSON.parse(abi));
 var myContractReturned = MyContract.new(param1, param2, {
   from:mySenderAddress,
   data:bytecode,
   gas:gasEstimate}, function(err, myContract){
    if(!err) {
       // NOTE: The callback will fire twice!
       // Once the contract has the transactionHash property set and once its deployed on an address.
        // e.g. check tx hash on the first call (transaction send)
       if(!myContract.address) {
           console.log(myContract.transactionHash) // The hash of the transaction, which deploys the contract
       
       // check address on the second call (contract deployed)
       } else {
           console.log(myContract.address) // the contract address
       }
        // Note that the returned "myContractReturned" === "myContract",
       // so the returned "myContractReturned" object will also get the address set.
    }
  });
 // Deploy contract syncronous: The address will be added as soon as the contract is mined.
// Additionally you can watch the transaction by using the "transactionHash" property
var myContractInstance = MyContract.new(param1, param2, {data: bytecode, gas: 300000, from: mySenderAddress});
myContractInstance.transactionHash // The hash of the transaction, which created the contract
myContractInstance.address // undefined at start, but will be auto-filled later
```
 ##### Example
 ```js
// contract abi
var abi = [
              {
                  "name": "value",
                  "type": "function",
                  "constant": true,
                  "inputs": [],
                  "outputs": [{"name": "","type": "uint256"}],
                  "payable": false,
                  "stateMutability": "view"
              },
              {
                  "name": "set",
                  "type": "function",
                  "constant": false,
                  "inputs": [{"name": "v","type": "uint256"}],
                  "outputs": [],
                  "payable": false,
                  "stateMutability": "nonpayable"
              },
              {
                  "name": "get",
                  "type": "function",
                  "constant": true,
                  "inputs": [],
                  "outputs": [{"name": "","type": "uint256"}],
                  "payable": false,
                  "stateMutability": "view"
              },
              {
                  "type": "constructor",
                  "inputs": [{"name": "v","type": "uint256"}],
                  "payable": true,
                  "stateMutability": "payable"
              },
              {
                  "name": "setEvent",
                  "type": "event",
                  "anonymous": false,
                  "inputs": [{"indexed": true,"name": "newValue","type": "uint256"}]
              }
          ];
 // creation of contract object
var MyContract = web3.vns.contract(abi);
 // initiate contract for an address
var myContractInstance = MyContract.at('0x2527acb25e0f3da441f01139d3cc983da5a7f125');
 // call constant function
var result = myContractInstance.get();
console.log(result.toNumber()) // '2'
 // send a transaction to a function
myContractInstance.set(5,{from:accounts[0],gas:8000000,},
    function(err,res){
        console.log(res);//0xa0f77fa44efab9cb597bc5bbaf9fa53612370902b097c5e933291534d60d51bc
});
 // short hand style
web3.vns.contract(abi).at(address).myAwesomeMethod(...);
 // create filter
var filter = myContractInstance.setEvent({newValue: 5}, function (error, result) {
  if (!error)
    console.log(result);
    /*
    {
        address: '0x2527acb25e0f3da441f01139d3cc983da5a7f125',
        topic: '0xec7b642afdc1c88606eb6b3aa47041e47aa03c1b643dde91027f2ba433efb5ff',
        transactionHash:'0xa0f77fa44efab9cb597bc5bbaf9fa53612370902b097c5e933291534d60d51bc'
        ...
    }
    */
});
```
 ***
 #### Contract Methods
 ```js
// Automatically determines the use of call or sendTransaction based on the method type
myContractInstance.myMethod(param1 [, param2, ...] [, transactionObject] [, defaultBlock] [, callback]);
 // Explicitly calling this method
myContractInstance.myMethod.call(param1 [, param2, ...] [, transactionObject] [, defaultBlock] [, callback]);
 // Explicitly sending a transaction to this method
myContractInstance.myMethod.sendTransaction(param1 [, param2, ...] [, transactionObject] [, callback]);
 // Get the call data, so you can call the contract through some other means
// var myCallData = myContractInstance.myMethod.request(param1 [, param2, ...]);
var myCallData = myContractInstance.myMethod.getData(param1 [, param2, ...]);
// myCallData = '0x45ff3ff6000000000004545345345345..'
```
 The contract object exposes the contract's methods, which can be called using parameters and a transaction object.
 ##### Parameters
 - `String|Number|BigNumber` - (optional) Zero or more parameters of the function. If passing in a string, it must be formatted as a hex number, e.g. "0xdeadbeef" If you have already created BigNumber object, then you can just pass it too.
- `Object` - (optional) The (previous) last parameter can be a transaction object, see [web3.vns.sendTransaction](#web3vnssendtransaction) parameter 1 for more. **Note**: `data` and `to` properties will not be taken into account.
- `Number|String` - (optional) If you pass this parameter it will not use the default block set with [web3.vns.defaultBlock](#web3vnsdefaultblock).
- `Function` - (optional) If you pass a callback as the last parameter the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - If its a call the result data, if its a send transaction a created contract address, or the transaction hash, see [web3.vns.sendTransaction](#web3vnssendtransaction) for details.
 ##### Example
 ```js
// creation of contract object
var MyContract = web3.vns.contract(abi);
 // initiate contract for an address
var myContractInstance = MyContract.at('0x2527acb25e0f3da441f01139d3cc983da5a7f125');
 var result = myContractInstance.get();
console.log(result.toNumber()) // '2'
myContractInstance.set( 5, {from:accounts[0],gas:8000000,},function(err,res){...});
```
 ***
 #### Contract Events
 ```js
var event = myContractInstance.setEvent({newValue: 5}[, additionalFilterObject])
 // watch for changes
event.watch(function(error, result){
  if (!error)
    console.log(result);
});
 // Or pass a callback to start watching immediately
var event = myContractInstance.setEvent([{newValue: 5}] [, additionalFilterObject] , function(error, result){
  if (!error)
    console.log(result);
});
 ```
 You can use events like [filters](#web3vnsfilter) and they have the same methods, but you pass different objects to create the event filter.
 ##### Parameters
 1. `Object` - Indexed return values you want to filter the logs by, e.g. `{'valueA': 1, 'valueB': [myFirstAddress, mySecondAddress]}`. By default all filter values are set to `null`. It means, that they will match any event of given type sent from this contract.
2. `Object` - Additional filter options, see [filters](#web3vnsfilter) parameter 1 for more. By default filterObject has field 'address' set to address of the contract. Also first topic is the signature of event.
3. `Function` - (optional) If you pass a callback as the last parameter it will immediately start watching and you don't need to call `myEvent.watch(function(){})`. See [this note](#using-callbacks) for details.
 ##### Callback return
 `Object` - An event object as follows:
 - `address`: `String`, 32 Bytes - address from which this log originated.
- `args`: `Object` - The arguments coming from the event.
- `blockHash`: `String`, 32 Bytes - hash of the block where this log was in. `null` when its pending.
- `blockNumber`: `Number` - the block number where this log was in. `null` when its pending.
- `logIndex`: `Number` - integer of the log index position in the block.
- `event`: `String` - The event name.
- `removed`: `bool` -  indicate if the transaction this event was created from was removed from the blockchain (due to orphaned block) or never get to it (due to rejected transaction).
- `transactionIndex`: `Number` - integer of the transactions index position log was created from.
- `transactionHash`: `String`, 32 Bytes - hash of the transactions this log was created from.
 ##### Example
 ```js
var MyContract = web3.vns.contract(abi);
var myContractInstance = MyContract.at('0x2527acb25e0f3da441f01139d3cc983da5a7f125');
 // watch for an event with {some: 'args'}
var myEvent = myContractInstance.setEvent({newValue: 'args'}, {fromBlock: 0, toBlock: 'latest'});
myEvent.watch(function(error, result){
   ...
});
 // would get all past logs again.
var myResults = myEvent.get(function(error, logs){ ... });
 ...
 // would stop and uninstall the filter
myEvent.stopWatching();
```
 ***
 #### Contract allEvents
 ```js
var events = myContractInstance.allEvents([additionalFilterObject]);
 // watch for changes
events.watch(function(error, event){
  if (!error)
    console.log(event);
});
 // Or pass a callback to start watching immediately
var events = myContractInstance.allEvents([additionalFilterObject], function(error, log){
  if (!error)
    console.log(log);
});
 ```
 Will call the callback for all events which are created by this contract.
 ##### Parameters
 1. `Object` - Additional filter options, see [filters](#web3vnsfilter) parameter 1 for more. By default filterObject has field 'address' set to address of the contract. This method sets the topic to the signature of event, and does not support additional topics.
2. `Function` - (optional) If you pass a callback as the last parameter it will immediately start watching and you don't need to call `myEvent.watch(function(){})`. See [this note](#using-callbacks) for details.
 ##### Callback return
 `Object` - See [Contract Events](#contract-events) for more.
 ##### Example
 ```js
var MyContract = web3.vns.contract(abi);
var myContractInstance = MyContract.at('0x78e97bcc5b5dd9ed228fed7a4887c0d7287344a9');
 // watch for an event with {newValue: 'args'}
var events = myContractInstance.allEvents({fromBlock: 0, toBlock: 'latest'});
events.watch(function(error, result){
   ...
});
 // would get all past logs again.
events.get(function(error, logs){ ... });
 ...
 // would stop and uninstall the filter
events.stopWatching();
```
 ***
 #### web3.vns.namereg
     web3.vns.namereg
 Returns GlobalRegistrar object.
 ##### Usage
 see [namereg](https://github.com/ethereum/web3.js/blob/master/example/namereg.html) example.

 ***
 #### web3.vns.sign
     web3.vns.sign(address, dataToSign, [, callback])
 Signs data from a specific account. This account needs to be unlocked.
 ##### Parameters
 1. `String` - Address to sign with.
2. `String` - Data to sign.
3. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - The signed data.
 After the hex prefix, characters correspond to ECDSA values like this:
```
r = signature[0:64]
s = signature[64:128]
v = signature[128:130]
```
 Note that if you are using `ecrecover`, `v` will be either `"00"` or `"01"`. As a result, in order to use this value, you will have to parse it to an integer and then add `27`. This will result in either a `27` or a `28`.
 ##### Example
 ```js
var result = web3.vns.sign("0x3ce193e490b7b1e45c50517a0afb1f64467b8ad2",
    "0x9dd2c369a187b4e6b9c402f030e50743e619301ea62aa4c0737d4ef7e10a3d49"); // second argument is web3.sha3("xyz")
console.log(result); // "0x8228d36d9bfaa9e442463d569c0a87965d485dad1da5c25f4e3f056c831a65a147b6fd66d4eb1a3c7684bc36298c32e2391443e4ef35a7976b32e8563347f9491c"
```
 ***
 #### web3.vns.sendTransaction
     web3.vns.sendTransaction(transactionObject [, callback])
 Sends a transaction to the network.
 ##### Parameters
 1. `Object` - The transaction object to send:
  - `from`: `String` - The address for the sending account. Uses the [web3.vns.defaultAccount](#web3vnsdefaultaccount) property, if not specified.
  - `to`: `String` - (optional) The destination address of the message, left undefined for a contract-creation transaction.
  - `value`: `Number|String|BigNumber` - (optional) The value transferred for the transaction in Wei, also the endowment if it's a contract-creation transaction.
  - `gas`: `Number|String|BigNumber` - (optional, default: To-Be-Determined) The amount of gas to use for the transaction (unused gas is refunded).
  - `gasPrice`: `Number|String|BigNumber` - (optional, default: To-Be-Determined) The price of gas for this transaction in wei, defaults to the mean network gas price.
  - `data`: `String` - (optional) Either a [byte string](https://github.com/AMTcommunity/go-vnscoin/wiki/Solidity,-Docs-and-ABI) containing the associated data of the message, or in the case of a contract-creation transaction, the initialisation code.
  - `nonce`: `Number`  - (optional) Integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.
 2. `Function` - (optional) If you pass a callback the HTTP request is made asynchronous. See [this note](#using-callbacks) for details.
 ##### Returns
 `String` - The 32 Bytes transaction hash as HEX string.
 If the transaction was a contract creation use [web3.vns.getTransactionReceipt()](#web3vnsgettransactionreceipt) to get the contract address, after the transaction was mined.
 ##### Example
 ```js
 // compiled solidity source code using https://github.com/AMTCOIN/remix-ide-vns/tree/dev
var code = "603d80600c6000396000f3007c01000000000000000000000000000000000000000000000000000000006000350463c6888fa18114602d57005b6007600435028060005260206000f3";
 web3.vns.sendTransaction({from:web3.vns.coinbase,data: code}, function(err, transactionHash) {
  if (!err)
    console.log(transactionHash); // "0x7f9fade1c0d57a7af66ab4ead7c2eb7b11a91385"
});
```
 ***

 ### personal
 ***
  #### personal.newAccount
      personal.newAccount(password, [callback])
  * Note:Never call this function over a unsecured Websocket or HTTP provider, as your password will be send in plain text!
  ##### Parameters
  1. `String` - The password to encrypt this account with.
 
  ##### Returns
  `Promise` - returns `String`: The address of the newly created account.
  ##### Example
  ```javascript console
    > personal.newAccount('your password')
    "0x2357f5658332c4e54a4ab52d2e8020bf098e8c18"
 ```
 ***
#### personal.listAccounts
     personal.listAccounts
#### personal.getListAccounts 
     personal.getListAccounts()    
 ##### Returns
 `Aarry` -  Returns all the vnscoin account addresses of all keys in the key store.
 ##### Example
 ```js
     > personal.listAccounts
     ["0x5e97870f263700f46aa00d967821199b9bc5a120", "0x3d80b31a78c30fc628f20b2c89d7ddbf6e53cdc"] 
```
 ***
 #### personal.listWallets
      personal.listWallets  
 ### personal.getListWallets
      personal.getListWallets
  ##### Returns
  `Aarry` -  The accounts object  array 
  ##### Example
  ```js
      > personal.listWallets
      [{
          accounts: [{
              address: "0x672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f",
              url: "keystore:///usr/gvnsData/node/keystore/UTC--2019-10-17T08-29-00.322885500Z--672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f"
          }],
          status: "Unlocked",
          url: "keystore:///usr/gvnsData/node/keystore/UTC--2019-10-17T08-29-00.322885500Z--672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f"
      }, {
          accounts: [{
              address: "0x3ce193e490b7b1e45c50517a0afb1f64467b8ad2",
              url: "keystore:///usr/gvnsData/node/keystore/UTC--2019-10-17T08-29-17.473785100Z--3ce193e490b7b1e45c50517a0afb1f64467b8ad2"
          }],
          status: "Unlocked",
          url: "keystore:///usr/gvnsData/node/keystore/UTC--2019-10-17T08-29-17.473785100Z--3ce193e490b7b1e45c50517a0afb1f64467b8ad2"
      }] 
 ```

 ***
   #### personal.lockAccount
       personal.lockAccount(address)
 Removes the private key with given address from memory. The account can no longer be used to send transactions.
   ##### Parameters 
   1. `String` - the address you plan to lock 
   
   ##### Returns
   `Bool` - returns `true` or `false`
   ##### Example
 ```js
     > personal.lockAccount("0x2357f5658332c4e54a4ab52d2e8020bf098e8c18")
     True
  ```
 ***
   #### personal.unlockAccount
       personal.unlockAccount(address, passphrase, duration)
Decrypts the key with the given address from the key store.Both passphrase and unlock duration are optional when using the JavaScript console. If the passphrase is not supplied as an argument, the console will prompt for the passphrase interactively.
The unencrypted key will be held in memory until the unlock duration expires. If the unlock duration defaults to 300 seconds. An explicit duration of zero seconds unlocks the key until geth exits.
   ##### Parameters 
- `String` - the given address you plan to unlock
- `String` - (optional) The passphrase to encrypt this account with.
- `Number` - (optional) Unlock effective time

   ##### Returns
   `Bool` - returns `true` or `false`
   ##### Example
 ```js
     > personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120")
     Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
     Passphrase: 
     true
  ```
Supplying the passphrase and unlock duration as arguments:
```js
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", "foo", 30)
true
```
If you want to type in the passphrase and stil override the default unlock duration, pass null as the passphrase.
```js
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", null, 30)
Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```
***
   #### personal.importRawKey
       personal.importRawKey(keydata, passphrase)
 Imports the given unencrypted private key (hex string) into the key store, encrypting it with the passphrase.
 Returns the address of the new account.
   ##### Parameters 
   1. `String` - the given unencrypted private key (hex string) 
   2. `String` - The passphrase to encrypt this account with.
   ##### Returns
   `Promise` - returns `String`: The address of the given private key.
   ##### Example
```js
     > personal.importRawKey('eab5f123456bc3e6016f50aa78d58609d0123456f8f90895e9b566a47b123456', `xxx`)
     "0x2357f5658332c4e54a4ab52d2e8020bf098e8c18"
```
 ***
   #### personal.sendTransaction
       personal.sendTransaction(tx, passphrase)
Validate the given passphrase and submit transaction.
   ##### Parameters 
   1. `Object` - Unsigned transaction data
   2. `String` - The passphrase to encrypt this account with.
   ##### Returns
   `String` - The transaction hash.
   ##### Example
 ```js
     > var tx = {from: "0x391694e7e0b0cce554cb130d723a9d27458f9298", to: "0xafa3f8684e54059998bc3a7b0d2b0da075154d66", value: web3.toWei(1.23, "vnser")}
     undefined
     > personal.sendTransaction(tx, "passphrase")
     0x8474441674cdd47b35b875fd1a530b800b51a5264b9975fb21129eeb8c18582f
  ```
 ***
   #### personal.sign
       personal.sign(message, account, [password])
 The sign method calculates an Vnscoin specific signature with: sign(keccack256("\x19Vnscoin Signed Message:\n" + len(message) + message))).
   ##### Parameters 
   1. `String` -  The message you want to sign
   2. `String` - The account address you used to sign
   3. `String` - The passphrase to encrypt this account with.
   ##### Returns
   `String` - The signed data.
   ##### Example
 ```js
     > personal.sign("0xdeadbeaf", "0x9b2055d370f73ec7d8a03e965129118dc8f5bf83", "")
     "0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b"
 ```
 *** 
#### personal.signTransaction
     personal.signTransaction(transactionObject ,passphrase,[,method signature] [, callback])
 sign a transaction.
 ##### Parameters
 1. `Object` - The transaction object to send:
  - `from`: `String` - The address for the sending account. Uses the [web3.vns.defaultAccount](#web3vnsdefaultaccount) property, if not specified.
  - `to`: `String` - (optional) The destination address of the message, left undefined for a contract-creation transaction.
  - `value`: `Number|String|BigNumber` - (optional) The value transferred for the transaction in Wei, also the endowment if it's a contract-creation transaction.
  - `gas`: `Number|String|BigNumber` - (optional, default: To-Be-Determined) The amount of gas to use for the transaction (unused gas is refunded).
  - `gasPrice`: `Number|String|BigNumber` - (optional, default: To-Be-Determined) The price of gas for this transaction in wei, defaults to the mean network gas price.
  - `data`: `String` - (optional) Either a [byte string](https://github.com/AMTcommunity/go-vnscoin/wiki/Solidity,-Docs-and-ABI) containing the associated data of the message, or in the case of a contract-creation transaction, the initialisation code.
  - `nonce`: `Number`  - (optional) Integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.
 2. `String`: The passphrase to decrypt key.
 3. `String` - (optional) The method signature, if present, is to aid decoding the calldata. Should consist of methodname(paramtype,...), e.g. transfer(address,uint256)
 ##### Returns
    signed transaction in RLP encoded form [data].
 
 ##### Example
 Sample call
 ```js
 // javaScript console
 > params={from:"0x672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f",to:"0x258c7031c6edd49084c76504138687792e7935e8",value:web3.toWei(1),gas:"0xdbba0",nonce:"0xcf",input:"0x2018",gasPrice:"0xba43b7400"};
 > personal.signTransaction(params,"passphrase");

 {
   raw: "0xf87281cf850ba43b7400830dbba094258c7031c6edd49084c76504138687792e7935e8880de0b6b3a7640000822018820fe8a07b2e262f0ec673a76db030627038608eb4c20e1e7c13441955e43959b905a783a003bd115d5d231c706d9770cc6294c01beaca65b1e7e10b9af74e83f3b2951f9c",
   tx: {
     gas: "0xdbba0",
     gasPrice: "0xba43b7400",
     hash: "0xb8e65e83353609e261065a1c38ee6d4c2e832bd764243270a493c3cf9d4d0a9b",
     input: "0x2018",
     nonce: "0xcf",
     r: "0x7b2e262f0ec673a76db030627038608eb4c20e1e7c13441955e43959b905a783",
     s: "0x3bd115d5d231c706d9770cc6294c01beaca65b1e7e10b9af74e83f3b2951f9c",
     to: "0x258c7031c6edd49084c76504138687792e7935e8",
     v: "0xfe8",
     value: "0xde0b6b3a7640000"
   }
 }
```
Sample call with ABI-data
```js
 > params={from:"0x672cb82250c5b966dc9b1d29b7cd0ce0d32dae5f",to:"0xa5c46f2c099b381434ef4b922d15ebaa00ffac30",value:"0x00",gas:"0x2dc6c0",nonce:"0xcf",data:"0xa9059cbb00000000000000000000000088e4fc3c33a0487a108b2c824d5143e196b14b130000000000000000000000000000000000000000000000000000000000002710",gasPrice:"0xba43b7400"}
 > method="transfer(address,uint256)"
 > personal.signTransaction(params,"passphrase",method)

 {
   raw: "0xf8ad81cf850ba43b7400832dc6c094a5c46f2c099b381434ef4b922d15ebaa00ffac3080b844a9059cbb00000000000000000000000088e4fc3c33a0487a108b2c824d5143e196b14b130000000000000000000000000000000000000000000000000000000000002710820fe7a01ffeb7ff8d613425770eed6dfcaea0bcf5dedd718a95d10aa3752b0178280615a04eab5cb1f98cd07050f8efe2889f9e1b048c654332e699dd0b9acd6eae0301dd",
   tx: {
     gas: "0x2dc6c0",
     gasPrice: "0xba43b7400",
     hash: "0xadcf52b607639d63861e7b91eb534480c916b8a8fe580da5763d5083047b0b14",
     input: "0xa9059cbb00000000000000000000000088e4fc3c33a0487a108b2c824d5143e196b14b130000000000000000000000000000000000000000000000000000000000002710",
     nonce: "0xcf",
     r: "0x1ffeb7ff8d613425770eed6dfcaea0bcf5dedd718a95d10aa3752b0178280615",
     s: "0x4eab5cb1f98cd07050f8efe2889f9e1b048c654332e699dd0b9acd6eae0301dd",
     to: "0xa5c46f2c099b381434ef4b922d15ebaa00ffac30",
     v: "0xfe7",
     value: "0x0"
   }
 }
```

 ***
 #### personal.ecRecover
       personal.ecRecover(message, signature)
 ecRecover returns the address associated with the private key that was used to calculate the signature in personal_sign.
   ##### Parameters 
   1. `String` -  The original message 
   2. `String` -  The generated signData 
   ##### Returns
   `String` - The account address you used to sign
   ##### Example
 ```js
     > personal.sign("0xdeadbeaf", "0x9b2055d370f73ec7d8a03e965129118dc8f5bf83", "")
     "0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b"
     > personal.ecRecover("0xdeadbeaf", "0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b")
     "0x9b2055d370f73ec7d8a03e965129118dc8f5bf83"
 ```

 
  ***

 ### web3.shh
 
 ##### Example
 ```js
var shh = web3.shh;
```

 #### web3.vns.sendIBANTransaction
 ```js
var txHash = web3.vns.sendIBANTransaction('0x00c5496aee77c1ba1f0854206a26dda82a81d6d8', 'XE02VNSXREGGAVOFYORK', 0x100);
```
 Sends IBAN transaction from user account to destination IBAN address.
 ##### Parameters
 - `string` - address from which we want to send transaction
- `string` - IBAN address to which we want to send transaction
- `value` - value that we want to send in IBAN transaction
 ***
 #### web3.vns.iban
 ```js
var i = new web3.vns.iban("XE02VNSXREGGAVOFYORK");
```
 ***
 #### web3.vns.iban.fromAddress
 ```js
var i = web3.vns.iban.fromAddress('0x00c5496aee77c1ba1f0854206a26dda82a81d6d8');
console.log(i.toString()); // 'XE7338O073KYGTWWZN0F2WZ0R8PX5ZPPZS
```
 ***
 #### web3.vns.iban.fromBban
 ```js
var i = web3.vns.iban.fromBban('VNSXREGGAVOFYORK');
console.log(i.toString()); // "XE02VNSXREGGAVOFYORK"
```
 ***
 #### web3.vns.iban.createIndirect
 ```js
var i = web3.vns.iban.createIndirect({
  institution: "XREG",
  identifier: "GAVOFYORK"
});
console.log(i.toString()); // "XE02VNSXREGGAVOFYORK"
```
 ***
 #### web3.vns.iban.isValid
 ```js
var valid = web3.vns.iban.isValid("XE02VNSXREGGAVOFYORK");
console.log(valid); // true
 var valid2 = web3.vns.iban.isValid("XE03VNSXREGGAVOFYORK");
console.log(valid2); // false, cause checksum is incorrect
 var i = new web3.vns.iban("XE02VNSXREGGAVOFYORK");
var valid3 = i.isValid();
console.log(valid3); // true
 ```
 ***
 #### web3.vns.iban.isDirect
 ```js
var i = new web3.vns.iban("XE02VNSXREGGAVOFYORK");
var direct = i.isDirect();
console.log(direct); // false
```
 ***
 #### web3.vns.iban.isIndirect
 ```js
var i = new web3.vns.iban("XE02VNSXREGGAVOFYORK");
var indirect = i.isIndirect();
console.log(indirect); // true
```
 ***
 #### web3.vns.iban.checksum
 ```js
var i = new web3.vns.iban("XE02VNSXREGGAVOFYORK");
var checksum = i.checksum();
console.log(checksum); // "02"
```
 ***
 #### web3.vns.iban.institution
 ```js
var i = new web3.vns.iban("XE02VNSXREGGAVOFYORK");
var institution = i.institution();
console.log(institution); // 'XREG'
```
 ***
 #### web3.vns.iban.client
 ```js
var i = new web3.vns.iban("XE02VNSXREGGAVOFYORK");
var client = i.client();
console.log(client); // 'GAVOFYORK'
```
 ***
 #### web3.vns.iban.address
 ```js
var i = new web3.vns.iban('XE7338O073KYGTWWZN0F2WZ0R8PX5ZPPZS');
var address = i.address();
console.log(address); // '00c5496aee77c1ba1f0854206a26dda82a81d6d8'
```
 ***
 #### web3.vns.iban.toString
 ```js
var i = new web3.vns.iban('XE7338O073KYGTWWZN0F2WZ0R8PX5ZPPZS');
console.log(i.toString()); // 'XE7338O073KYGTWWZN0F2WZ0R8PX5ZPPZS'
```