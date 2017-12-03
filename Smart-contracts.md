This application is based upon two smart contracts, Election and Voter. These are written in the contract language Solidity.
## Voter
As the name might imply the Voter contract contains all the logic related to Voter. The voter contract was created to ensure that every voter is who they say they are. This can actually be solved in multiple ways, but by having a contract for Voter alone makes it easier to verify who's allowed to vote in advance of the election/elections.

## Election
Contains the state of the election, this includes candidates, valid voters, who has voted, how long until the election expires. The way Election keeps track on who's valid voters is by taking an array of Voter addresses as a constructor parameter.
To be honest it would be quite easy to improve the performance of this contract. This contract contains two arrays: Voter[] validVoters and Voter[] voters, the later being an array of voters that actually has voted.
Looping through arrays to see if a voter has voted is very inefficient, and requires unnecessary amounts of gas. A big improvement would be to create a mapping (equivalent of hashmap), that use the voter address as key, and a struct as value. The struct could contain two variables: boolean hasVoted and Voter voter. 

## Smart contract compilation
The source code for these contracts are is in the file Election.sol.
To compile these contracts we use the Solidity compiler solc. 
```sh
$ solc Election.sol --combined-json abi,asm,ast,bin,bin-runtime,clone-bin,devdoc,interface,opcodes,srcmap,srcmap-runtime,userdoc > contracts.json
```
We have not extensively researched all of these compiler flags, and some of them might not be needed for this program. However there is some that is especially noteworthy:
* bin: Binary of the contracts in hex. This is the code that we place into the contracts to give them logic.
* abi: Application Binary Interface, this makes us able to interface with the contract.
* bin-runtime: Binary of the runtime part of the contracts in hex. This is what we use when we create and compares checksum with the contracts that we pull down from the blockchain.
* combined-json: Puts the compilation result into json format, a lot of the compiled data isn't json formated, but by putting it into json sections makes it easy to interact and get the compiled result. To create the actual json file we have to pipe it with > contracts.json