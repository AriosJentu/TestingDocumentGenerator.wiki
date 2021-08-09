There is some information about assignment class.

# Classes
There is only one basic class to work with document entries:
- `Assignment` &mdash; parent class from which you can create your own assignment.

# Usage in `Assignment` definitions
Assignment class can be obtained with importing `Imports` module from `Modules`:
```Python
import Modules.Imports as Imports
```
This class contained in `Imports.Assignments` module.

## Inheritance `Assignment`
To generate your own assignment, need to inherit class `Assignment` with new class name, which would satisfies your assignment. There is no initialization function, only parameters of the class, which are next:
- `layout` &mdash; object of class `DocumentLayout` with information about document and it's pages (information can be read [here](https://github.com/AriosJentu/TestingDocumentGenerator/wiki/Document-Layout)).
- `test` &mdash; object of class `Test` with information about all exercises in this assignment (information can be read [here](https://github.com/AriosJentu/TestingDocumentGenerator/wiki/Tests)).
- `entries` &mdash; object of class `Entries`. By default replaced in generation with script arguments, and doesn't need to be defined (read [usage](https://github.com/AriosJentu/TestingDocumentGenerator/blob/main/README.md)).
- `document_entries` &mdash; object of class `DocumentEntries` with information about page layout entries (information can be read [here](https://github.com/AriosJentu/TestingDocumentGenerator/wiki/Document-Entries)).
- `prefix` &mdash; string with document's `filename` prefix. Can be any string. If document created with prefix in name (by default it's `True`), it will be added in front of document's `filename`.
- `number` &mdash; number of the document of this prefix classification. Used in parsing of `usage`-arguments. Should be without any conflicts with this index on the same assignment keys (about assignment keys read [here](https://github.com/AriosJentu/TestingDocumentGenerator/wiki/Modules)).
- `generation_folder` &mdash; string of the folder where documents will be generated. By default it's `Generated` folder at the top of the project.

Usage:
```Python
control_event = "My First Assignment"
event_number = 1
my_layout = Imports.Documents.DocumentLayout(layout_location, page_style)
document_test = Imports.Tests.Test([excercise1, excercise2, excercise3])
document_entries = Imports.Entries.DocumentEntries(control_event=control_event, event_number=event_number)

class MyAssignment(Imports.Assignments.Assignment):
	layout = my_layout
	test = document_test
	document_entries = document_entries
	prefix = "assignment"
	number = event_number
```
Then this assignment can be imported in [AssignmentsInformation](https://github.com/AriosJentu/TestingDocumentGenerator/wiki/Modules) object of the current module.

More examples of the assignment definitions can be found on [tests](https://github.com/AriosJentu/TestingDocumentGenerator/tree/tests) branch, for example &mdash; [here](https://github.com/AriosJentu/TestingDocumentGenerator/blob/tests/Modules/test1/Information/Test1.py) and [here](https://github.com/AriosJentu/TestingDocumentGenerator/blob/tests/Modules/test1/Information/Test2.py).