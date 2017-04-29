In this section, there will be detailed use case scenarios that the user can perform within the stock exchange game.

## Configure Game
There will be a unit for configuring the game and this will be taken as a configuration file in the beginning of the simulation. No runtime configuration will be considered after the simulation will be started.

## Initialize Logs
At the beginning of the game, log files for transactions, price and player accounts will be started as fresh.

## Initialize Players
According to configuration, players will be populated in the beginning of the game, with the default account and different trading strategies.

## Initialize Stock
Stock will have an initial price and randomly generated historical data.

## Initialize Market
Stock average of the market index calculation will be set and historical data for the market index will be calculated accordingly.

## Initialize Sentiments
With the player initialization and historical data of the stocks, players will have initial sentiments for the stock prices in the market.

## Initialize Technicals
With the historical stock price changes, stock has different historical technicals in the beginning of the game.

## Initialize Game Time
The time concept in the game will be a scale of real time and this time will be configurable to accelarate and slow the game time.

## Call Broker
Players will have to get in contact with an available broker in the market to put orders for their investments or exchanges.

## Put Order
Brokers will be able to put long/short orders to market through desk of the stock.

## Cancel Order
Brokers will be able to cancel the orders and system might automatically cancel the order if the transaction will not be possible. This operation may be achieved through a broker.

## Edit Order
Players might consider editting the order price or the quantity but this time older order will be canceled and a new order will be put for player. This operation may be achieved through a broker.

## Do Transaction
On desk if a buyer and a seller at some price of stock occured, the transaction will be made and accounts of the players will be updated according to the transaction.

## Set Stock Price
Stock price will be made of two different namely bid and ask price. Bid will be the highest buy order available for the stock, Ask price will be the lowest sell order for the stock. Moreover, charts will indicate the latest transaction price on the desk.

## Set Market Index
As the prices of the stocks in the market fluctuates, the calculated index value of the market will fluctuate accordingly as well.

## Draw Line Chart
Line charts of stock markets will indicate the latest transaction price of the stock and minimum 1 min will be the tick for the chart as basis. As the price of the stock changes, the line chart will be updated.

## Draw CandleStick Chart
Candle stick charts will demonstrate the high-low-close and the opennig of the stock price as it fluctuates, and it will have different candle sticks according to time frame it will be drawn.

## Draw Technical Charts
There will be different number of technicals inside the game and as the prices of the stock fluctuates technical diagrams will be calculated accordingly.

## Schedule Fundamental Events
At the beginning of each week, an active stream of news will be created that can directly or indirectly affect stocks during the week.

## Realize Fundamental Events
The fundamental news, scheduled at the beginning of the week, will be published with the results as time goes on.

## Decide Sentiment
Buying orders will be generated according to the sentiment variables that the users follow. Some users may be able to generate market orientation expectations based on fundamental analytics, rather than technical analysis.

## Watch Stocks
Stock prices will be observeable and some users may position positions on the stock according to the change in prices.

## Call Margin
In case investors can not afford their effective budgets in exchange for price changes, the system will be able to automatically close investments.

## Invest Stock
Investors will be able to invest on their budgets and convert money into stocks.

## Loan Stock
The borrowers will be able to obtain additional budget by borrowing shares with their active budgets in their hands.

## Exchange Stock
Investors may distort their holdings in their hands and / or the interests they owe.
