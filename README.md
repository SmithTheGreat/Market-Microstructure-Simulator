# Project Name: Market Microstructure Simulator
 
**Note:** This project is executable. Simply open the project on GitHub, click "Open in Colab," and accept when it gives a warning about the notebook not being authored by Google.
 
I've always been fascinated by financial markets — not just how prices move, but *how* they move. I've seen videos and read books about people trying to trade based off of market books (high frequency trading). Most people see a stock chart and think it's just a line that goes up or down, but in reality, prices are the result of a complex interplay between buyers, sellers, and the orders they place at every moment. I wanted to simulate that limit order book, to understand how liquidity, order flow, and agent behavior interact together to produce the prices we see on charts.
 
Using Python, I created a simulation that models an order-driven market with a simple trading agent, an order flow, and a candlestick visualizer to see the results over time.
 
The system has four main stages: order book mechanics, order flow generation, agent interaction, and visualization and analysis.
 
## 1. Order Book Mechanics
 
The order book is the backbone of any market. It's a record of all buy and sell orders waiting to be executed. I implemented an `OrderBook` class that handles bids and asks, tracks the best prices, adds limit orders, and executes market orders.
 
An important aspect here is how market orders are executed. If a buy market order arrives, it matches with the lowest ask, partially or fully removing the available volume. If the best ask is gone, the next best ask is matched. Most people think of prices as continuous or smooth, but in a real market, each trade moves the book incrementally. This is why simulating the book accurately is critical in trading.
 
To make the system realistic, I seeded the book with initial liquidity near a mid-price so that early trades don't immediately crash or skyrocket the simulated market.
 
## 2. Order Flow Generation
 
Next, I needed a source of trades and limit orders to make the market dynamic. I implemented an `OrderFlow` class, which generates orders randomly, but with some realistic structure. Orders are either market (executed immediately) or limit (placed at a specific price). Buy orders are slightly below the mid-price; sell orders slightly above, mimicking the natural bid-ask spread. Order sizes follow an exponential distribution to reflect that most trades are small but occasionally a large order appears.
 
Real markets operate in price steps (ticks). Even though it looks continuous to an observer, all orders are based on these ticks.
 
## 3. Agent Interaction
 
I wanted to see not just random order flow, but how a trader could interact with the market. I created a `TradingAgent` class with simple mean-reversion logic. If the mid-price falls relative to the previous step, the agent buys a small number of shares. If the mid-price rises, the agent sells.
 
The agent tracks cash, shares, and the full trade log, which allows evaluation of profitability and strategy behavior.
 
## 4. Visualization and Analysis
 
Finally, I needed a way to interpret the results. I implemented a `CandleTracker` class to aggregate mid-prices into candlestick bars, and plotted the mid-price and bid-ask spread over time. The candlestick chart shows open, high, low, and close prices for intervals of trades. Colors indicate whether the price moved up or down within each interval. Plotting the bid-ask spread separately illustrates how liquidity evolves over time.
 
*[Image: candlestick chart of simulated mid-price]*
 
*[Image: bid-ask spread over time]*
 
Even if the mid-price looks constant, the spread (difference between best bid and best ask) can widen or shrink in response to order flow. This affects how easily an agent can enter or exit positions, which is invisible on normal stock charts.
 
