There is some information about entries for the document.

# Classes
There is only one basic class to work with document entries:
- `DocumentEntries` &mdash; class to work with document's entries. Can contain any information, which should be presented in `PageStyle`'s `test_format` object.

# Usage in `Assignment` definitions
Document Entries class can be obtained with importing `Imports` module from `Modules`:
```Python
import Modules.Imports as Imports
```
This class contained in `Imports.Entries` module.

## Document Entries
This class containing any information which can be presented in page layout.

For example, look at the `test_format` variable in [Document Layout](https://github.com/AriosJentu/TestingDocumentGenerator/wiki/Document-Layout) page:
```LaTeX
\generatepage{ {control_event} \#{event_number} }{ {student} }{ {group} }{ 
	{excercises}
}
```
Here defined format-variables of document &mdash; `{control_event}`, `{event_number}`, and page variables &mdash; `{student}`, `{group}` and `{excercises}`. First of them will be replaces with `DocumentEntries` object. Page variables parses automatically from `file`, from `name` or from `count` (Look at the [usage](https://github.com/AriosJentu/TestingDocumentGenerator/blob/main/README.md)).

`test_format` string is a format-string, such that this variables should be moved in curly brackets in this string.

Usage:
```Python
control_event = "Name"
event_number = 1
document_entries = Imports.Entries.DocumentEntries(control_event=control_event, event_number=event_number)
```
This example generates entries with control event name and event number, which will be replaced in document page in `test_format`.