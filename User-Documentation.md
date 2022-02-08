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

# Begin the Voting Process
In the UI navigate to the pallets section(?). Execute the prepareVoting() function with the parameters you would like, blockheight is how long the voting process will last. The user you execute this function will be the voting operator.

# Vote
Switch users and go back to the pallets section(?). Execute the signUp() function to be entered into the voting process. Execute the vote() function to case a vote. 

# View Results
Once the predetermined blockheight is reached, the most recent block will contain the results. This should be visible in the events pane on the UI.


