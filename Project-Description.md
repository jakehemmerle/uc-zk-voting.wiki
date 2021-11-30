We are building a quadratic funding module for the Substrate blockchain framework. Quadratic funding is the mathematically optimal way to fund public goods in a democratic community. Members crowdfund projects, and the projects are matched to a certain amount with public funds. This module is composed of a few parts.​

Firstly, we need to implement the quadratic voting algorithm. This uses zero knowledge voting in order to prevent collusion and bribery, and this can formally be referred to as MACI (Minimum Anti-Collusion Infrastructure).​

Next, we would implement a mechanism for Sybil resistance, such that it is very difficult for one person to vote multiple times (eg. with "one wallet, one vote", anyone can split their coins up to multiple wallets and vote multiple times).​

Next, we need to implement the quadratic funding algorithm (known more formally as the Constrained Liberal Radicalism, CLR, algorithm). This will compute which projects get how much money based on the number of votes and crowdfunded assets.​

Finally, we will build a UI so that users can interact with an example.​