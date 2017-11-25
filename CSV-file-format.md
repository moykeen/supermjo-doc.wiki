## CSV format specification

Example:
```
abc,  def,  xyz
0.7, 8E-1,  12
// comment

-inf, nan,  0.2
# comment
hoge,  foo,  1.0
3, "33.1",  '44'
2017-1-12 18:00:00, 1.0,  2.0
```

* Values are separated with ``,``, ``;``, ``|``, or white spaces. The separator must be consistent within a file.

* Numerical values in both decimal and exponential formats are valid.
Additionally, ``nan`` and ``inf`` (ignoring case) are accepted.

* An empty lines inserts NaN to all columns. Line connection is broken at NaN or Inf.

* The first row is recognized as a header if it does not contain numerical values. This behavior can be customized in 'Import mode' dialog.

* Lines starting with ``//`` or ``#`` are skipped.

* Values can be enclosed in single/double quotations, but there is no difference with those without quotations.

* Non-numerical values are accepted.
Internally, they are stored with being automatically mapped to 0, 1, 2, ... in the order they appear.

* Datetime values are also supported.
We support many common formats such as ISO8601, even though not covering all. Internally, they are stored as an elapsed second from the epoch 1970/1/1.

* There is no limit in the number of columns. But you are going to be warned when importing a file with too many columns (the threshold is set to 250).


## Import mode


![screen shot](images/csv1.png)

CSV data with multiple columns can be interpreted in several ways.
This dialog is where you prescribe the interpretation.


Suppose we have the following CSV file:
```
1,  4,  12
-6, 11, -1
-7, 8,  3
2,  0,  5
0,  7,  1
```

* The first option __'Treat as a single multi-column series'__ yeilds

![screen shot](images/csv2.png)




* The second option __'Treat as a set of single-column sereis' with  the first column being set as the shared X-axis'__ yeilds

![screen shot](images/csv3.png)


* The third option __'Treat as a set of single-column sereis' with  auto X-axis values of 0, 1, 2, 3 ...'__ yeilds

![screen shot](images/csv4.png)
