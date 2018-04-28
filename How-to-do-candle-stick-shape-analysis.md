Technical analysis of stock equity is popular, which may convey some important messages of market movements.

[ Candle stick pattern analysis ](https://en.wikipedia.org/wiki/Candlestick_pattern) is an interesting technique of technical analysis. Say if we saw a "[shooting start](https://en.wikipedia.org/wiki/Shooting_star_(candlestick_pattern))" pattern in day level candle-stick chart(CS Chart) stock, if the stock price is around 180-day high position, you would better sell it if you still hold it. Message behind this pattern is: the price is high in recent period, and it went up to a new high today, however, that price cannot maintain since lots of people sold it, which convey the signal of the potential start of bearish period.

Such pattern analysis may provide some useful information, as an individual trader he may spend half hour to do such analysis on several symbols. Can we make it possible to make our computer do this for us? One step further, can we make our computer to find good stocks based on this pattern analysis?

The answer is, yes we can. This short wiki shows how to extract 80+ candle stick patterns for every 3000+ symbols listed on SSE/SZSE from history data over more than 1 years, then use these data to train an easy statistics model, finally apply this model fresh data everyday after market close, generate a report scoring all 3000+ listed symbols for you to perform further analysis. The whole analysis only need to write 700 lines of codes.

## First thing first, fetch data.
Please refer to [this thread](https://github.com/zz090923610/stock/wiki/How-to-fetch-raw-OHCL-Tick-data) to get data at first.

## Write pre-proc script to extract patterns
To extract a pattern, we need to define pattern first. So how can we describe a pattern in formula? 

Let's choose ["big black candle"](https://en.wikipedia.org/wiki/Candlestick_pattern#Simple_patterns) as an example.

![bbc](https://upload.wikimedia.org/wikipedia/commons/thumb/0/03/Big-black-candle.svg/100px-Big-black-candle.svg.png)

A big black candle is a shape like this, this chart consists of 4 values given a period of time, price at open, price at close, highest price and lowest price. From the chart and Wikipedia description we can find 2 major features: 
* price_open - price_close is large
* and price_open > price_close
So we can write follow script to describe such features:
```
JUDGE BIGBLACKCANDLE ((close-open)>=.03*close)&(open>close)
``` 
Note that close, open are column names of data we downloaded, and we generate new column called BIGBLACKCANDLE filled with Boolean values into our table, we quantify the word large as .03 * price at closed since different stocks have different prices. See we can only write one line of script to extract a candle stick feature.

For more details please refer to $stock/ma.txt, $stock/candle_stick_shape_analysis.txt, where I extracted near 80 features. Please ignore the name "ma", it does nothing related to moving average, I just split 1 script into 2 to show how to handle script dependency, where ma should be executed before candle_stick_shape_analysis.

## Train statistic model
We know from wiki that Big Black Candle is a bearish signal. The meaning of bearish is "the stock price will goes down in future", if it really happens, you should sell your holding as soon as possible. I call dates where bearish signals appear "sell point", dates where bullish signals appear "buy point", and wrote another script($stock/scripts/short_period_buypoint.txt) to mark out such dates through our history data. These marks will serve as training labels of our data set.

Next we estimate probability of whether current date is a buypoint or sellpoint. We pair our extracted features with labels together, then calculate how many times BIGBLACKCANDLE and buypoint appears together out of number of buypoint appears singly, which is pr[BIGBLACKCANDLE|buypoint]. We simply do this for all features X labels X symbols then calculate pr[feature|label] of all features X labels. I did this in $stocks/analysis/models/conditional_frequency.py and $stock/ctrls/cond_freq_training.ctrl

You can train the model by executing:
```
python3 -m cmd_core.ctrl_script_hdl ctrls/cond_freq_training.ctrl
```


## scoring symbols and generate result
In this part I don't score symbols use models with solid theory support since this is just a toy example I don't want to generate anything better than garbage to make sure no one really trades based on these scores. So when new data come, I simply check whether new data have features we marked out, if yes, we do this score +=  pr[feature|bullish_label], when we finish for one symbol, we amplify score by 1+turnover, then do  score -=  pr[feature|bearish_label], finally combine scores for all symbols together, then sort them in descending order. I did this in $stock/analysis/models/naive_score.py and /home/zhangzhao/data/stock/ctrls/everyday_analysis.ctrl

Note it's should be quite easy to modify this model into a [Naive Bayes classifier](https://en.wikipedia.org/wiki/Naive_Bayes_classifier). However designing model should be your own work, and you should take responsibility of your own analysis and action. You should never use result generated by this model to make trading decisions since it's totally nonsense.

You can generate result by running:
```
python3 -m cmd_core.ctrl_script_hdl ctrls/everyday_analysis.ctrl
```
And result should be stored at $data_root/naive_score/