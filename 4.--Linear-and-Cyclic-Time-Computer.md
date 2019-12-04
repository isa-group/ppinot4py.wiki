In the Time Computer we define a Time Measure variable:

A Time Measure is composed of 6 attributes:

* **fromCondition:** The starter condition where we want to count we will reffer to it as '_A_', it can be a TimeInstantCondition, a Series or a String
* **toCondition:** The final condition, we will refer to ir as '_B_' it can be a TimeInstantCondition, a Series or a String
* **timeMeasureType:** Linear or Cyclic. By defect is Linear
  * **Linear:** Count the time elapsed between _A_ and _B_
  * **Cyclic:** Count the time elapsed between all the aparitions of pairs of _A_ and _B_
* **singleInstanceAggFunction:** Type of operation we want to apply to our data, it only works with Cyclic Measure. By defect is SUM. There are 5 tipes of operations:
  * **SUM:** The sum of all _A_ to _B_ apparitions
  * **MIN:** Minimum time value between the _A_ to _B_ pairs
  * **MAX:** Maximum time value between the _A_ to _B_ pairs
  * **AVG:** The average of all _A_ to _B_ apparitions
  * **GROUPBY:** Raw grouped dataframe with no operation applied
* **firstTo:** Only works with Linear measure, indicate if we want to take the first appareance of 'B' condition or the last. By defect is False
* **precondition:** Condition applied before the calculation of A and B appareances.
``` python
class TimeMeasure():

    def __init__(self, fromCondition, toCondition, 
                    timeMeasureType = 'Linear', singleInstanceAggFunction = 'SUM', 
                         firstTo = 'False', precondition = ''):
  
        self.fromCondition = fromCondition
        self.toCondition = toCondition
        self.timeMeasureType = timeMeasureType
        self.singleInstanceAggFunction = singleInstanceAggFunction
        self.precondition = precondition
        self.firstTo = firstTo
```
**In this Linear example, we want to calculate how much time has passed between the apparition of 'In progress' to the last 'Closed'**
``` python
countStateTime_A = DataObjectState('lifecycle_transition == "In Progress"')
countConditionTime_A = TimeInstantCondition(countStateTime_A)
countMeasureTime_A = CountMeasure(countConditionTime_A)


countStateTime_B = DataObjectState('lifecycle_transition == "Closed"')
countConditionTime_B = TimeInstantCondition(countStateTime_B)
countMeasureTime_B = CountMeasure(countConditionTime_B)

timeMeasureLinear = TimeMeasure(countMeasureTime_A, countMeasureTime_B)

measureComputer(timeMeasureLinear, dataframe)
```
``` ruby
case_concept_name
1-364285768   771 days 08:26:33 
1-467153946   477 days 13:10:03
1-512795200   401 days 08:29:23
1-537219938   318 days 12:45:49
1-543979253   292 days 14:10:21
                     ...
1-740861371     2 days 18:28:50
1-740862061     0 days 01:45:07
1-740862080     9 days 23:18:50
1-740865953     3 days 02:17:03
1-740865969     3 days 02:13:18
Name: data, Length: 4904, dtype: timedelta64[ns]
```

**In this Cyclic example, we want to calculate the average time of the apparitions of pairs 'In Progress' - 'Awaiting Assignment' along all Ids:**

``` python
countStateTime_A = DataObjectState('lifecycle_transition == "In Progress"')
countConditionTime_A = TimeInstantCondition(countStateTime_A)
countMeasureTime_A = CountMeasure(countConditionTime_A)

countStateTime_C = DataObjectState('lifecycle_transition == "Awaiting Assignment"')
countConditionTime_C = TimeInstantCondition(countStateTime_C)
countMeasureTime_C = CountMeasure(countConditionTime_C)

timeMeasureCyclic = TimeMeasure(countMeasureTime_A, countMeasureTime_C, 'CYCLIC', 'AVG')
```
``` ruby
case_concept_name
1-364285768    0 days 00:12:02.250000
1-467153946   38 days 21:55:53.666667
1-503573772           3 days 21:29:36
1-504538555           1 days 01:46:43
1-506071646    6 days 06:51:22.583333
                        ...
1-740859781    0 days 03:17:48.333333
1-740862061           0 days 00:05:59
1-740862080           0 days 00:03:42
1-740865953           0 days 00:02:16
1-740865969           0 days 00:01:23
Name: data, Length: 3669, dtype: timedelta64[ns]
```