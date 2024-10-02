# Stock News Sentiment Analyzer
This Python project analyzes stock news articles to provide sentiment scores and categorization of financial reports. It automates the process of fetching news for a list of stock tickers, running sentiment analysis using a fine-tuned OpenAI model, and storing the results in a MySQL database for future analysis.   
The approach is similar to the one described in [Sentiment-Enhanced Stock Price Prediction: A Novel Ensemble Model Approach](https://openreview.net/forum?id=FL1VmOgiO8) paper, however different data sources and different LLM model are used.  In addition, regression models are used to verify if sentiment scores computed in this method do have impact on stock prices.  
## Features
* Stock News Fetching: The program uses the yfinance library to fetch news articles for a predefined set of stock tickers.
* Fine-Tuned Sentiment Analysis: Utilizes a fine-tuned OpenAI GPT model to analyze the sentiment of each news article and classify it as positive, neutral, or negative. The model has been fine-tuned on the FinancialPhraseBank-v1.0 dataset to specialize in financial sentiment analysis.
* Financial Statement Detection: Distinguishes whether an article is a general news story or a financial statement (e.g., quarterly or annual reports).
*Database Storage: Automatically inserts the sentiment analysis results, including sentiment score, article type, and comments, into a MySQL database.
* Efficient Duplicate Checking: Ensures no duplicate articles are processed by checking if the article already exists in the database by its unique identifier (UUID).
* Stock News Fetching: The program uses the yfinance library to fetch news articles for a predefined set of stock tickers.
* Fine-Tuned Sentiment Analysis: Utilizes a fine-tuned OpenAI GPT model to analyze the sentiment of each news article and classify it as positive, neutral, or negative. The model has been fine-tuned on the FinancialPhraseBank-v1.0 dataset to specialize in financial sentiment analysis.
* Financial Statement Detection: Distinguishes whether an article is a general news story or a financial statement (e.g., quarterly or annual reports).
*Database Storage: Automatically inserts the sentiment analysis results, including sentiment score, article type, and comments, into a MySQL database.
* Efficient Duplicate Checking: Ensures no duplicate articles are processed by checking if the article already exists in the database by its unique identifier (UUID).
* Error Handling: Includes robust error handling for external API requests, database transactions, and article content loading.
## Project Components
1.News Fetching:
* Uses the yfinance library to retrieve stock news for each ticker symbol.
* Converts timestamps to Eastern Standard Time (EST) for consistent time zone handling.
2.	Fine-Tuned Sentiment Analysis:
o	Leverages a fine-tuned OpenAI GPT model to analyze sentiment based on a custom prompt.
o	Returns sentiment scores (positive, neutral, negative) and identifies financial statements from news articles.
o	Fine-tuned on FinancialPhraseBank-v1.0: The sentiment analysis model has been specifically trained to understand financial language using the [FinancialPhraseBank-v1.0 dataset](https://huggingface.co/datasets/takala/financial_phrasebank). This allows for more accurate financial sentiment analysis compared to a general-purpose model.  [FinancialPhraseBank-v1.0 dataset](https://huggingface.co/datasets/takala/financial_phrasebank)  has been used to train [FinBERT](https://huggingface.co/ProsusAI/finbert).  Fine tuned model was more accurate than standard OpenAI model – it’s covered in the analysis section.
3.	Database Operations:
o	Connects to a MySQL database to store the sentiment data.
o	Checks if an article exists before inserting, ensuring no duplicate entries.
4.	Modular Code:
o	The program is structured into modular functions for fetching news, processing sentiment, database operations, and error handling.
## Fine-Tuning with FinancialPhraseBank
Dataset: [FinancialPhraseBank-v1.0](https://huggingface.co/datasets/takala/financial_phrasebank)
The sentiment analysis model in this project has been fine-tuned using the FinancialPhraseBank-v1.0 dataset, a collection of financial phrases labeled with sentiment. The dataset provides a curated set of financial texts, making it an excellent resource for training models that handle sentiment analysis in the financial domain.
•	Dataset Size: 4,845 phrases from financial news articles.
•	Sentiment Labels:
o	Positive
o	Neutral
o	Negative
### Fine-Tuning Process:
1.	Dataset Preparation: The dataset was split into training, validation, and test sets. The training set was used to fine-tune a pre-trained OpenAI GPT model, optimizing it to understand the nuances of financial language.
2.	Training:
o	gpt-4o-mini was fine-tuned using supervised learning, with the FinancialPhraseBank-v1.0 dataset acting as the primary labeled data.
o	This training allows the model to distinguish between positive, neutral, and negative sentiment in financial contexts, making it more effective at analyzing stock news than a generic sentiment model.
3.	Implementation:
o	The fine-tuned model is deployed in this project via the OpenAI API.
o	For each stock news article, the model returns a sentiment score (positive, neutral, negative) along with a brief explanation for the classification.
The use of a fine-tuned model improves the accuracy of sentiment analysis, making the predictions more relevant to financial news articles.
How It Works
1.	The program fetches news articles for a list of predefined stock tickers.  In our case stocks we are interested in are traded on TSX.
The limitation of yfinance library is that it returns only the last 8 news.  To obtain larger data set one can switch to the RSS feed that allows to get latest 200 news.
Another limitation is that the retrieved news documents contain text from the first page only.  This could be enhanced by adding code to simulate clicking on “Story Continues” button.
2.	Each article is processed for sentiment analysis using the fine-tuned OpenAI GPT model.
3.	The results, including sentiment score, type (news or financial statement), and a brief comment, are stored in the MySQL database.
yfinance library returns time in unix format.  Here time is converted to EST since the stocks we are interested in are from North American markets.  Also, the current trading date (stored as trading_dt) is calculated based on news timestamp (news_ts) and the TSX exchange closing time (4pm).  If e news is published after 4pm EST, trading date is the next trading day.  Next trading date is calculated using TSX trading calendar.  TSX holiday calendar is loaded at initialization.
4.	Duplicate articles are automatically skipped based on their UUIDs.
5.	Each execution logs the results and processes new articles efficiently.
# Stock News Sentiment Analyzer Test
This Python script integrates stock price data with news sentiment analysis to explore the relationship between sentiment from news articles and stock price movements. It connects to a MySQL database to:
1.	Fetch stock price data for specific stock symbols.
Prerequisite – load stock prices to the stock_price table.  Utility load_stock_prices.py.
Here we were interested in Canadian stocks so the prices refer to the Toronto Stock Exchange.
2.	Retrieve sentiment scores from news articles related to those stocks.
Sentiment scores are aggregated by trading day.  Two features are used: min_score and max_score.  If there was a negative news ona given day, min_score = -1.  For a positive news max_score = 1.
News of type ‘financial statement’  and news with neutral rating are filtered out.  LLM was not very effective evaluating financial reports for stock price impact.  Our news source usually contains financial report analysis which is easier for LLM to evaluate.
3.	Calculate price changes over a given time period by analyzing adjusted closing prices.
Price change was calculated as percentage change over the previous closing price:
 
![image](https://github.com/user-attachments/assets/2b41b04b-b00a-4741-8703-ff93ca29b0c2)

The same way market return was computed using S&P/TSX Composite index (^GSPTSE).
4.	Compare stock price movements with the sentiment scores to identify correlations or trends.
Ordinary Least Squared regression mode was fitted:
 
![image](https://github.com/user-attachments/assets/12a61f8a-d3e5-4b4c-a07b-0f3cdab60009)

Each stock was analyzed separately.  Overall regression fit was not very good, but the objective is not to predict priced but evaluate if sentiment scores contribute to price movements.
Here the news for the last year were used, usually about 100 records per stock.  Example of regression analysis for BMO:
                                 OLS Regression Results
=======================================================================================
Dep. Variable:           price_change   R-squared (uncentered):                   0.424
Model:                            OLS   Adj. R-squared (uncentered):              0.402
====================================================================================
                       coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------------
min_score            0.7750      0.288      2.689      0.009       0.201       1.349
max_score            0.2909      0.198      1.466      0.147      -0.104       0.686
tsx_price_change     1.3710      0.219      6.266      0.000       0.935       1.807


Please note for BMO stock min_score is statistically significant (p-value is less than 0.05). For each day with a negative news, the price change is expected to decrease by 0.775, holding other variables constant.
It’s interesting that negative news tends to have more significance on stock prices. The same was observed for other stocks.
These tests should be rerun once more historical news is collected in our repository.
