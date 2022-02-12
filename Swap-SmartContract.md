# Design Documentation
## Create and Deposit Notes
## Participation Notes

# List of Tasks to be done
* Check if the contract name exists in the format || if the address has been passed, then check the format along with it 
* pull the contract structure from the db, check if the type is right 
* From the contract structure, calculate the token swap amount.. if it is less than the minimum price of the swap token, reject as noise 
* Check if the token to be swapped exists on the address where the swap is happening, else reject as noise 
* Pass the token swap amounts to the functions executing the token transfer 
* Make entries into the Smart Contract database tables


# Execution Progress
1. Create and Deposit for Swap Smart-contract done.

## Testing issues 
1. Collect all the database commits for an operation together in a 
2. Use DRY principle and refactor code - duplication checks, Messages sent to SSE, 

## New changes in the design 

* Every smart contract where the smart contract holds money on behalf of an account has to have its own account balance 
* Every transaction should create its own independent line in some relevant table so that if that line is deleted, the transaction is rolled back ... balance correction for previous entry is mandatory 
* Internal transactions like contract trigger winners, deposit returns ie. Transactions that have happened in our database but are not on the blockchain with a txid ... this is being done so that we have a historical record of all the transactions that have happened in the databases 
