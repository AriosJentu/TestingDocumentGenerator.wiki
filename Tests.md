There is some information about tests with exercises.

# Classes
There is only one class with possibility to generate tests with exercises:
- `Test` &mdash; class of tests which containing list of objects of `Excercise` class.

# Usage in `Assignment` definitions
Tests can be obtained with importing `Imports` module from `Modules`:
```Python
import Modules.Imports as Imports
```
Main class contained in `Imports.Tests` module.

## Tests

### Test
Test class can generate tests with exercises, which can be obtained with [Excercises](https://github.com/AriosJentu/TestingDocumentGenerator/wiki/Excercises) class. 
```Python
test = Imports.Tests.Test([excercise1, excercise2])
```
Also, it's possible to use next syntax:
```Python
test = Imports.Tests.Test()
test.append(excercise1)
test.append(excercise2)
```
This example generates test with two excercises.