### We will have 5 different computersin our program:

* **1.- Count Compute:**
``` python
countCompute(dataframe, condition, id_case)
```
Will receive the dataframe with the loaded Log, a count measure and an optional _id_case_ that reffer to the name of the ID column in our dataset, by deafult is _'case_concept_name'_

* **1.1.- Count Measure:**
A count measure is composed of an unique attribute "When" that can be a String or a TimeInstantCondition
``` python
class CountMeasure():

    def __init__(self, when):
        self.when = when
```
With this computer we will be abble to count how many times occurs in each ID of our dataframe the condition.
Example: For a certain dataset and the following condition:

``` python
countState = DataObjectState('lifecycle_transition == "In Progress"')
countCondition = TimeInstantCondition(countState)
countMeasure = CountMeasure(countCondition)

measureComputer(countMeasure, dataframe)
```
We obtain:
``` python
case_concept_name
1-364285768     7.0
1-467153946    16.0
1-503573772     7.0
1-504538555     8.0
1-506071646    28.0
               ...
1-740865953     2.0
1-740865969     2.0
1-740866691     1.0
1-740866708     1.0
1-740866821     0.0
Length: 7554, dtype: float64
```