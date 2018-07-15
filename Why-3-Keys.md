There are a limitless number of possible keys that can be used in a [Multi-Signature](https://en.bitcoin.it/wiki/Multisignature) system. Our system is focused on the average user, in both technical ability and resources.  The decision to use 3 of 3 (3/3) mult-siganture was made for several reasons:
* It is easy to decrease a higher key number system to a lower number of keys, but harder to increase the key system.       
* Any less than 100% key based system gives up security in exchange for being more accessible. Less than 100% key systems requires that the end user protect all keys, but that an attacker only get less than 100% keys.
* Most people have 2 devices near them and requiring 3 keys forces them to search for a 3rd device, or compress the system to a 2/2 key system in practice. 
* Any more than 3 keys might be too much work or too complicated for regular use, and any security measure that isn't easy to use isn't secure in practice by most people.
* Any less than 3 keys might not be a secure system to due point 3. It is always best to go with a higher key system as a base due than go lower due to point 1. 

These reasons are all specific to our use case, not necessarily indicative of all multi-signature schemes. 