Our solution of a distributed voting system lets users log in, possibly with BankID as this is already a prevalent method to log in safely, and register their vote in upcoming elections. It might be advantageous for the application to also be in the blockchain, but that might not be possible, depending on which blockchain is chosen. 

**Advantages:**

As mentioned elsewhere, the primary advantage of such a system is that it makes election tampering much more difficult.

Also, it would presumably be cheaper to hold electronic elections. Naturally there are costs associated with electronic elections as well, for example in the form of transaction fees, and you would still need to hire people and rent locations, but to a lesser degree than with a traditional election. 

There is a possibility it would lead to increased voter turnout. By making it easier and less time consuming to cast a vote, our hope is that more people would choose to participate in the democracy. However, there is no research to support this: “ Internettstemmegiving (...) i seg selv bidrar [ikke] til å øke valgdeltakelsen“(1)

Further, this system could lead to reduction or elimination of spoiled ballots. In a typical election there is always a certain number of discarded votes, for example because there was no place and date written on the ballot, or because the ballots arrived at the counting location too late. There are sometimes strange circumstances that lead to legitimate votes being discarded(2), and such circumstances could be significantly reduced with an electronic solution, as there would be much less bureaucracy and fewer opportunities for human error.

Finally, it would be far easier for those with vision and motion impairments to vote. These people rely on election functionaries to be able to cast person votes, and as such, they can not cast their votes secretly. By using computers to vote, they can increase the size of candidate names, or have them read out loud using text-to-speech software. (3)

**Disadvantages:**

In Norway there is a legal requirement that elections should be "free and fair". By allowing people to vote in uncontrolled circumstances, it is no longer possible to guarantee that they are not forced to vote a certain way, or that they are not selling their votes.

It still needs to be possible to cast a vote for those without a computer or an Internet connection. Until there is 100% coverage of computers and Internet for people eligible to vote, there must be some sort of voting location, even if the same electronic voting system is used there. Some voters may also refuse to vote electronically regardless of how well it is facilitated for them.

There are 4 types of election in Norway: Stortingsvalg, Fylkesvalg, Kommunevalg, and Sametingsvalg. These are all conducted in slightly different ways, and there are limitations to who can vote in which elections. These are nuances we would have to consider that would necessarily make the application more complex than if you were to, for example, only consider Stortingsvalg. 

**Challenges:**

Secure implementation: There are many technical challenges to making this doable in a completely secure manner. Regardless of how safe the blockchain and application is, there are other factors beyond our control. For example, traffic between user and serveraplication could be intercepter, or a users device could be infected by malware specifically designed to compromise the voting system.

Finding the right blockchain: If the Bitcoin blockchain could be used for the ballots, then it is probably the best candidate; most computing power, longest lifetime, but is it the safest, and is it even suitable? 




1:

Hva gjør og mener velgerne:

https://www.regjeringen.no/globalassets/upload/kmd/komm/rapporter/isf_internettvalg.pdf

Fetched 20.11.2017


2:

Elektronisk stemmegivning - utfordringer og muligheter:

https://www.regjeringen.no/globalassets/upload/kilde/krd/rap/2006/0003/ddd/pdfv/272294-elektroniskstemmegivning.pdf

Fetched 20.11.2017

3:
Enkelt e-valg:

https://forskning.no/meninger/kronikk/2011/09/enkelt-e-valg

Fetched 20.11.2017