# 初识[PyAlgoTrade](https://github.com/gbeced/pyalgotrade)
## SMA

PyAlgoTrade就不多做介绍了，直接用例子说明怎么用它来获取美股腾讯(TCEHY)的历史交易数据，并用简单的SMA来决定如何买卖。

首先官方[有篇教程](http://gbeced.github.io/pyalgotrade/docs/v0.17/html/tutorial.html)，里面介绍了一些基本API的用法。如果不想自己输入的可以参考[这个笔记](https://github.com/upbit/pyalgotrade-step-by-step/blob/master/20160704_sma_crossover/myPyAlgoTrade.ipynb)，从雅虎财经获取tcehy的2016数据做回测。

## 策略1：[SMA crossover](https://github.com/gbeced/pyalgotrade/blob/master/samples/sma_crossover.py)

官方教程里第一个就是SMA(简单移动平均线)，从模型的`onBars()`可以看出，只要价格和SMA交叉，就决定是买入还是卖出。每次买入用现在的现金的90%除以股价：

~~~py
    def onBars(self, bars):
        # If a position was not opened, check if we should enter a long position.
        if self.__position is None:
            if cross.cross_above(self.__prices, self.__sma) > 0:
                shares = int(self.getBroker().getCash() * 0.9 / bars[self.__instrument].getPrice())
                # Enter a buy market order. The order is good till canceled.
                self.__position = self.enterLong(self.__instrument, shares, True)
        # Check if we have to exit the position.
        elif not self.__position.exitActive() and cross.cross_below(self.__prices, self.__sma) > 0:
            self.__position.exitMarket()
~~~

run() 后可以看到效果，如果是买腾讯(TCEHY)今年(2016)的股票，只能赚到一点点零头...

![SMA1](https://github.com/upbit/pyalgotrade-step-by-step/raw/master/20160704_sma_crossover/SMA_figure1.png)

~~~
2016-07-01 00:00:00 strategy [INFO] Final portfolio value: $1013571.40
~~~

## 策略2：15日均线 / 30日均线

随手Google了篇SMA的应用，里面提到在SMA-15/SMA-30交叉时决策买卖，下面我们来调整下模型以验证策略的好坏：

~~~py
class SMACrossOverEx(strategy.BacktestingStrategy):
    def __init__(self, feed, instrument):
        super(SMACrossOverEx, self).__init__(feed)
        self.__instrument = instrument
        self.__position = None
        # We'll use adjusted close values instead of regular close values.
        self.setUseAdjustedValues(True)
        self.__prices = feed[instrument].getPriceDataSeries()
        self.__sma_15 = ma.SMA(self.__prices, 15)
        self.__sma_30 = ma.SMA(self.__prices, 30)
    ...

    def onBars(self, bars):
        # If a position was not opened, check if we should enter a long position.
        if self.__position is None:
            if cross.cross_above(self.__sma_15, self.__sma_30) > 0:
                shares = int(self.getBroker().getCash() * 0.9 / bars[self.__instrument].getPrice())
                # Enter a buy market order. The order is good till canceled.
                self.__position = self.enterLong(self.__instrument, shares, True)
        # Check if we have to exit the position.
        elif not self.__position.exitActive() and cross.cross_below(self.__sma_15, self.__sma_30) > 0:
            self.__position.exitMarket()
~~~

然后参考教程在`onEnterOk()/onExitOk()`增加买卖提示，输出如下：

![SMA2](https://raw.githubusercontent.com/upbit/pyalgotrade-step-by-step/master/20160704_sma_crossover/SMA_figure2.png)

~~~
2015-03-12 00:00:00 strategy [INFO] BUY at $17.03
2015-05-19 00:00:00 strategy [INFO] SELL at $20.83
2015-09-30 00:00:00 strategy [INFO] BUY at $16.50
2015-12-15 00:00:00 strategy [INFO] SELL at $19.01
2016-02-16 00:00:00 strategy [INFO] BUY at $17.84
2016-02-25 00:00:00 strategy [INFO] SELL at $17.80
2016-03-03 00:00:00 strategy [INFO] BUY at $18.85
2016-05-09 00:00:00 strategy [INFO] SELL at $20.02
2016-05-31 00:00:00 strategy [INFO] BUY at $22.00
2016-07-01 00:00:00 strategy [INFO] Final portfolio value: $1482839.23
~~~

可以看到如果也是每次投资90%的资金，到7.1日的收益将远远高于第一种策略。

完整源码：[20160704_sma_crossover/sma_test.py](https://github.com/upbit/pyalgotrade-step-by-step/blob/master/20160704_sma_crossover/sma_test.py) 注：可以修改`main():     use_ex = True`来对比不同策略