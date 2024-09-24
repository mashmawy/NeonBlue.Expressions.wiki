## **String Functions**

| Function Name | Purpose                                     | Arguments                  | Return Value | Example                     |
|---------------|---------------------------------------------|----------------------------|--------------|-----------------------------|
| substring     | Extracts a   substring                      | string,   integer, integer | String       | substring("hello",   1, 2)  |
| left          | Extracts left part of string                | string, integer            | String       | left("hello", 2)            |
| right         | Extracts right   part of string             | string,   integer          | String       | right("hello",   2)         |
| upper         | Converts string to uppercase                | string                     | String       | upper("hello")              |
| lower         | Converts   string to lowercase              | string                     | String       | lower("HELLO")              |
| cap           | Capitalizes first letter of each word       | string                     | String       | cap("hello world")          |
| contain       | Checks if   string contains another string  | string, string             | Boolean      | contain("hello",   "world") |
| startwith     | Checks if string starts with another string | string, string             | Boolean      | startwith("hello", "he")    |
| endwith       | Checks if   string ends with another string | string, string             | Boolean      | endwith("hello",   "lo")    |
| replace       | Replaces occurrences of a string            | string, string, string     | String       | replace("hello", "e", "o")  |
| concat        | Concatenates   strings                      | string, string             | String       | concat("hello",   "world")  |
| trim          | Removes leading and trailing whitespace     | string                     | String       | trim(" hello world ")       |
| ltrim         | Removes   leading whitespace                | string                     | String       | ltrim("   hello world ")    |
| rtrim         | Removes trailing whitespace                 | string                     | String       | rtrim(" hello world ")      |
| padleft       | Pads left side   of string                  | string,   integer, char    | String       | padleft("hello",   5, ' ')  |
| padright      | Pads right side of string                   | string, integer, char      | String       | padright("hello", 5, ' ')   |




## **Mathematical Functions**

| Function Name | Purpose                             | Arguments                   | Return Value        | Example           |
|---------------|-------------------------------------|-----------------------------|---------------------|-------------------|
| abs           | Calculates   absolute value         | numeric                     | Numeric             | abs(-5)           |
| acos          | Calculates arccosine                | numeric (-1 to 1)           | Numeric (radians)   | acos(0.5)         |
| acosh         | Calculates   hyperbolic arccosine   | numeric (>=   1)            | Numeric             | acosh(1.5)        |
| asin          | Calculates arcsine                  | numeric (-1 to 1)           | Numeric (radians)   | asin(0.5)         |
| asinh         | Calculates   hyperbolic arcsine     | numeric                     | Numeric             | asinh(1)          |
| atan          | Calculates arctangent               | numeric                     | Numeric (radians)   | atan(1)           |
| cbrt          | Calculates   cube root              | numeric                     | Numeric             | cbrt(8)           |
| ceiling       | Rounds up to nearest integer        | numeric                     | Integer             | ceiling(3.14)     |
| clamp         | Clamps a   number within a range    | numeric,   numeric, numeric | Numeric             | clamp(5, 1,   10) |
| cos           | Calculates cosine                   | numeric (radians)           | Numeric             | cos(0)            |
| cosh          | Calculates   hyperbolic cosine      | numeric                     | Numeric             | cosh(1)           |
| exp           | Calculates exponential              | numeric                     | Numeric             | exp(1)            |
| floor         | Rounds down to   nearest integer    | numeric                     | Integer             | floor(3.14)       |
| log           | Calculates natural logarithm        | numeric (positive)          | Numeric             | log(2.71828)      |
| log10         | Calculates   base-10 logarithm      | numeric   (positive)        | Numeric             | log10(100)        |
| log2          | Calculates base-2 logarithm         | numeric (positive)          | Numeric             | log2(4)           |
| sin           | Calculates   sine                   | numeric   (radians)         | Numeric             | sin(0)            |
| sinh          | Calculates hyperbolic sine          | numeric                     | Numeric             | sinh(1)           |
| sqrt          | Calculates   square root            | numeric   (non-negative)    | Numeric             | sqrt(4)           |
| tan           | Calculates tangent                  | numeric (radians)           | Numeric             | tan(0)            |
| tanh          | Calculates   hyperbolic tangent     | numeric                     | Numeric             | tanh(1)           |
| truncate      | Truncates a number                  | numeric                     | Numeric             | truncate(3.14)    |
| pow           | Calculates   power                  | numeric,   numeric          | Numeric             | pow(2, 3)         |
| round         | Rounds a number                     | numeric, integer (optional) | Numeric             | round(3.14)       |
| atanh         | Calculates   hyperbolic arctangent  | numeric (-1 to   1)         | Numeric   (radians) | atanh(0.5)        |



## **Logical Functions**

| Function Name | Purpose                             | Arguments                            | Return Value | Example                  |
|---------------|-------------------------------------|--------------------------------------|--------------|--------------------------|
| isnull        | Checks if a   value is null         | value                                | Boolean      | isnull(null)             |
| not           | Performs logical negation           | boolean                              | Boolean      | not(true)                |
| iif           | Implements an   if-else conditional | condition,   true_value, false_value | Any          | iif(true,   "yes", "no") |
| and           | Performs logical AND                | boolean, boolean                     | Boolean      | and(true, false)         |
| or            | Performs   logical OR               | boolean,   boolean                   | Boolean      | or(true,   false)        |







## **Date/Time Functions**

| Function Name | Purpose                          | Arguments            | Return Value | Example                                   |
|---------------|----------------------------------|----------------------|--------------|-------------------------------------------|
| minutesdiff   | Calculates   minutes difference  | datetime,   datetime | Integer      | minutesdiff("2023-01-01",   "2023-01-02") |
| hourdiff      | Calculates hours difference      | datetime, datetime   | Integer      | hourdiff("2023-01-01", "2023-01-02")      |
| daydiff       | Calculates   days difference     | datetime,   datetime | Integer      | daydiff("2023-01-01",   "2023-01-02")     |
| addminutes    | Adds minutes to datetime         | datetime, integer    | Datetime     | addminutes("2023-01-01", 30)              |
| addhours      | Adds hours to   datetime         | datetime,   integer  | Datetime     | addhours("2023-01-01",   2)               |
| year          | Extracts year from datetime      | datetime             | Integer      | year("2023-01-01")                        |
| month         | Extracts month   from datetime   | datetime             | Integer      | month("2023-01-01")                       |
| day           | Extracts day from datetime       | datetime             | Integer      | day("2023-01-01")                         |
| hour          | Extracts hour   from datetime    | datetime             | Integer      | hour("2023-01-01   12:00:00")             |
| minutes       | Extracts minutes from datetime   | datetime             | Integer      | minutes("2023-01-01 12:00:00")            |
| seconds       | Extracts   seconds from datetime | datetime             | Integer      | seconds("2023-01-01   12:00:00")          |
| quarter       | Extracts quarter from datetime   | datetime             | Integer      | quarter("2023-01-01")                     |
| monthname     | Gets month   name from datetime  | datetime             | String       | monthname("2023-01-01")                   |
| quartername   | Gets quarter name from datetime  | datetime             | String       | quartername("2023-01-01")                 |
| dayname       | Gets day name   from datetime    | datetime             | String       | dayname("2023-01-01")                     |
| addays        | Adds days to datetime            | datetime, integer    | Datetime     | addays("2023-01-01", 1)                   |
| addmonths     | Adds months to   datetime        | datetime,   integer  | Datetime     | addmonths("2023-01-01",                   |
| addyears      | Adds years to datetime           | datetime, integer    | Datetime     | addyears("2023-01-01", 2)                 |






## **Conversions Functions**

| Function Name | Purpose                | Arguments | Return Value | Example                 |
|---------------|------------------------|-----------|--------------|-------------------------|
| cstring       | Converts to   string   | any       | String       | cstring(123)            |
| cbyte         | Converts to byte       | any       | Byte         | cbyte(128)              |
| cdatetime     | Converts to   datetime | any       | Datetime     | cdatetime("2023-01-01") |
| cbool         | Converts to boolean    | any       | Boolean      | cbool("true")           |
| clong         | Converts to   long     | any       | Long         | clong(1234567890)       |
| cdecimal      | Converts to decimal    | any       | Decimal      | cdecimal("123.45")      |
| cint          | Converts to   integer  | any       | Integer      | cint("123")             |
| cfloat        | Converts to float      | any       | Float        | cfloat("123.45")        |
| cdouble       | Converts to   double   | any       | Double       | cdouble("123.45")       |



## **Aggregates Functions**
| Function Name | Purpose                                            | Arguments   | Return Value          | Example       |
|---------------|----------------------------------------------------|-------------|-----------------------|---------------|
| sum           | Calculates the   sum of a column                   | Column name | Numeric               | sum(sales)    |
| count         | Counts the number of non-null values in a column   | Column name | Any data type         | count(sales)  |
| countd        | Counts the   number of distinct values in a column | Column name | Any data type         | countd(sales) |
| min           | Finds the minimum value in a column                | Column name | Numeric or Datetime   | min(sales)    |
| max           | Finds the   maximum value in a column              | Column name | Numeric or   Datetime | max(sales)    |
| first         | Returns the first value in a column                | Column name | Any data type         | first(sales)  |
| last          | Returns the   last value in a column               | Column name | Any data type         | last(sales)   |
| avg           | Calculates the average value in a column           | Column name | Numeric               | avg(sales)    |
| var           | Calculates the   variance in a column              | Column name | Numeric               | var(sales)    |
| std           | Calculates the standard deviation in a column      | Column name | Numeric               | std(sales)    |
| mean          | Calculates the   mean value in a column            | Column name | Numeric               | mean(sales)   |