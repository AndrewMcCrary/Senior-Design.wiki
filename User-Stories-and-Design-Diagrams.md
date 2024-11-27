# User stories
1.  A user should be able to define a trading algorithm using json/yaml/toml.
1.  A user should be able to backtest their trading algorithm over some period of time.
1.  A user should be able to forward test their trading algorithm in real time.
1.  A user should be able to supply a trading algorithm spec, that will then execute trades based on the spec
1.  A user should be able to view executed trades made while forward testing in real time.
1.  A user should be able to view executed trades made while backtesting.
1.  A user should be able to view executed trades made while the algorithm is running in real time.

# Design Diagrams
Conventions here are minimal.  Primarily, solid boxes represent a process, stacked objects represent multiple processes running in parallel with different parameters.  Dashed lines represent inter-dependency communication, dotted lines represent external communication.  Lines ending with multiple points represent multiple static resources with differing parameters or context.

## Level 0 Design Diagram
![Level 0](https://github.com/user-attachments/assets/767eade5-9b18-4624-9b87-03936d2d58db)

This image showcases the overall design of the interactions between the algorithm spec, which is uploaded to the application, and the brokerage that the application interacts with.

## Level 1 Design Diagram
![Level 1](https://github.com/user-attachments/assets/0541010f-0696-46f9-8490-b46e5a90d483)

The level one diagram showcases a bit more about the application itself.  Particularly, the separation of the algorithm engine, trade output, and trade input.  Here the trade output node is responsible for application -> brokerage communication, including placing trades.  The trade input node is responsible for brokerage -> application communication such as ingesting trade data.  Both of these processes communicate with the algorithm engine, which is responsible for maintaining the algorithm state, and processing new trade data.

## Level 2 Design Diagram
![Level 2](https://github.com/user-attachments/assets/c2c150f7-c70d-4a78-a5b9-da1832fb04a6)

The level two diagram explicitly showcases the various layers of the application.  Firstly, the algorithm engine, which allocates two sets of processes, indicators and trackers.  Indicators are used during mathematical calculation, and trackers are responsible for tracking the output with each new trade.  This information gets passed along to the decision calculator, which is responsible for determining if a trade should occur or not.  If so, it will forward info along to the relevant brokerage integration.  Otherwise, nothing will happen.  A vital part of this process is the decision context, which gives information on past trades, current balance, and the overall state of the portfolio.  Decisions are forwarded along to SQL for logging.  Finally, the brokerage layer is responsible for ingesting trade data, active trades, and any other information worth keeping track of.
