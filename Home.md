## What is PPINot4Py?

PPINot4Py is a Python adaptation of a Java proyect(PPINot), used to retreive information for large Log datasets in .XES or .CSV format.

You need first python installed in your system, you can dowload python 3 [here](https://www.python.org/downloads/)

Using as base the Library [pm4py](https://pm4py.fit.fraunhofer.de), we can import those datasets in [Pandas Dataframe](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html) and apply different filters to obtain any kind of data of those logs.


### Installation guide:

If you don't have PIP installed, first run the following command:
``` console
python -m ensurepip --default-pip
```

Then, execute: 
``` console
pip install PPINot4Py
```

This library includes PPINot4Py, numpy, pandas, timedata, and pm4py by defect.