### Preface
For this project, we decided to use the already existing Ethereum blockchain. This was mainly due to convenience while working with Solidity for the smart contracts and not needing to run our own full node for a private blockchain during development. However, it is not certain that we should run it on the public blockchain as opposed to our own private Ethereum-based cluster.

## Ethereum - Why is it not ideal?
The irrefutable nature of an added block in Ethereum could be a disadvantage in the context of a voting system. Let us assume the scenario where a third party has forced their hand in the vote by threatening a significant amount of the population unless they vote as demanded. With the public Ethereum blockchain, there would be little to no way of reversing this once it would’ve come to light. This would muddle the result of an entire election. If we implemented a private blockchain, we would have far more control over what transactions would and wouldn’t pass through into the blocks themselves.

### What about our own blockchain?
It would not be feasible for us to use our own public blockchain. It would likely start out small, and if this is the case, it would be possible for those with a lot of computing power to control what gets added to the blockchain or not as their majority would force consensus. (51% problem) Because the integrity of a vote is of the utmost importance and there is much incentive to disrupt it, making it so easily sabotaged would be a high risk in our voting scenario. (Bitcoin Wiki, n.d)

### Alternative 1 - Fully private blockchain
One of our main alternatives here are to go with a fully private blockchain. With a fully private blockchain, there is one central actor with executive control over what gets and what doesn’t get written to the blockchain. In the context of a voting system, this would in theory provide much needed security to the voting process and would let this central body make changes if needed. (Buterin, V. 2015). However, this central body might not be trustworthy and so the public could have little faith in the fairness of the vote.

### Alternative 2 - Consortium based blockchain
A middle-ground alternative would be a consortium based blockchain. In this scenario, there are several actors which form a consortium that decides what does and does not get added to the blockchain. It is still possible for such a consortium to conspire against the population, but with further decentralization and more consensus it would be harder to do so (Buterin, V. 2015).


## Further reading
For further reading, Vitalik Buterin has written an excellent blog post about the differences between public and private blockchains. This blog post also serves as the main citation for this page. https://blog.ethereum.org/2015/08/07/on-public-and-private-blockchains/

Buterin, V. (7. Aug 2015) “On Public and Private Blockchains”, last retrieved 07.12.17 from https://blog.ethereum.org/2015/08/07/on-public-and-private-blockchains/

Bitcoin Wiki (n.d) “Bitcoin Weaknesses”, last retrieved 07.12.17 from
https://en.bitcoinwiki.org/wiki/Bitcoin_weaknesses?mobileaction=toggle_view_desktop#51.25_attack
