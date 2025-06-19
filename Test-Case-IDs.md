# Test Case IDs

In the latest TabbySet update, we introduced IDs within `TestCase` model and CSV1 format.

This page describes the essentials connected to https://gitlab.exactpro.com/vivarium/model-dev/gx-core-components-repository/-/issues/78

## What was changed

We did our best to make the migration process as smooth as possible, so the changes are minimal.

### TestCase Model

Added `id` property to `TestCase` model.

```mermaid
classDiagram
  class TestCaseOld{
      +str name
      +str description
      +FlexTable steps
    }
  class TestCaseNew{
      +str name
      +str description
      +FlexTable steps
      +str id
    }
```

It is not necessary to update the old code, as our `Csv1Reader` and `Csv1Writer` apply the most consistent approach for the test cases with invalid ID.

### CSV1 Standard

The legacy "Symbol" slot was removed from CSV1, and now we have ID slot on its place.

![image](https://github.com/user-attachments/assets/d700c407-6799-4622-9c1a-f6729a0d430a)

In general, `Csv1Reader` detects incorrect ID and replaces it during processing. The replacing ID uses an algorithm, ensuring the same ID for the same test case every reading. However, it is recommended to migrate the old CSV1 files in order to keep tests' IDs in the case of changes.

## Migration Tools

We provide a script, which automatically refactors all CSV1 test cases in the folder. It replaces Symbol slot with ID slot, and adds a "Symbol" column if the test case lacks it.

> Be cautios with already migrated scripts. Double migration may lead to unexpected results.

```py
from tabbyset.scripts.migration import migrate_legacy_csv1_folder
migrate_legacy_csv1_folder('./path/to/csv1/folder')
```

## How does the new ID work?

New ID is a representation of UUID (Universally Unique Identifier), which is supposed to be unique in the whole universe between independent systems. So the chance that 2 test cases unintentionally have the same ID is lower than negligible.

Here is an example of UUID - `2e9b7b8c-2d9f-4f65-858a-1bb339885e23`

In Python, `uuid` package is a part of the standard library, so you can manually generate your own IDs. However, it is not necessary, as we provide a new tool ensuring data consistency.

## Tests Tracker

`tabbyset.TestsTracker` is an object providing utilities for ID management and basic read-write operations. It is recommended to prioritize usage of `TestsTracker` before readers and writers until `TestsTracker`'s functionality is enough for your use case.

```mermaid
classDiagram
  class TestsTracker {
    +UUID NAMESPACE_TEST_CASE
    +str new_id()
    +str get_id_from_steps(test_case)
    +bool is_valid_id(id)
    +TestCase new_test()
    +TestCase copy_test(test_case)
    +TestCase fork_test(test_case)
    +List~TestCase~ read_file(path)
    +List~TestCase~ read_folder(path)
    +write_to_file(path, test_cases)
  }
```

### ID utilities

- `new_id()` generates a completely random ID using UUIDv4 algorithm
- `get_id_from_steps(test_case)` generates an ID based on test case's steps using UUIDv5 algorithm. Be aware, that this ID is the same for 2 test cases with identical steps.
  - `NAMESPACE_TEST_CASE` is used as a namespace during UUIDv5 generation.
- `is_valid_id(id)` checks if provided string is a valid UUID.

### Single test operations

- `new_test()` creates new TestCase instance based on the provided information with ID created by `TestsTracker.new_id()` method. Keep in mind, that the default `TestCase` constructor does not generate ID for you.
- `copy_test()` creates a copy of a provided test case, keeping the original ID. Use it, when you have no intentions of creating a new test case on the base of the old one.
- `fork_test()` creates a copy of a provided test case, replacing the old ID with the one from `TestsTracker.new_id()`. Use it, when you want to create a new test case on the base of the old one.

### Read-Write utilities

- `read_file(path)` extracts all test cases from a specified file.
- `read_folder(path)` extracts all test cases from a specified folder.
- `write_to_file(path, test_cases)` saves all provided test cases into the specified file.

## ID Consistency Mechanisms

- `Csv1Reader` generates ID with `TestsTracker.get_id_from_steps()` whenever it faces an invalid ID (or old Symbol)
- `Csv1Writer` generates ID with `TestsTracker.new_id()` whenever writing of invalid ID is required.

## Instructions for Specific Use Cases

### I create new test case in spreadsheet software (Excel, LibreOffice, etc.)

You have to generate the ID and paste it into the required slot in CSV1.

There are several methods of generation:
- Use online UUID generator - https://www.uuidgenerator.net/version4 
- From python console
  - ```py
    from uuid import uuid4
    uuid4()
    ```
  - ```py
    import tabbyset as tbs
    tbs.TestsTracker.new_id()
    ```

### I read legacy CSV1 files with Symbol

No immediate actions are needed, however, it is recommended to migrate the source CSV1 file:

```py
from tabbyset.scripts.migration import migrate_legacy_csv1_folder
migrate_legacy_csv1_folder('./path/to/csv1/folder')
```

### I generate CSV1 test cases from the scratch inside a script

Use `TestsTracker.new_test()` or `TestsTracker.new_id()` to generate ID for your new tests.

```py
import tabbyset as tbs

# create test with valid id
test_case = tbs.TestsTracker.new_test(name='name', steps=[])

# directly create TestCase
test_case = tbs.TestCase(name='name', steps=[], id=tbs.TestsTracker.new_id()
```

### I generate CSV1 test cases based on already existing ones

Use `TestsTracker.fork_test()` to create new test with unique ID.

```py
import tabbyset as tbs

new_test = tbs.TestsTracker.fork_test(base_test)
```

### I generate CSV1 one-time test cases based on already existing ones and want to keep original ID

Use `TestsTracker.copy_test()` to create a copy of the base test with the same ID.

```py
import tabbyset as tbs

new_test = tbs.TestsTracker.copy_test(base_test)
```

### I generate CSV1 in the script and want to have the same ID for the same scenario

You need to use UUIDv5 generation. It always generates the same ID for the same inputs. Describe your situation in a string and provide it to the `uuid5()`. Use `TestsTracker.NAMESPACE_TEST_CASE` as the namespace.

```py
from uuid import uuid5
import tabbyset as tbs

new_test = tbs.TestCase(name='name', 
                        steps=[], 
                        id=str(uuid5(tbs.TestsTracker.NAMESPACE_TEST_CASE, 'scenario description')))
```