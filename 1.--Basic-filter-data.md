### As user, you will be able to choose between 3 ways of filter the data.

**1.- String condition:**
```python
  countMeasureExample = CountMeasure('lifecycle_transition == "In Progress"')
```
With this condition, we will obtain a dataset of Boolean values, True when that condition happens, False when not.
So if we are filtering with "A", and we have this secuence: A B A A A, the result will be True, False, True, True, True

**2.- TimeInstant Condition:**
```python
countStateCount = DataObjectState("lifecycle_transition == 'Closed'")
countConditionCount = TimeInstantCondition(countStateCount)
countMeasureCount = CountMeasure(countConditionCount)# ## 
```
A TimeInstantCondition is True when the conditions changes from (!condition) -> (condition), so if we are filtering with "A", and we have this secuence: A B A A A, the result will be True, False, True, False False

**3.- Series Condition**
Its also possible to directly give the program a Serie with the calculated Boolean values.
