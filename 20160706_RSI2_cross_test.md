# 初识[PyAlgoTrade](https://github.com/gbeced/pyalgotrade)
## RSI2 (2-period RSI strategy)

接上回，教程的[Optimizing](http://gbeced.github.io/pyalgotrade/docs/v0.17/html/tutorial.html#optimizing)部分提到一种RSI2策略。这是一种简单的均值回归投资策略，当达到某个阈值时买入或卖出，对应的例子简短易懂。

策略的思路可以见StockCharts的[RSI2](http://stockcharts.com/school/doku.php?id=chart_school:trading_strategies:rsi2)。

官方的代码是[rsi2.py]()，策略核心如下：

~~~py
    def __init__(self, feed, instrument, entrySMA, exitSMA, rsiPeriod, overBoughtThreshold, overSoldThreshold):
        super(RSI2, self).__init__(feed)
        self.__instrument = instrument
        # We'll use adjusted close values, if available, instead of regular close values.
        if feed.barsHaveAdjClose():
            self.setUseAdjustedValues(True)
        self.__priceDS = feed[instrument].getPriceDataSeries()
        self.__entrySMA = ma.SMA(self.__priceDS, entrySMA)
        self.__exitSMA = ma.SMA(self.__priceDS, exitSMA)
        self.__rsi = rsi.RSI(self.__priceDS, rsiPeriod)
        self.__overBoughtThreshold = overBoughtThreshold
        self.__overSoldThreshold = overSoldThreshold
        self.__longPos = None
        self.__shortPos = None

    ...

    def onBars(self, bars):
        # Wait for enough bars to be available to calculate SMA and RSI.
        if self.__exitSMA[-1] is None or self.__entrySMA[-1] is None or self.__rsi[-1] is None:
            return

        bar = bars[self.__instrument]
        if self.__longPos is not None:
            if self.exitLongSignal():
                self.__longPos.exitMarket()
        elif self.__shortPos is not None:
            if self.exitShortSignal():
                self.__shortPos.exitMarket()
        else:
            if self.enterLongSignal(bar):
                shares = int(self.getBroker().getCash() * 0.9 / bars[self.__instrument].getPrice())
                self.__longPos = self.enterLong(self.__instrument, shares, True)
            elif self.enterShortSignal(bar):
                shares = int(self.getBroker().getCash() * 0.9 / bars[self.__instrument].getPrice())
                self.__shortPos = self.enterShort(self.__instrument, shares, True)

    def enterLongSignal(self, bar):
        return bar.getPrice() > self.__entrySMA[-1] and self.__rsi[-1] <= self.__overSoldThreshold

    def exitLongSignal(self):
        return cross.cross_above(self.__priceDS, self.__exitSMA) and not self.__longPos.exitActive()

    def enterShortSignal(self, bar):
        return bar.getPrice() < self.__entrySMA[-1] and self.__rsi[-1] >= self.__overBoughtThreshold

    def exitShortSignal(self):
        return cross.cross_below(self.__priceDS, self.__exitSMA) and not self.__shortPos.exitActive()
~~~

rsi的计算也是有专门库的，所以用起来很简单。主要多了几个交叉点的判断函数。

当然教程是推荐穷举各种策略组合求得最优参数的，这里直接用SMA-5、SMA-200，90和10买入卖出作为参数，运行结果如下：

![RSI2](https://github.com/upbit/pyalgotrade-step-by-step/raw/master/20160706_RSI/RSI2_figure1.png)

~~~
2014-12-02 00:00:00 strategy [INFO] BUY at $15.30
2014-12-08 00:00:00 strategy [INFO] SELL-L at $15.11
2014-12-22 00:00:00 strategy [INFO] BUY at $14.61
2014-12-29 00:00:00 strategy [INFO] SELL-S at $14.60
2015-01-20 00:00:00 strategy [INFO] BUY at $16.10
2015-01-22 00:00:00 strategy [INFO] SELL-L at $16.90
2015-02-02 00:00:00 strategy [INFO] BUY at $16.81
2015-02-03 00:00:00 strategy [INFO] SELL-L at $17.40
2015-02-13 00:00:00 strategy [INFO] BUY at $16.67
2015-02-23 00:00:00 strategy [INFO] SELL-L at $16.96
2015-03-06 00:00:00 strategy [INFO] BUY at $16.80
2015-03-11 00:00:00 strategy [INFO] SELL-L at $16.76
2015-05-04 00:00:00 strategy [INFO] BUY at $20.41
2015-05-11 00:00:00 strategy [INFO] SELL-L at $20.42
2015-05-22 00:00:00 strategy [INFO] BUY at $20.48
2015-05-26 00:00:00 strategy [INFO] SELL-L at $20.40
2015-06-30 00:00:00 strategy [INFO] BUY at $20.09
2015-07-06 00:00:00 strategy [INFO] SELL-L at $18.94
2015-07-08 00:00:00 strategy [INFO] BUY at $17.22
2015-07-13 00:00:00 strategy [INFO] SELL-L at $19.18
2015-07-27 00:00:00 strategy [INFO] BUY at $18.58
2015-08-12 00:00:00 strategy [INFO] SELL-L at $17.51
2015-09-17 00:00:00 strategy [INFO] BUY at $16.94
2015-09-21 00:00:00 strategy [INFO] SELL-S at $17.15
2015-10-02 00:00:00 strategy [INFO] BUY at $17.12
2015-10-15 00:00:00 strategy [INFO] SELL-S at $18.56
2015-12-09 00:00:00 strategy [INFO] BUY at $19.19
2015-12-16 00:00:00 strategy [INFO] SELL-L at $19.52
2016-01-27 00:00:00 strategy [INFO] BUY at $18.01
2016-01-28 00:00:00 strategy [INFO] SELL-S at $18.11
2016-02-18 00:00:00 strategy [INFO] BUY at $18.15
2016-02-24 00:00:00 strategy [INFO] SELL-S at $17.95
2016-04-06 00:00:00 strategy [INFO] BUY at $20.30
2016-04-07 00:00:00 strategy [INFO] SELL-L at $20.73
2016-04-26 00:00:00 strategy [INFO] BUY at $20.73
2016-05-09 00:00:00 strategy [INFO] SELL-L at $20.02
2016-06-14 00:00:00 strategy [INFO] BUY at $21.62
2016-06-16 00:00:00 strategy [INFO] SELL-L at $21.80
2016-07-01 00:00:00 strategy [INFO] Final portfolio value: $1014343.64
~~~

好像赚的还不如之前来得多。简单看了下应该是买入策略不够激进，比如在整体上升的形势中将买入阈值调为80，最终收益将变成`$1055027.71`

完整策略源码：[20160706_RSI/rsi2_test.py](https://github.com/upbit/pyalgotrade-step-by-step/blob/master/20160706_RSI/rsi2_test.py)