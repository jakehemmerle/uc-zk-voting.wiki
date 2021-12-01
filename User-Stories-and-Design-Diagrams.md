## User Stories
1. As a crowdfunder, I want to be able to use the application to fund a project and know that my funding will be honestly matched.
2. As a crowdfunded project, I don't want other projects to recieve more funding because they bribed voters or collude.
3. As an entity who is matching crowdfunded projects, I want the funds to be to be distributed democraticly, fair, and honest.

## Design Diagrams
![Diagrams](https://github.com/jakehemmerle/pallet-quadratic-funding/blob/master/design_diagrams/diagrams.jpg)

### Diagram 0
This is a very basic outline of how quadratic funding works. As input we take a pool of funds, votes from the users, and "QF parameters" that are needed to properly disperse funds. As an action we take these inputs and calculate how funds should be distributed. Finally, money is allocated based on said calculations.

### Diagram 1
Very similar to diagram 0. This time we show that voting is a process instead of just an input. The last two steps are the same as diagram 0.

### Diagram 2
Much more detailed version of the quadratic funding process. We show that the input parameters from before are similar except that "votes" have become "who is allowed to vote". These parameters originate from a "chain governance", this would be the organization that sets up the quadratic voting process. The inputs are used to create a smart contract which is what starts the quadratic voting process. The voting process is shown differently in this diagram. The user voting is shown as an action at the bottom, which causes said vote to be recorded on the blockchain. This process of taking in votes happens until the voting time expires, or by some other measure. Next, a calculation is performed to figure out how the funds should be dispersed. Finally, the funds are dispersed on-chain.