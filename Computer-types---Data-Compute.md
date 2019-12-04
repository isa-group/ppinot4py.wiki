In Data Computer we will need to define a Data Measure variable.

A Data Measure is composed of 3 values:

* DataContentSelection: Column you want to select.

* Precondition: Condition you want to apply to the dataset, can be TimeInstantCondition, Series or String.

* First: Boolean value, if is true, it will take the first filtered value of each ID, if is false, will take the last value.
``` python
class DataMeasure():
    
    def __init__(self, dataContentSelection, precondition, first):
       
        self.dataContentSelection = dataContentSelection
        self.precondition = precondition
        self.first = first
```

With this computer, you will be able to obtain a specific value of your dataset for each ID.

Example: For a certain dataset and the following condition:

``` python
countState = DataObjectState("org_group == 'V5 3rd'")
countCondition = TimeInstantCondition(countState)
countMeasure = CountMeasure(countCondition)
dataMeasure = DataMeasure("lifecycle_transition", countMeasure, True)
```
We obtain:

``` python
case_concept_name
1-364285768    Awaiting Assignment
1-692918254            In Progress
Name: lifecycle_transition, dtype: object
```
