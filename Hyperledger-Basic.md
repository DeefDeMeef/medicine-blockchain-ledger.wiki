# What is Hyperledger Fabric

Hyperledger Fabric is an open source, permissioned blockchain framework. The game-changer is that this framework is modular and offers unique identity management completely out of the box. It also is the most widely used private blockchain. Used primarily in enterprise settings to make transactions between multiple businesses more seamless and efficient. To accommodate each cases custom needs, Fabric uses their modular design which means that businesses can plug in different functionalities to suit their particular needs.

### A couple of benefits of HyperLedger Fabric
1. Open source
This framework is hosted by the Linux Foundation and it has an active and growing community of developer.
2. Permissioned
The networks created by Hyperledger Fabric are permissioned. This means that all participants identities are known and authenticated. This functionality is useful in for example the healthcare, like our solution.
3. Performance
Because of the consensus mechanism Hyperledger Fabric can support quick transactions.

## How does Hyperledger Fabric work?
A Hyperledger Fabric network is comprised of unique organizations or members that interact with each other on the network. Each organization has a fabric certificate authority and peer nodes. The transaction flow start when a client sends a transaction propasal to other peers. Our client in this project is the backend REST API that can communicate with the smart contract, this contract then sends the information to the network.

![](!https://imgur.com/KlNH98k.png)