# [pyalgotrade/technical](https://github.com/gbeced/pyalgotrade/tree/master/pyalgotrade/technical)

PyAlgoTrade里提供了不少算法的实现，之前已经接触的有cross和rsi。那么还有哪些工具可以直接使用呢？

1. [Average True Range (ATR)](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/atr.py): 真实波幅旨在测量价格的波动性，不提供价格的方向，只是告欣我们价格变动的程度。常用在设置止损点，相关文档：[StockCharts-ATR](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:average_true_range_atr) / [ATR应用](http://xueqiu.com/7060676637/67698153)

1. [Bollinger Bands (BOLL)](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/bollinger.py): 其利用统计原理，求出股价的标准差及其信赖区间，从而确定股价的波动范围及未来走势，利用波带显示股价的安全高低价位，因而也被称为布林带。常用于震荡横盘状态形成/结束的判断，相关文档：[StockCharts-Bollinger Bands](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:bollinger_bands) / [BOLL三线粘合越紧密，股票爆发的潜力越强](http://xueqiu.com/6417872824/69852351)

1. [Cross](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/cross.py): 返回两条曲线在指定区间内交叉的次数。例如[SMA_crossover.py](https://github.com/gbeced/pyalgotrade/blob/master/samples/sma_crossover.py#L32)里用于判断5日均线和30日均线的交叉方向

1. [Cumulative Return](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/cumret.py): 用于计算数据系列的累计会报?

1. [High/Low](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/highlow.py): 返回数据系列的最高/最低值

1. [Hurst Exponent](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/hurst.py): Hurst指数是用来衡量时间序列是否有长期记忆的一个指标。Hurst指数>0.5记忆强，未来的增量和过去的增量相关，继续保持现有趋势的可能性强；Hurst指数< 0.5，很有可能是记忆的转弱，趋势结束和反转的开始(mean reversion)。相关文档：[大盘趋势预测：R/S方法计算Hurst指数](http://xueqiu.com/7381621247/68153511)

