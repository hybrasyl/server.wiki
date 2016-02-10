## Description
Instructs the client to disconnect from the current server and connect to a new server.

## Syntax
| Data Type | Value             |
| --------- | ----------------- |
| `Byte[4]` | `AddressBytes`    |
| `UInt16`  | `Port`            |
| `Byte`    | `RemainingLength` |
| `Byte`    | `CryptoSeed`      |
| `Byte`    | `CryptoKeyLength` |
| `Byte[]`  | `CryptoKey`       |
| `Byte`    | `NameLength`      |
| `String`  | `Name`            |
| `Int32`   | `ID`              |

## Parameters
_AddressBytes_  
A byte array of the IP address the client should connect to.

_Port_  
The port the client should connect to.

_RemainingLength_  
The number of bytes remaining until the end of the packet. This value should be `7 + CryptoKeyLength + NameLength`.

_CryptoSeed_  
The client's encryption seed.

_CryptoKeyLength_  
The length of the client's encryption key.

_CryptoKey_  
The client's encryption key.

_NameLength_  
The length of the client's name.

_Name_  
The client's name.

_ID_  
The client's unique identifier.