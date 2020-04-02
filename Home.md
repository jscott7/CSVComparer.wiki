Welcome to the CSVComparer wiki!

The CSVComparer is simple tool that checks two csv style files and reports the differences between them in a structured way.

[How to run a CSV Comparison](https://github.com/jscott7/CSVComparer/wiki/How-to-run-CSVComparer)

# What's new
## 2020-04-02
Improve output. Example break now reported as:
```
Break Type: ValueMismatch. Description Key:XY, Reference Row:100, Value:10.5 != Candidate Row:110, Value:1.5
```
The BreakDetail objects can also now be accessed programmatically

If none of the key columns listed in the configuration exist in the CSV files. The comparison now terminates with break description added.

## 2020-03-23
Added tool to create large random test csv files

## 2020-03-12
Breaks include the row number
```
A: Row: 1 Value: 1.0 != Row: 1 Value: 1.2
```
## 2020-02-13
Renamed 'Target' to 'Candidate'. Naming convention change

## 2020-02-10
Added Tolerance for comparison of numeric fields
