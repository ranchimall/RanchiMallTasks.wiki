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
- Who is the initial anchor investor

### Values selected for Article economic system
- Per unit consumption valuation: Rs 10 vote
- Number of tokens in all : 10 million
- Initial Valuation per token : $0.01 per token
- Production valuation: USD 2300 USD per month (1000 USD people charges; 1000 USD marketing costs; 300 USD server costs)
- Token release schedule: Roughly 230000 tokens per month for the first 4 months, if the valuation of token goes up by then, the number of tokens released will the actual production costs per month divided by per token valuation
- List of smartcontracts to be created: One way swap to convert rupee# into article#
- Initial Anchor Investor - Rohit Tripathy


## Additional notes 
1. One swap contract to swap article tokens against rupee tokens. The contract will source a price from an FLO address for the first 3 months and then through a market-determined mechanism delivered through an API after that



