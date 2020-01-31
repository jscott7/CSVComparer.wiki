```
<?xml version="1.0" encoding="utf-8"?>
<ComparisonDefinition xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Delimiter>,</Delimiter>
  <KeyColumns>
    <Column>ABC</Column>
    <Column>DEF</Column>
  </KeyColumns>
  <HeaderRowIndex>0</HeaderRowIndex>
  <ToleranceValue>0.1</ToleranceValue>
  <ToleranceType>Relative</ToleranceType>
</ComparisonDefinition>
```

## Delimiter
The character used to delimit the csv file, for example ',', '|'

## KeyColumns
In the table below, the rows are uniquely constrained by column A and column B

```
A,B,C,D
1,a,x,x
1,b,x,x
1,b,x,x
```

## HeaderRowIndex
Some CSV files (not strictly speaking CSV standard) can have additional information in the rows above the column headers.
```
This is a CSV
With extra rows
A,B,C,D
1,a,x,x
1,b,x,x
1,b,x,x
```
In this case, set the HeaderRowIndex to 2. 0 the default is for the header on the first row of the file

## ToleranceValue
Not yet implemented

## ToleranceType
Not yet implemented