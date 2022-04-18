# Summary
Our codebase lives in a different repo. Within that codebase is everything you'll need to spin up your own local blockchain. We have implemented a pallet into that blockchain that will facilitate voting. The entire voting process can be completed from a single computer. There will be a command-line start up process for the blockchain, and a web-based user interface to interact with said blockchain.

### Resources
blockchain codebase: https://github.com/jakehemmerle/pallet-zk-voting
UI codebase: https://github.com/substrate-developer-hub/substrate-front-end-template

# Preparation
Install Rust onto your machine, follow these [rust setup instructions](https://github.com/jakehemmerle/pallet-zk-voting/blob/main/docs/rust-setup.md)

Install [Yarn](https://yarnpkg.com/)

Clone the pallet-zk-voting repo

Clone the substrate-front-end-template repo

# Run the blockchain
Build and start the blockchain by executing the following within the pallet-zk-voting repo
```sh
cargo run --release -- --dev --tmp
```
# Run the UI
Build and start the UI by executing the following within the substrate-front-end-template repo
```sh
yarn install; yarn start
```

# (Supplemental) Using a Pallet
Pallet like this one are interfaced with through the "Pallet Interactor" which can be found on the UI provided by Substrate. All pallets are listed in this section, with their "extrinsic" (external) functions listed for each pallet. All extrinsics for the Quadratic Funding pallet ***must*** be signed to go through successfully. The pallet needs to keep track of who is who to ensure a smooth voting process.

# Begin the Voting Process
A voting round must be started and stopped by the same user, called the **Coordinator**. To start a voting round, navigate to the **Pallet Interactor** select the **quadraticFunding** pallet and the **startRound** extrinsic. The wallet amount of this user will be near-entirely distributed to all the registered projects at the end of the round. The events stream will output the voting round ID (RoundID), keep track of this.

# Create a Project
Crowdfunding can only occur if there is something to vote on! To create a project, switch to the user who should be the "project owner". They will be responsible for registering project to the voting round. **NOTE:** A user can only be the project owner of *ONE* project.
In the **Pallet Interactor** select the **quadraticFunding** pallet and the **createNewProject** extrinsic. Enter the name of the project and the destination account ID. This destination account is where the funds for that project will be distributed at the end of the round. The events stream will output the project ID (ProjectID), keep track of this.

# Register a Project
Projects can not be voted on unless they are registered to the voting round. To register a project go to the **Pallet Interactor** select the **quadraticFunding** pallet and the **registerProject** extrinsic. Enter the ProjectID of the project you are the owner of, and the RoundID of the voting round you'd like your project to participate in. The events stream will output the RoundID and ProjectID together to confirm your project was registered successfully.

# Vote
The fun part! As a user go to the **Pallet Interactor** select the **quadraticFunding** pallet and the **vote** extrinsic. Input the RoundID you're participating in, the ProjectID you want to fund, and the balance you'd like to put toward that project. The balance is a 128 bit value, meaning it expects a very large number, **input raw balance, not units**.

# End the Voting Process
Once the Coordinator has determined voting should end, they can stop the round which will trigger the distribution process. As the Coordinator, go to the **Pallet Interactor** select the **quadraticFunding** pallet and the **endRound** extrinsic. After submitting the transaction the distributions will start, this may take some time if there are a lot of votes to tally!

# (Supplemental) Success!
At this point, you should see all the funds distributed to their destination accounts. It's okay that the Coordinator still has some funds left over, we have to leave a very small balance in their account to ensure gas can be paid for and distributions are always successful.


