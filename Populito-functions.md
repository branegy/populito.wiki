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




