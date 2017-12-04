There are many ways to design a blockchain based voting system. 
In this page we will explain the core design of our system and briefly explore another design that is more inline with the blockchain paradigm. 

- [Our system](#our-system)
    - [Trust-less?](#trust-less)
    - [Secure?](#secure?)
- [A proper dapp vote system](#a-proper-dapp-vote-system)

# Our system
One of the most interesting design decisions is that the host of this web server is also the sole wallet provider for this entire application. In some ways this makes the system a centralized voting application with decentralized storage. Only the host servers wallet is allowed to interact with the Voter contracts vote function. In that way only the host wallet can indirectly mutate the state of the Election contract. However no password are stored on the server application and it needs a users credentials to actually be able to vote through a Voter contract. 

In many ways we could say that this system is a hybrid between the old client-server paradigm and a proper decentralized application (dapp). 

## Trust-less?
The perfect blockchain vote system should take trust completely out of the equation.

The contracts bytecode is retrievable from the blockchain, so there should be no way to cheat the system by modifying the source code before publishing them to the blockchain. The functions for retrieving election results are open for everyone, and in reality all state variables are actually retrievable. So it shouldn't be hard to check if there exists more or fewer valid voters in the system then the amount that is entitled to vote.   

While the backend code is open source, there is really no way for the public to know if this is the actual code that runs backend during an election. However since all transactions are visible on the blockchain it should theoretically be possible to expose cheating, this would however probably require people to step forward and tell what candidate they actually voted for.      

### Secure?
If we exclude methods like death threats, buying voter credentials etc... and attack this from an IT point of view there is still angles to work.

The greatest angle is of course to compromise the server that the vote systems back end is running on. I won't go into much detail here, because it's really up to the service provider to secure their system. However there is no hiding that in a more perfect vote system it would not exist any software that was needed to run on a centralized server, so this one of the flaws with our system.

Angle number 2:
There is three components needed to be able to vote for another user. Their contract address, their ssn and their password. It's possible to retrieve all Voter contract addresses together with their identifyingHash and salt from the blockchain. This can be done by using pretty much the same source code that our application uses when it pulls down Voter contracts from the blockchain to feed them into the Election constructor.

So in many ways the security of the voter credentials can be compared to a database that has already been breached. Attempts at cracking the identifyingHashes could be done before the election takes place. While this is of course a big issue, cracking these hashes is easier said then done. The Norwegian equivalent of ssn (Norwegian national identification number) is 11 numbers long, not all number combinations are valid, but there's still a lot of valid combinations. The voting system applications current state does not enforce a proper password policy, so this would need to be implemented. The ssn, password and salt are hashed together by running 10 rounds of the very slow hashing algorithm [bcrypt](https://en.wikipedia.org/wiki/Bcrypt), + a bonus round of [keccak256](https://en.wikipedia.org/wiki/SHA-3). If the ssn is unknown and the password is strong, there is a very good chance that the hash won't be cracked in the foreseeable future. [The Norwegian equivalent of ssn is not considered sensitive information or confidential information.](https://www.datatilsynet.no/rettigheter-og-plikter/overordnet-om-rettigheter-og-plikter/fodselsnummer/)
If the crackers could get access to list of valid ssn their chance of creating a valid hash would greatly improve. 

It's quite clear that this is not the way to deal with Voter security, and the design of this system is breaking with the [inbuilt ECDSA key pair security used by the Ethereum blockchain.](https://blog.coinfabrik.com/wp-content/uploads/2016/06/ECDSA-Security-in-Bitcoin-and-Ethereum-a-Research-Survey.pdf)
We mentioned in the intro that the design of this system is a hybrid between the old client-server paradigm and a proper decentralized application (dapp). In that regard we can say that this hybrid got some unhealthy attributes.
If we was supposed to improve upon the existing design we would probably need a local database for storing the voter credentials, never expose these to the blockchain, and simply rely on the wallets address. This is however an extra step towards a centralized architecture and a system that require even greater trust in the service provider.

# A proper dapp vote system
The proper way to make a blockchain based vote system would be to truly embrace the blockchain inbuilt security system and skip having a back end application all together. 
The react client could still be served by a normal server, but preferably it should be served through theInterPlanetary File System (IPFS). In IPFS merkledag is the replacement of IP, and instead of going to a specific IP address, you retrieve the data (webpage client) through a unique hash that represent that specific data in the IPFS distributed network (https://www.youtube.com/watch?v=HUVmypx9HGI). Since the client code is open source people could also host it themselves, or simply create their own interfaces to interact with the smart contracts.

In a system like this every user would need their own wallet address. In Norway a hardware wallet like [trezor](https://trezor.io/) could be issued in the same way that they issue passports. [These wallets can interface with the vote systems webpage client](https://blog.trezor.io/new-trezor-chrome-extension-re-enable-when-prompted-in-your-browser-5559d993a337). One huge risk with this system is that every voter is responsible for their own wallet, and once an Election contract is published on the blockchain, the list of valid voters should be immutable. This means that anyone that lose their wallets can't vote in that election. The alternative is having a backdoor into the Election contract that allows for manipulation of the validVoters array, this could however cause huge trust issues about the entire election.
To prevent this good routines would need to be created, to ensure that the voter population would have safe/secure backups of their wallet that isn't compromise-able by others. 

This is still not a trust-less system, because the voter demographic still have to trust that their wallet address is marked as a valid voter address in the Election contract. Errors/cheating in this is fortunately very easy to discover, and if the Election contract had logic that made it possible to publish it in advance of the election then people would have time to verify that they was a valid voter in that Election.