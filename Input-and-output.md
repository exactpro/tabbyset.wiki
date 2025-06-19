# TabbySet test case input/output API

> This information is relevant for the first internal iteration of TabbySet. Some new information can be missing.

TabbySet primarily provides functionality for interaction with the "test case" entity widely used in Exactpro. It can be helpful for the following use cases:
- Operations with `CSV1`/`CSV2` files (e.g. merge, split)
- Updates of existing tests
- Generation of new tests

## Test case representation

Test case is represented as `TestCase` class. 

```mermaid
classDiagram
    class TestCase{
      +str name
      +str description
      +FlexTable steps

      +set_steps(list[dict])
      +copy() TestCase
    }
```


Here is example of how to create `TestCase` object:

```py
import tabbyset as tbs

test_case = tbs.TestCase(name="My empty test", steps=[])
```

### Test case steps

Set of steps in the test case is stored as `FlexTable` object. `FlexTable` class is created to handle any dynamic tabular data in general, but you, most likely, will work with it only as `steps` property in the `TestCase` object.

> You can think about `FlexTable` as about Python native list of dictionaries (`list[dict]`) with some additional features. Also, it is not necessary to provide `FlexTable` object on the `TestCase` creation or calling method `set_steps()`. Any iterable will be automatically converted to the right class under the hood.

```mermaid
classDiagram
    list~dict~ <|-- FlexTable
    class FlexTable{
      +list[str] columns

      +__init__(list[dict])
      +__getitem__(int | slice | str | dict) dict | list[dict] | list[str] | list[dict]
      +__contains__(dict) bool

      +append(dict)
      +extend(list[dict])
      +remove_column(str)
      +remove_columns(list[str])
      +copy() FlexTable
      +as_ascii_table() str
    }
```

`__getitem__()` and `__contains__()` are so-called Python "dunder" methods (double underscore methods). They define functionality called by specific Python operators:

- `list_of_dicts[1]` is the same as `list_of_dicts.__getitem__(1)`. It returns specific item in the list.
- `{ 'Action': 'New' } in list_of_dicts` (without `for`) is the same as `list_of_dicts.__contains__({ 'Action': 'New' })`. It defines whether provided item exists in the list.

`FlexTable.__contains__()` changes the default behavior specified for `list`. Instead, it returns `False` if table doesn't contain any items corresponding to the provided query (queries are described further), and `True` in other case.

> You don't need to specify all the keys of the dictionary to know if item exists in the `FlexTable`, but you might have false positive result if your query is not specific enough.

`FlexTable.__getitem__()` accepts 4 types of getter, from that `int` and `slice` are the default python getters:

```py
# int example
first_item = my_list[0]
# slice example
# Get every second element from index 1 to 8
sliced_list = my_list[1:8:2]
```

Custom types accepted by `__getitem__()`:
- `str` - returns list of values in the specified column (like in pandas). If the value is not specified in row, it is included as empty string (`''`)
- `dict` (query in the form of dictionary) - returns all rows corresponding to the query.

```py
steps = FlexTable([
  {'Action': 'New', 'Price': 100},
  {'Action': 'Amend', 'Price': 101}
])

# Get columns example
print(steps['Action'])  # ['New', 'Amend']
print(steps['Price'])  # [100, 101]

# Query items example
print(steps[{ 'Action': 'New' }])  # [{'Action': 'New', 'Price': 100}]
```

> In queries all the string values are converted to numbers if possible. So `test_case.steps[{"Price": "100"}]` is the same as `test_case.steps[{"Price": 100}]`.  
> Therefore, query statements can be used with numbers as well (`test_case.steps[{"Price": "> 100"}]`, `test_case.steps[{"Price": "> 100.0"}]`).

> As comparison of the float numbers is not always precise, it is recommended to use strings for float numbers: `table[{"Price": "100.0"}]`

Query statements can be:

- Equal value (`"<value>"`, `"= <value>"`)
  ```py
  test_case.steps[{"Action": "Quote"}]
  test_case.steps[{"Action": "= Quote"}]
  ```
- Not equal value (`"!= <value>"`)
  ```py
  test_case.steps[{"Action": "!= Quote"}]
  ```
  - Special case - value is not empty (`"!= "` - space symbol is required)
    ```py
    # Get all steps with the specified price
    test_case.steps[{"Price": "!= "}]
    ```
- Greater than value (`"> <value>"`)
  ```py
  test_case.steps[{"Price": "> 100"}]
  ```
- Greater than or equal value (`">= <value>"`)
  ```py
  test_case.steps[{"Price": ">= 100"}]
  ```
- Less than value (`"< <value>"`)
  ```py
  test_case.steps[{"Price": "< 100"}]
  ```
- Less than or equal value (`"<= <value>"`)
  ```py
  test_case.steps[{"Price": "<= 100"}]
  ```

> If query dictionary contains multiple keys, all of them should be satisfied (acts as `AND` statement).

For example, the following will return all rows with "Action" equal to "Quote" and "Price" greater than 100:

```py
test_case.steps[{"Action": "Quote", "Price": "> 100"}]
```

> `FlexTable` get item operation returns new instance of `FlexTable` if it is applicable. This means, that you can chain queries.

Examples of chain queries:

```py
# Get all steps with prices in range from 90 to 100
test_case.steps[{'Price': '>= 90'}][{'Price': '<= 100'}]

# Make it safer by querying steps with the specified price on the first place
test_case.steps[{'Price': '!= '}][{'Price': '>= 90'}][{'Price': '<= 100'}]

# Get only the list of prices in range from 90 to 100 in the test case
test_case.steps[{'Price': '!= '}][{'Price': '>= 90'}][{'Price': '<= 100'}]['Price']
```

## Read and write to CSV1 files

TabbySet provides `Csv1Reader` and `Csv1Writer` classes, which are used for reading and writing data to the files of corresponding format.

```mermaid
classDiagram

class Csv1Reader {
  +__init__(file)
  +__iter__() Iterator[TestCase]

  +read_all() list[TestCase]
  +read_one() TestCase
  +restart_reading()
  +check_validity() bool
  +close()
}

class Csv1Writer {
  +__init__(file)

  +write(TestCase)
  +write_many(list[TestCase])
  +close()
}

TestCase <-- Csv1Reader : Creates during reading
TestCase --> Csv1Writer : Written to the file

```

Implementation of `Csv1Reader.__iter__()` allows to iterate through the object using `for in`:

```py
import tabbyset as tbs

csv1_reader = tbs.Csv1Reader('path/to/file.csv')
for test_case in csv1_reader:
  #  Reader provides all the test cases in the file 
  #  as `tabbyset.TestCase` objects in the order they appear in the file.
``` 

> Reader and writer accept file on initialization in both path ('path/to/file') and opened file (`open('path/to/file')`) formats. However, it is recommended to provide just a path to file in order to have better error reporting in the case of invalid file.

Generic example of usage of `Csv1Reader` and `Csv1Writer` in the tandem - choosing only the cases with the `Quote` action:

```py
import tabbyset as tbs

csv1_reader = tbs.Csv1Reader('test_cases_to_filter.csv')
csv1_writer = tbs.Csv1Writer('filtered_test_cases.csv')

for test_case in csv1_reader:
    if {'Action': 'Quote'} in test_case.steps:
        csv1_writer.write(test_case)

csv1_reader.close()
csv1_writer.close()     
```

> `Csv1Writer` creates file only when `write()` method is called for the first time.

> It is a good practice to call `close()` method of reader and writer. It helps save resources and avoid possible collisions when 2 different objects try to access the same file.

## Read and write to CSV2 files

Utilities for CSV2 files are very similar to CSV1 utilities, described below. The only difference is that `Csv2Writer` requires list of global columns on the initialization. It is the union of columns of all the test cases in the future file. Unfortunately, writer can't know all the columns before you write the last test case.

```mermaid
classDiagram

class Csv2Reader {
  +__init__(file)
  +__iter__() Iterator[TestCase]

  +read_all() list[TestCase]
  +read_one() TestCase
  +restart_reading()
  +check_validity() bool
  +close()
}

class Csv2Writer {
  +__init__(file, global_columns)

  +write(TestCase)
  +write_many(list[TestCase])
  +close()
}

TestCase <-- Csv2Reader : Creates during reading
TestCase --> Csv2Writer : Written to the file

```