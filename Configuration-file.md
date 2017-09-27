* Configuration file describes a single table and contain field defitions
* Comment lines should start with # and are ignored
* Single line field definition have format 
`FieldName : Definition` 
* In multi-line field definitions first line should end with '{' and last line should end with '}'

>     FieldName : { 
>         Multi-line Definition 
>     }

* Field names should start with a letter, and then may contain letters, digits, and underscores. Spaces or non-English symbols are not supported.

* Fields may have options. Two field options are supported:
1.   nulls  - percentage of null values generated for the field. 
2.   transient - if the field is a transient, it will not be a part of output

# Definition of the field may contain

* Functions in form Function(<Parameters>). Parameters is a comma delimited list in format parameterName = parameterValue. Parameter name should have format of the ID, and parameter value can be any valid expression.
 
* Conditional expression: if <condition> then <expression> else <expression> end
* Logical expressions: 'and' and 'or' are supported 
* Math expressions: '+', '-', '/', '*', '^' (power)
* Fields in expressions may be references with a dollar sign before, e.g. ModifiedBy: $CreatedBy. To reference field from a upstream table definition use 'parent.' prefix, e.g. $parent.FieldName 
* Constants: strings, double and long values, null are supported as constant types. Strings are defined by double quotes.
  To escape double quote use '\'.
* Lists are a comma valued list of expressions surrounded by square brackets

>     # Record ID will not be a part of output
>     RecordID(transient=true)    : Sequence(start=1,step=1)
>     ObjectID                    : Guid()
>     CreatedBy                   : ListFromFile(file = "lists/Name-LastName.txt")
>     CreatedOn                   : Time(format="MM/dd/yyyy HH:mm:ss.000", min="1/1/2016 12:00:00.000", max=Now())
>     ModifiedBy                  : if $ModifiedOn = null then null else ListFromFile(file = "lists/Name-LastName.txt") end
>     
>     # Multi-line field definition
>     ModifiedOn(nulls=20)         : {
>            Time(format="MM/dd/yyyy HH:mm:ss.000", 
>                 min=$CreatedOn, 
>                 max=Now())
>     }
>     
>     # Most of the records should be active 
>     IsActive                    : WeightedList ( values = [ 0, 1], weights = [ 5, 95 ] )
>     Description                 : Concat(list=[ "Auto-generated ", $RecordID ])
>     SerialNumber(nulls=10)      : Regexp(pattern="[0-9]{6}")
