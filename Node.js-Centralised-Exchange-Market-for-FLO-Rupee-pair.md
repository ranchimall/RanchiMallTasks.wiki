# Things done
1. Group rating mechanism has been done. It will search APIs for scores. If the scores are available, it will sort the orders.


# List of things to do
1. Figure out scores of different categories of users
2. Populate/List the groups and fiure out the scores for each of them.
3. Price rate model discussion
4. Merkle roots so that scalability issues are sorted. If we get centralised trading stations, then we can put the net balances out using Merkle Roots. This  will extend centralised station into decentralised stations.
5. Rupee token transfers .. we can do using Merkle trees. NOT TO BE DONE RIGHT NOW 

# Rate Model Discussions -- Core questions
1. What will be the base price = FLO price on Bittrex plus some markup

2. How will the price increase ?
  - If volume of buy orders are higher than volume of sell orders, then price should increase

3. How will the  price decrease ?

4. How will the price stabilization occur ?

# Sample case for idea development
The price is 10 USD per FLO
Assuming one buyer comes .. he wants to buy 1500 USD of FLO Tokens .. He wants to buy 150 FLO 

Assuming there are 10 people ready to sell .. 1 in Highest Trust, 3 in medium trust .. 6 in lowest trust category

Highest trust wants to sell 1000 USD 
Medium trust wants to sell 2000 USD
Lowest trust wants to sell 10000 USD ..

1500 USD of buy order
6000 USD of sell order

The price is 10 USD per FLO

Question is .. 
Shall we increase the price and give 1500 USD all to highest trust
Shall we freeze the price, and give 1000 USD to highest trust, and 
Shall we let free markets operate, and distribute 1500 USD among all the levels of trust

First Rule .. You can sell at a price lower than your purchase  price ..
We will filter all the sell orders, and eliminate those orders who purchase price is higher (first elimination)

Price is 10 USD per FLO

1500 USD of buy order
6000 USD of sell order

IN FREE MARKETS
The prices will fall ; 
9 USD per FLO

2000 USD of buyers
5000 USD  of sellers

8 USD per FLO

3000 USD of buyers
4000 USD of sellers

Then the price will further fall to 7.5 USD per FLO

3500 USD  of buyers
3500 USD  of sellers

And that point the trades will be done .. THIS IS NORMAL

# Ideas in development
FIRST STRATEGY: ELIMIATE ALL BELOW PAR SELLERS ..
- In our case .. we want to moderate rate of fall

- So we will eliminate sellers at 10 USD  per FLO

- 1500 USD of buyers .. prices will stay 10 USD .. but we will eliminate 4500 USD of sellers
- Then at 10 USD  .. we have 1500 USD of buyers , and 1500 USD of sellers ..

- Thats how we maintain prices 

- Thats why we have rating system .. because it will allow us to eliminate sellers ..

#  Ideas in Development

1. 1500 USD of buyer is there
2. 6000 USD of sellers

3. If we eliminate 5500 USD  of sellers ..

4. Only the top 500 USD rated people get to sell (then remaining 5500 is eliminated)  

# Ideas in development

A. Can we eliminate buyer .. ANSWER  IS IN SOME CASES
B. If the market is very hot .. and there are no sellers .. then we will have to eliminate buyers (I can happen sometimes)

C. IF YOU ELIMINATE BUYER THEN PRICES WILL FALL



1. MORE BUYERS THAN SELLERS .. PRICES WILL INCREASE
2. MORE SELLERS THAN BUYERS .. PRICES WILL FALL

# Ideas in Development

1. No constraints on buyers
2. All constraints on sellers
3. Prices can go up as fast as  possible
4. They can only fall at the rate of 10% per day maximum

# Ideas in development

1. Minimum FLO prices below which trades will not be done 
2. 20% above Bittrex
3.  But we will select the sellers

4. Anyone can be the buyer
5. And sellers will be selected on their rating 
6. If you buy from our system, you must sell at a higher price

# Ideas in development

- How do we let a price fall happen

- If the highest trusted user SELL order volume is more than highest trusted user BUY volume, a 0.1 percent price fall will be allowed .. 

A. Daily price fall of 2% is the maximum allowed
B. Price  fall will be allowed only if there are no current trades happening in 1 hour 

1. In 1 hour, no trade a price fall of 0.1%
2. There is a floor below which prices will not fall
3.  Prices cannot increase more than 100% in one day
4. Fast price increase is allowed. Fall will be slow
5. No constraints on buyers. Sellers will be selected.
6. Minimum price increase  of 10% per year for 10 years

# Final Design

- PRICE RATE MODEL TO BE IMPLEMENTED
1. FLOOR  RATE: Floor price + 10% per year. Floor prices can be updated every 30 days
2. Starting Floor price .. 20% above Bittrex rates
3. Price falls to be done when there is no buyers for 1 hour (Or some time decided after experimentation).  Each price fall is 0.2 percent. 4. Prices cannot fall more than 4.8% in a day
5. At any given system price, all buyers will be honored. The best rated sellers will be honored
6. More than 12% percent increase not allowed in a day
7. This system fixes prices as per a known algorithm. And then simply honors all buyers and selected sellers at that prices. 
8. The control comes from selection of sellers.
9. If there are no sellers for 1 hour, then prices will incease 0.5 percent.
10. People will only press  BUY or SELL, and enter quantity. And enter maximum anount of money to buy, or minimum amount of money to sell.
11. Another rule. You got to buy first before you sell. Exceptions for miners and for sellers when the process is started.
12.  We have number of buyers, number of sellers, prices and time to play with. Its interaction of these forces that causes the market to operate.


    


