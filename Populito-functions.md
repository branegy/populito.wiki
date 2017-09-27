## Concat

Concatenates a list of values

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| list          | Yes        | List<Object>   | Items to concatenate           |

** Samples **

## DateAdd

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| date          | Yes        | Date           | |
| datepart      | Yes        | String         | TODO: Possible values          |
| format        | Yes        | String         |  |
| number        | Yes        | Long           | |

Samples:

* Take value from StartDate field and add a random value 1 to 20.
DateAdd(datepart="day", number=Interval(min=1, max=20), date=$StartDate, format="MM/dd/yyyy 00:00:00.000")
  

## Distinct

Returns elements from list in random order

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| list          | Yes        | List<Object>   |            |

## Format

Used to format numbers

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| value         | Yes        | Long|Double    | |
| pattern       | Yes        | String         |           |

## Guid

Generates a unique identifier. This function doesn't have any parameters.

## Interval

Generates a random integer between @min and @max

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| min | Yes     | Long       |                | |
| max | Yes        | Long         |           |
| type | No        | String         | At the moment only long is supported  |

## ListFromDatabase

Grabs a list of values from database and returns in random order.
Supports single column queries and multiple columns.
See @ObjectProperty with @transient fields.

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| query | Yes     | String       |                | |
| datasource | No        | String  | Default datasource is used when value is omitted         |

## ListFromFile

Returns a random line from file. File should be in UTF-8 encoding

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| file| Yes     | String       |                | |

## MD5

Generates MD5 hash based on @data parameter. Useful to generate password hashes.

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| data | Yes     | ??? |                | |

## Now

Returns current time. If singleton parameter is set to true - will return the same values for all rows generated.

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| singleton | Yes     | boolean | Accepted values are true of false                | |
| format  | Yes     | string | date format                | |

## ObjectProperty

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| object| Yes     | Function |                 | |
| property  | Yes     | string | Name of the property to be returned from object | |

## Regexp

Generates a random value based on a regexp.
**Important** Individual symbols should be wrapped into square brackets

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| pattern| Yes     | string | Regular expression pattern                | |

**Samples**

| Pattern | Expression |
|:---------|:----------- |
| Phone numbers | `Regexp(pattern="[0-9]{3}(-)[0-9]{3}(-)[0-9]{4}")` |
| Emails | `Regexp(pattern="[@][a-z][a-z]{4,10}[.](com\|biz\|org\|net)")` |

## Repeat

Repeats the @value @count times 

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| value | Yes     | any | Value to be repeated | |
| count | Yes     | Long | Number of times to repeat value | |

## Sequence

Returns sequential numbers

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| start| Yes     | Long | | |
| step | Yes     | Long |  | |
| max  | Yes     | Long |  | |

## Time

| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| min | No | Date | | |
| max | No     | Date |  | |
| year   | No| Long |  | |
| month   | No | Long |  | |
| day   | No     | Long |  | |
| hour   | No     | Long |  | |
| minute   | No | Long |  | |
| second   | No | Long |  | |

Samples:

* Time(format="MM/dd/yyyy HH:mm:00.000", year=1980, month=1, day=1, hour=Interval(min=6, max=18), minute=Interval(min=0,max=3)*15)

## Unique

Filters out repeated values. 
This function makes 250 attempts to generate a value based on @source function and checks is already in the output.


| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| source| Yes     | List<any> | | |

## WeightedList

Weights should be great than zero. Size of values and weights should be the same


| Parameter     | Required   | Type           | Description                    |
| ------------- |:----------:|--------------- |--------------------------------|
| values | Yes     | List<any> | | |
| weights | Yes     | List<Double> |  | |

Samples

* WeightedList ( values = [ 0, 1 ], weights = [ 90, 10 ] )
