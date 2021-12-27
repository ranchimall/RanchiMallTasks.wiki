# Discussions

1. If there is increasing consumption of something, there is an increasing demand for the ownership of it. 

2. Valuation can also be seen as demand for ownership of an Economic system - How many people are willing to own a piece of RanchiMall at $1500 per token 

3. If we can create increasing consumption, it will automatically lead to increasing valuation 

4. So economic system is created with the underlying principle that increase consumption and you will get increased valuation 

5. In this implementation we got to specifically define metrics for consumption and valuation, if we can do so then as consumption increases valuation will automatically increase. There is no need to approach an external investor as the system is itself attracting new investors who are getting increasing valuations

# Execution Plan
## Sections in Webpage

- Overview section : Top view for everything
- Production valuation section : This contains all the details how to do production valuation
- Consumption Valuation section: This contains details how to do consumption valuation
- Ownership Token Section: This contains details how to do ownership tokens, and links to smartcontract data
- Reserve Pool section: This contains details of reserve pools
- Conversion of tokens section: This contains details on how to do conversions for different tokens

## Steps
1. Start with Standard  UI for page layout
2. Then apply Standard Operations
3. Then create the above sections
4. Apply Standard Components for individual user interactions as needed

## UI changes 
### Overview page 
It gives you an overview of important statistics. 
* Section 1 - System valuation, Number of tokens issued, per token system valuation
* Section 2 - Production valuation | Total intern payments, server costs, marketing costs 
* Section 3 - Consumption valuation | Valuation of per unit consumption, the total number of units consumed
* Section 4 - Reserve Pool | Number of rupee#, BTC, ETH, FLO 
* Section 5 - Smart Contracts used, address, deposit format, participation format, last transactions 
* Section 6 - Invest into production valuation, Invest into consumption valuation and instructions 

Note - In the token swap implementation for the Economic system, the reserve pool address will be the one depositing the swap token.  

## How to configure Economic system for any product
### Select hypothetical values for the following
- Per unit consumption valuation
- Number of tokens
- Initial Valuation per token
- Production valuation
- Token release schedule
- List of smartcontracts to be created
- What is  Reserve Pool
- Who is the initial anchor investor

### Values selected for Article economic system
- Per unit consumption valuation: Rs 10 per vote
- Number of tokens in all : 10 million
- Initial Valuation per token : $0.01 per token
- Production valuation: USD 2300 USD per month (1000 USD people charges; 1000 USD marketing costs; 300 USD server costs)
- Token release schedule: Roughly 230000 tokens per month for the first 4 months, if the valuation of token goes up by then, the number of tokens released will the actual production costs per month divided by per token valuation
- List of smartcontracts to be created: One way swap to convert rupee# into article#
- Reserve pool: F5ytRKeT16od1sT2i5og3fRwKCxrjbQZhL
- Initial Anchor Investor - Rohit Tripathy


## Additional notes 
1. One swap contract to swap article tokens against rupee tokens. The contract will source a price from an FLO address for the first 3 months and then through a market-determined mechanism delivered through an API after that

## Things to do
1. Create the market mechanism for per token price determination 
  - We  will initially increase the token price by one percent per month for 12 months .. that is .. 0.0001 USD per month for first 12 months. In case the demand of article tokens increase by 100% of USD 2300 expected costs per month, then this will increase by 2% per month .. that is .. 0.0002 USD per month .. 5 year schedule .. the article per token price will increase by 1% per month is demand is normal, and will increase by 2% per month is demand is abnormal. Abnormal demand is more than 100% increase in total value of token investment offers compared to previous month. Normal increase is any increase in total value of token investment offers below 100% of previous month. We expect 5 years to be the expected time when investors can get an exit from their token unless another smartcontract independently gives them liquidity.
2. Create the per token price communication mechanism to the swap smartcontract
  - Create a Javascript that will update cloud object value in some cloud address by 1% or 2%  per month depending upon the investment offers. The smartcontract will get investment offers information by reading the number of rejects due to non availability of article tokens in smartcontract. If the number of rejects is more than 100% of the last month article token sales, it is classified as abnormal demand, and the price per article token for next month will increase by 2%. The swap smartcontract will read a cloud address to find out the price to be applied at any time. And the JAvascript will update this cloud address once a month.

3. Create cloud addresses for static information
4. Webpage should create mechanism to collect production costs
  - Collect Intern costs  .. collect marketing costs .. collect server costs .. each of them is a cloud address (create cloud address for each of them). We need to capture these costs through rupee# expense head. Any marketing expense will need approval and then expense disbursal smartcontract will release rupee# for it. All these  expenses have to come in the webpage.
5. Token release schedule would be through a smartcontract. Intially the tokens will be automatically released when production valuation is available. When consumption valuation is higher it will be released algorithmically (we need to figure out how to do this). 
  - When we reach consumption valuation stage, the annual token inflation rate cannot be more than 2% of total tokens in circulation. This 2% will go for payment of system costs. Alternately we could do a 0.01 % transfer fees that will go for payment of production costs for every transaction.
6. Webpage should collect data to prepare consumption valuation (number of votes per article and the quality score attached to it)
7. Wepgage should integrate with market (which will be swap smartcontract). Initially we need rupee# to article# conversion. Later we need article# to rupee# conversion 
8. Do smartcontract closure so that the balance can come to original depositor when we change from fixed FLO address Oracle to dynamic API based Oracle. We can also do dynamic data through cloud address too.

## How to do Oracle

1. Delivered through a FLO Address
2. Delivered through Cloud Address
3. Delivered through API

## Extension of token system to include Merkle Balance
1. The token system currently ony has blockchain balance for a FLO ID. We will have to include Merkle Tree balance in a FLO ID total balance. Merkle tree balance can be positive or negative. Blockchain balance will always be positive. A FLO ID can be given money either directly on the blockchain or in the merkle tree. When a balance is given in the merkle tree the giver must have previous balance either in the merkle tree itself, or in the blockchain. The total balance of the FLO ID will be sum of blockchain balance and merkle tree balance.
2. The merkle root of the merkle tree is the summary hash of individual hashes of all transactions on the merkle tree. 
3. Every transaction will not have transaction hash, but merkle path and merkle root which is unique identifier information. The merkle tree system will show a running balance of all FLO IDs. The system balance checker will simply read that balance through an API.
4. The FLO ID token system balance checker will now check for FLO blockchain balance and FLO merkle tree balance. An additional incorporation message will be needed in blockchain to command balance checker to look into merkle tree for full balance.
5. Merkle transaction unique identifier is combination of merkle root, and merkle path of the transaction to the root. 
6. When a new merkle tree is being contructed, the merkle root will not be available. So the balance also needs to include the current merkle tree under contruction temporary balance.   


###

// FLO ID 

// Uploading data to the cloud 

myFloID 
'FRqDRwA6odGncWkt2Woxnt6GTbNmDeMtP4'
myPrivKey 
'R9X1p1vWJh81P5bANLDxPH4EktbArDT3NndTQC3eVsWVur81m2vw'

// Production Valuation 
floCloudAPI.sendGeneralData("{people_charges:2000, marketing_costs:2000, server_costs:600}","production_valuation")

// Consumption Valuation 
floCloudAPI.sendGeneralData("{per_unit_consumption_valuation:0.03, number_of_units_consumed:30000000}", "consumption_valuation")

// Ownership tokens 
floCloudAPI.sendGeneralData("{ownership_tokens:100}", "ownership_tokens")
{
    production_valuation:{people_charges:2000, marketing_costs:2000, server_costs:600},
    consumption_valuation:{per_unit_consumption_valuation:0.03, number_of_units_consumed:30000000}
}

// Economic system 
floCloudAPI.sendGeneralData("{production_valuation:{people_charges:2000, marketing_costs:2000, server_costs:600},consumption_valuation:{per_unit_consumption_valuation:0.03, number_of_units_consumed:30000000}}","economicsystem_data")


// Admin public and private keys 
New FLO Address
F6PV3LGrUVm2hASa5QYd85ob9G6cP81XGi

// 
floCloudAPI.sendGeneralData('{"people_charges":5000, "marketing_costs":500, "server_costs":900}','production_valuation')

"overview":{"numberOf_tokens_issued":1000, "per_token_systemValuation":$5},
"production_valuation":{"people_charges":5000, "marketing_costs":500, "server_costs":900},
"consumption_valuation":{"valuation_per_unit":30, "total_units_consumed":500},
"ownership_tokens":{}

