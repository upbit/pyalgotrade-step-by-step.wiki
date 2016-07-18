# [pyalgotrade/technical](https://github.com/gbeced/pyalgotrade/tree/master/pyalgotrade/technical)

PyAlgoTrade里提供了不少算法的实现，之前已经接触的有cross和rsi。那么还有哪些工具可以直接使用呢？[PyAlgoTradeCN代码的文档说明](http://lizenghai.com/doc/PyAlgoTradeDocCN/technical.html)

## 算法列表

1. [atr.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/atr.py) - Average True Range (ATR), 真实波幅
1. [bollinger.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/bollinger.py) - Bollinger Bands (BOLL), 布林带
1. [cross.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/cross.py) - 计算区域内交叉的次数
1. [cumret.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/cumret.py) - Cumulative Returns, 计算累计回报
1. [highlow.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/highlow.py) - 计算最高/最低值
1. [hurst.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/hurst.py) - Hurst Exponent, Hurst指数
1. [linebreak.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/linebreak.py) - Three Line Break Charts (TLB), 新三价线指标
1. [linreg.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/linreg.py) - Least Squares Regression, 最小二乘回归
1. [ma.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/ma.py) - Moving Average (MA), 移动平均线
1. [macd.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/macd.py) - Moving Average Convergence-Divergence (MACD), 移动平均收敛发散指标
1. [ratio.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/ratio.py) - 
Ratio, 计算比例
1. [roc.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/roc.py) - Rate of change, 计算变化率
1. [rsi.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/rsi.py) - Relative Strength Index (RSI), 相对强弱指数
1. [stats.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/stats.py) - 包含 Standard deviation (标准差) 和 Z-Score
1. [stoch.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/stoch.py) - Fast Stochastic Oscillator (Fast KD), 快速随机指标
1. [vwap.py](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/vwap.py) - Volume Weighted Average Price (VWAP), 成交量加权平均价

## 算法解释

1. [Average True Range (ATR)](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/atr.py): 真实波幅旨在测量价格的波动性，不提供价格的方向，只是告欣我们价格变动的程度。常用在设置止损点，相关文档：[StockCharts-ATR](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:average_true_range_atr) / [ATR应用](http://xueqiu.com/7060676637/67698153)

1. [Bollinger Bands (BOLL)](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/bollinger.py): 其利用统计原理，求出股价的标准差及其信赖区间，从而确定股价的波动范围及未来走势，利用波带显示股价的安全高低价位，因而也被称为布林带。常用于震荡横盘状态形成/结束的判断，相关文档：[StockCharts-Bollinger Bands](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:bollinger_bands) / [BOLL三线粘合越紧密，股票爆发的潜力越强](http://xueqiu.com/6417872824/69852351)

1. [Cross](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/cross.py): 返回两条曲线在指定区间内交叉的次数。例如[SMA_crossover.py](https://github.com/gbeced/pyalgotrade/blob/master/samples/sma_crossover.py#L32)里用于判断5日均线和30日均线的交叉方向

1. [Cumulative Return](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/cumret.py): 用于计算数据系列的累计回报?

1. [High/Low](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/highlow.py): 返回数据系列的最高/最低值

1. [Hurst Exponent](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/hurst.py): Hurst指数是用来衡量时间序列是否有长期记忆的一个指标。Hurst指数>0.5记忆强，未来的增量和过去的增量相关，继续保持现有趋势的可能性强；Hurst指数< 0.5，很有可能是记忆的转弱，趋势结束和反转的开始(mean reversion)。相关文档：[大盘趋势预测：R/S方法计算Hurst指数](http://xueqiu.com/7381621247/68153511)

1. [Three Line Break Charts](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/linebreak.py): 新三价线指标(TLB)属于图表型指标，是反映价格变动的一系列竖线，之所以叫新三值线，是因为绘制这种图表时，需采用典型的数字"三"作为转值的标准。其原理是若三根K线持续上涨(或下跌)创短期新高(或新低)，则发出红色(或黑色)的柱状买入(或卖出)信号。好像日本那边兴起的，相关文档：[StockCharts-Three Line Break Charts](http://stockcharts.com/school/doku.php?id=chart_school:chart_analysis:three_line_break)

1. [Least Squares Regression](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/linreg.py): 直译是最小二乘回归，网上资料太少，用途不明...

1. [Moving Average](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/ma.py): 最初例子里用过了，移动平均线相关实现。其中包含[简单移动平均线](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/ma.py#L66)、[指数移动平均线](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/ma.py#L103)以及[加权移动平均线](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/ma.py#L135)三种。

1. [Moving Average Convergence-Divergence](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/macd.py): 移动平均收敛发散指标，即MACD。一般使用12,26,9日线，相关文档：[StockCharts-MACD](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:moving_average_convergence_divergence_macd)

1. [Ratio](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/ratio.py): 计算当前和之前值的变化比例

1. [Rate of change](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/roc.py): 计算与N天前值的变化率，相关文档：[Rate of Change (ROC)](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:rate_of_change_roc_and_momentum)

1. [Relative Strength Index](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/rsi.py): 相对强弱指数。强弱指标保持高于50表示为强势市场，反之低于50表示为弱势市场；强弱指标多在70与30之间波动。当六日指标上升到达80时，表示股市已有超买现象，当六日强弱指标下降至20时，表示股市有超卖现象([Wiki](http://wiki.mbalib.com/wiki/%E7%9B%B8%E5%AF%B9%E5%BC%BA%E5%BC%B1%E6%8C%87%E6%A0%87))。相关文档：[Relative Strength Index (RSI)](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:relative_strength_index_rsi)

1. [Standard deviation / Z-Score](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/stats.py): 计算数据系列的标准差和Z-Score

1. [Fast Stochastic Oscillator](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/stoch.py): 快速随机指标。原名%K&%D，是技术分析中的一种动量分析方法，采用超买和超卖的概念。StochasticOscillator默认返回%K，需要使用`getD`获取%D。相关文档：[StockCharts-Stochastic Oscillator](http://stockcharts.com/school/doku.php?st=stochastic+oscillator&id=chart_school:technical_indicators:stochastic_oscillator_fast_slow_and_full)

1. [Volume Weighted Average Price](https://github.com/gbeced/pyalgotrade/blob/master/pyalgotrade/technical/vwap.py): 成交量加权平均价，即VWAP
