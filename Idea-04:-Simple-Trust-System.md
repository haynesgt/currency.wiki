System Layout:

Each server does the following:
- Keeps a public record of transactions and balances
- Keeps a list of other servers
- Accepts requests to add transactions

The transaction structure contains a list of previous transactions, a delta, a result, a timestamp, and a signature of the transaction.

Clients can send their transactions to the server, and wait until enough servers seem to have accepted their transaction in order to accept that their transaction will not be reversed.

## Architecture

Modules: Transactions, Balances, Friends, HTTP

The Transaction module:
- GetAllTransactions: returns all the transactions
- AddTransaction: adds a transaction

The Balances module:
- GetAllBalances
- ModifyBalance

Friends
- AddFriend
- BroadcastToFriends

HTTP
- Serve