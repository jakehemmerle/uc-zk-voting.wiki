## Project Members
1. [Jake Hemmerle](https://github.com/jakehemmerle)
2. [Trent Meyer](https://github.com/trentmyr)
3. [Brandon Spears](https://github.com/bsp3ars)

## Project Advisor
Prof. Will Hawkins

## Project Abstract
Crowdfunding has a big flaw. Many crowdfunding campaigns have several projects that users can donate to, and a pool of funds that will be distributed to those projects. The issue lies within the method for distribution. Historically, funds have been distributed as a "matching" pool that gives money to projects based on how much money was donated to them. This can be seen as a 1:1 distribution, 1 dollar of user donation = 1 dollar from the matching pool of funds. This may seem fine, but there is an issue with fairness. Some project "A" could garner 1 donation worth $1000, and some project "B" could get 500 donations worth $1 each. Using the 1:1 method, A would receive $1000 from the pool, while B would get a measly $500. Clearly more individuals want B to succeed, but A ends up better off because someone more wealthy wants it to succeed.

There is a much better system out there that solves this problem, it's called Quadratic Funding (QF). A crowdfunding campaign utilizing QF ensures that the matching pool of funds is distributed democratically across projects. This is done by interpreting each donation from a user as a "vote". The users are still donating to the project, and all the money they put forward will 100% go to the project they desire. The difference is the quantity of votes, and the dollar amount for each of those votes are taken into account when the matching funds are distributed. By adding up the votes and their amounts, and performing some extra math along the way, we can assign a "voting power" to each project. The funds distributed to that project is a simple ratio of: (voting power of an individual project)/(total voting power of all projects). In the end, this system ensures that everyone's vote counts, no matter how much money they put forward to a project.

Our project will be to design and implement a crowdfunding system utilizing quadratic funding. We will build this system over top of a blockchain. Specifically, as an extension ("pallet") over the Substrate blockchain framework. Our pallet will provide the functionality from starting and setting up the crowdfunding campaign, all the way to democratically distributing the funds.