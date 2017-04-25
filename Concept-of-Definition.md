Conceptually the project will consist of mainly three parts.

Operations
1. More than one stock may be traded on the stock market at the same time.
1. There will be multiple players inside the market trying to push the prices up or lower.
1. Each stock will have different desk on which will be responsible for the single operations at one instance of time.
1. Each player can only put orders to market through brokers, not directly.
1. There will only be limited number of brokers in the market so not all players can reach them at the same time, brokers will not respond at busy time.
1. Sell orders will be put by customers.
1. Buy orders will be put by customers.
1. Take profit and stop loss orders will be put by the customers.
1. Stocks will have some leverage constants to take more risk with less amount of investment.
1. Investments will automatically be margin called in case of a big loss of the investment compared to total account balance.


Utilities
1. Game time will be some scale of the real time and can be changeable at the beginnig of the simulation.
1. Player buy-sell operations will be held and calculated asynchronously.
1. Random generator unit must implement a unique seed to prevent the same results in different platforms. 

Future Implementations