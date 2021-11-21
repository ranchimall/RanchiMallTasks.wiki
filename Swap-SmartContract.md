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
