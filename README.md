# QuickSim

QuickSim is an event-driven algorithm which uses Alpaca API to paper trade on events and Google Gemini to parse and make decisions quickly. 

I am testing on Federal Open Market Committee (FOMC) decisions on the federal funds rate. Decisions will be made quickly upon [press releases](https://www.federalreserve.gov/newsevents/pressreleases.htm) by using Google Gemini to parse and make trading decisions. The position and its size of the trade will take into account expected outcome versus actual outcome. If there is a divergence the trade will execute. The expected outcome will be based upon the target probabilities found on the [CME FedWatch Tool website](https://www.cmegroup.com/markets/interest-rates/cme-fedwatch-tool)

A quick note: the Federal Reserve issues FOMC statements at 2:00 p.m. EST. I will scrape CME Fedwatch to find the expected outcome at around 1:55 EST in order to be most "up-to-date" on what is expected.

Federal Reserve Meeting dates and listed [on their website](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)

# Below is an example

Near 85% probability of 25 bps interest rate hike -> Fed hikes 25 bps (no trade)

Near 85% probability of 25 bps interest rate hike -> Fed hikes 50 bps (sell or short shares of the S&P)

Near 85% probability of 25 bps interest rate hike -> Fed cuts 25 bps (buy shares of the S&P)

I will also take into account when no change is made and whether that was expected or not, and vice versa.

# Note
This is a preliminary general idea of how it will work, the implementation will likely be different and a little more complex as there are varying probabilities for each possible expected outcome.

Markets are supposedly forward looking (I suppose that can be debated), so I will avoid trading when expected outcomes and actual outcomes are in line.

I could add in sentiment analysis by scraping CNBC or Twitter or something of that sort, but I will avoid that for now because it's too much complexity. There's a lot of analysis that could be done with AI as well such as how many dissidents there were or whether the decision was unanimous, etc.

The Fed sometimes gives forward guidance at meetings as well, both at the conference and sometimes in interviews they give to the press on random days. This is important information though hard to programmatically capture for a personal project on a scale this small.
