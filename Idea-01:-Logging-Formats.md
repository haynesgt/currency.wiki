For the purpose of managing transactions, logs of the transactions are important in order to do error recovery and to correctly keep track of resources that are traded.

Here are some example log ideas.

[0] Account A has 13000 credits
[1] Account B has 5000 credits
[2] 1000 credits are transferred from account A to account B
[3] Account A now has 12000 credits, account B now has 6000 credits.

We need persons A and B to be able to verify that the transaction has taken place correctly.

Here is a draft system:

A server has a list of numbers of credits in accounts.
Account A can submit an authenticated request to the server to transfer 1000 credits to account B.
The server verifies that account A has enough funds, and if so, subtracts 1000 credits from account A and gives 1000 credits to account B.
The users of accounts A and B can both log into the system and see how many credits they have, and they can see from whom they have received credits.

This system has several drawbacks. In general, it requires that A and B trust the server, but servers may be hacked, and it may be hard for them to determine which servers are worthy of trust. As well, it requires everyone to depend upon one centralized server, which may be unable to serve all requests simultaneously.

