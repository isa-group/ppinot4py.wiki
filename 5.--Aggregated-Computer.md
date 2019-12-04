In Aggregated Computer we will need to define an Aggregated Measure

An Aggregated Measure is composed of:

* **baseMeasure:** Can be any kind of the previous measures (Time, Count or Data)
* **filterToApply:** Filter to apply to the baseMeasure, can be TimeInstantCondition, Series or String
* **singleInstanceAggFunction:** Operation we want to apply to data of each Time aggrupation
  * **SUM:** Sum of all values
  * **MIN:** Minimum value
  * **MAX:** Maximum value
  * **AVG:** Average of all values
  * **GROUPBY:** Raw grouped dataframe with no operation applied
* **grouper:** [Time groupers types](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#offset-aliases). All the possibles ways to group by time our data.

``` python
class aggregatedMeasure():

    def __init__(self, baseMeasure, filterToApply,  singleInstanceAggFunction, grouper):
  
        self.baseMeasure = baseMeasure
        self.filterToApply = filterToApply
        self.singleInstanceAggFunction = singleInstanceAggFunction
        self.grouper = grouper
```

In this Computer, we take the result of a previous and group it by time. This time is take as the last TimeStamp of each ID.

**We will take a Linear condition between 'In Progress' and 'Closed' and sum the values each 60 seconds**

``` python
countStateTime_A = DataObjectState('lifecycle_transition == "In Progress"')
countConditionTime_A = TimeInstantCondition(countStateTime_A)
countMeasureTime_A = CountMeasure(countConditionTime_A)


countStateTime_B = DataObjectState('lifecycle_transition == "Closed"')
countConditionTime_B = TimeInstantCondition(countStateTime_B)
countMeasureTime_B = CountMeasure(countConditionTime_B)

timeMeasureLinear = TimeMeasure(countStateTime_A , countStateTime_B )

timeGrouper = grouper('60s')
aggregatedMeasure = aggregatedMeasure(timeMeasureLinearA, '', 'SUM', timeGrouper)
```
``` ruby
time_to_calculate
2012-05-01 05:58:00+00:00     18 days 05:59:56
2012-05-01 05:59:00+00:00      0 days 00:00:00
2012-05-01 06:00:00+00:00      0 days 00:00:00
2012-05-01 06:01:00+00:00      0 days 00:00:00
2012-05-01 06:02:00+00:00      0 days 00:00:00
                                   ...
2012-05-22 23:18:00+00:00      0 days 00:00:00
2012-05-22 23:19:00+00:00    213 days 05:00:36
2012-05-22 23:20:00+00:00    947 days 00:30:03
2012-05-22 23:21:00+00:00    437 days 23:18:16
2012-05-22 23:22:00+00:00   1233 days 22:43:00
Freq: 60S, Name: data_seconds, Length: 31285, dtype: timedelta64[ns]
```

**We can group it for example in intervals of 2 weeks**
``` python
timeGrouper = grouper('2W')
aggregatedMeasure = aggregatedMeasure(timeMeasureLinearA, '', 'SUM', timeGrouper)
```
``` ruby
time_to_calculate
2012-05-06 00:00:00+00:00    6554 days 17:33:54
2012-05-20 00:00:00+00:00   53639 days 01:32:15
2012-06-03 00:00:00+00:00    6794 days 05:15:30
Freq: 2W-SUN, Name: data_seconds, dtype: timedelta64[ns]
```