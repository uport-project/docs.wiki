To create uport connect functionality in any stack, the following building blocks are needed:

1. JWT library, wrapped for DID functionality with support for EC DSA signatures on the secp256k1 curve [Example JS implementation].(https://github.com/uport-project/did-jwt)
1. A way to resolve DID JWTs 
   1. [android SDK resolver](https://github.com/uport-project/uport-android-sdk/tree/develop/did)
   1. [W3 DID Resolver spec](https://w3c-ccg.github.io/did-spec/#did-resolvers)
1. A way to Sign JWT's using the secp256k1 curve. 
1. Poll chasqui for updates
   1. dApp generates a random topic id randomIdDapp (ie: 1234-5678-9082)
   1. dApp presents the user a QR with callback: /message/{randomId}
   1. dApp subscribes to topic randomId, waits for address field.
   1. uPort Mobile app generates a random topic id (ie: 9923-1234-3234)
   1. uPort Mobile app subscribes to topic randomIdMobile
   1. uPort Mobile app scans URL from QR code
   1. uPort do a POST to the URL /message/{randomIdDapp} (callback scanned URL) with "address": "<address>" and "callback": "<randomIdMobile"> as body parameter
   1. dApp app gets the address and the callback for the mobile app, and deletes the topic from the messaging server with DELETE /topic/{randomId}
   1. ![](https://raw.githubusercontent.com/uport-project/lambda-chasqui/master/diagrams/img/topic.seq.png)
1. Use [pututu](https://github.com/uport-project/lambda-pututu) if you want to send push notifications to the uPort mobile user.


**References**
* [DID Spec](https://w3c-ccg.github.io/did-spec/)
* [A way to sign (android)](https://github.com/uport-project/uport-android-signer)
* [Android SDK, reference implementation](https://github.com/uport-project/uport-android-sdk)

