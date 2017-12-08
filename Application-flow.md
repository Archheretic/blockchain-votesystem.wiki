## Intro
As can be seen in the pictures, there hasn't been put much work into styling the application.
This application is just a rough proof of concept to show the dynamics of how a blockchain based vote system can work. Many obvious changes to the application would need to be implemented before it could go into production.

One of the most interesting design decisions is that the host of this web server is also the sole wallet provider for this entire application. This is something we will address further in [Weaknesses and potential improvements](). 
## The application flow

![Main menu](https://i.imgur.com/vwCWXkw.png)

In the main menu the user is prompted with four choices.
In this prototype all of these choices are open for all users that access the web page.  

![Registering new voter](https://i.imgur.com/5PRndbx.png)
The first step would be to register as voter.
Here the user must write his/hers ssn, and a chosen password. 
When the user clicks submit the user is given an alert message that contains an url to this particular blockchain transaction (tx) address. It's important that the user saves this address, because it contains information needed for voting. 

In a real application, the voter registration would of course not work like it does here. The credentials would probably have been verified by [MinID](http://eid.difi.no/en/minid) or something similar. The ssn and password combination is really just something we did to get a unique combination.
In the backend the ssn and password is hashed with bcrypt, both the salt and the hash result is sent to the Voter contract constructor. In the Voter contract the hash result is rehashed with keccak256. The keccak256 hashing does probably not make the ssn and password any safer, it's actually a relic from an earlier implementation that we forgot to remove. A potential flaw with this implementation is that the hash is supposed to be an unique identifier, but we haven't researched if there is a potential for hash collision. More about the voters user credentials will be covered in [Weaknesses and potential improvements]().


![Voter contract tx on blockchain](https://i.imgur.com/QzfCeqP.png)
Here is picture of the tx on the blockchain, if you are interested you can explore it further [here](0x9c332d73ae312daf240772fe5a93c78c6c8c0390f646c6ffca4577df515488ba)

![Registering new election](https://i.imgur.com/vcQIBbX.png)
When registering a new election the user has to provide the block number that correlates to the time of when the application opened up for voter registration. When the user has filled in all the required information and clicks submit, the user will yet again get an alert message that contains the tx address. It is really important that the user goes into this tx and retrieves the contract address, because this needs to be distributed to the voters somehow so they can vote.

The way this works behind the scenes is that the application loops through every single blockchain block between the start block and the end block (if no end block number is provided it will use the last block in the blockchain). During this loop the application is looking for tx done from the wallet address used by this application. When it finds a tx it checks if it contains a contract. If it does it checks if the checksum of this contracts bytecode matches that of the Voter contract, it will then store the contracts address in an array. This array is used as a parameter into the Election contract and only Voters that vote from these addresses are considered valid voters. 

![Election contract on blockchain](https://i.imgur.com/9M5QbRS.png)
Here a picture of the election contract tx on the blockchain, if you are interested you can explore it further [here](https://ropsten.etherscan.io/tx/0xd0b5f8bb57d69064fca992c5b8851b3ae0a194616c75655ee56815824d85a639)

![Before submitting election contract address](https://i.imgur.com/xFvD42F.png)
To vote in the election the voters needs to submit the contract address of the election they want to vote on.

![Vote in election](https://i.imgur.com/pJPtZ5Z.png)
When the election contract is submitted they will get up the list of candidates they can vote on. To vote they need to include all their credentials including the address of their voter contract. 

Behind the scenes this application calls the Voter contract function vote(bytes32 candidate, address electionContract, string voterHash) in the Voter contracts. Before the actual vote is cast the Voter contract checks that the voterhash provided by the application matches that of the voter, and that the wallet address that calls this function is the same as the wallet address that created the Voter contract. If all of this is good, then this Voter contracts calls the Election contracts function voteForCandidate(bytes32 candidate). This time it's not the applications wallet address that is the sender, but the Voter contract address. The Election contract checks that the voter address is a valid voter in this election, if the election is still open for voting, that the candidate is valid, and that the voter hasn't already voted. 

![Successful vote](https://i.imgur.com/j7KTkWt.png)
Here is a picture of a successful vote, if you are interested you can explore it further [here](https://ropsten.etherscan.io/tx/0x16aa53c5d8f252c39de8c17e6e979ce9c2f47178ffeeac6e1f3bae2ade2edc95)


![Attempt at double voting](https://i.imgur.com/9eDHhhJ.png)
Here is an example of an unsuccessful vote, in this case the voter tried to double vote. You can explore it further [here](https://ropsten.etherscan.io/tx/0x56192c83a950b65420f4ab01c9a9ed2be7572a535cb7ac2b2db2bcbc40542056)

![Election results](https://i.imgur.com/c5UICrS.png)
To see the election results the user has to submit the election contract address, when that's done the results will show up. 

An interesting note is that there is no restriction in the Election contract on when its possible to see the election results. All state variables in a smart contract can be extracted (![solidity.readthedocs](http://solidity.readthedocs.io/en/develop/contracts.html#visibility-and-getters)). So by restricting the "getResults" function to only be callable after the election is completed would only make it harder for the common folks to review the ongoing election results. It is however possible to encrypt the result data in the election contract, but if that isn't done correctly it could certainly create quite a bit of distrust in the election. We have not done enough research to know if this could be done in way that doesn't require trust in the election providers. 

Due to this it's possible to see the election results as soon as the Election contract is published on the blockchain. If this is a good or bad thing is of course up to discussion, but it would certainly change the voting dynamics...

Here is an unrelated example of how a transaction looks before it has been put into a block by a miner.
![Transaction before getting mined](https://i.imgur.com/sWx9asX.png)


# References:
solidity.readthedocs. (n.d). _Visibility and getters_. Localized 03. December 2017, on
http://solidity.readthedocs.io/en/develop/contracts.html#visibility-and-getters 