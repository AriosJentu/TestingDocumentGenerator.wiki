There is some information about excercises. There is misspelling in code, because correct is `exercise`, but I made a mistake in first time, and found it just now :laughing:. In next part of documentation this mistake will be saved as it is so as not to get confused.

# Classes
There is only one class with possibility to generate excercises:
- `Excercise` &mdash; class of exercises which containing list of objects of `TasksInformation`.

# Usage in `Assignment` definitions
Excercises can be obtained with importing `Imports` module from `Modules`:
```Python
import Modules.Imports as Imports
```
Main class contained in `Imports.Excercises` module.

## Excercises

### Excercise
Excercise can generate excercises with presented tasks. It also contains title of the excercise. Tasks can be shuffled, title can be updated with `title-updater`-function for excercise.
```Python
excercise1 = Imports.Excercises.Excercise([tasksinfo1, tasksinfo2])
excercise2 = Imports.Excercises.Excercise([tasksinfo3], title="Title of the excercise")
```
This example generates two excercises with two tasks information. First excercise haven't title, second has a title `Title of the excercise`. Also, available method `append` to append tasks information into excercise.

To shuffle tasks (by default there is no shuffling) in excercise, use method `set_shuffle_state` with boolean argument:
```Python
excercise.set_shuffle_state(True)
```

## `Updater`-function
Excercises has function to update title of the excercises. This function represents as function of one argument &mdash; `str`, and returns `str` &mdash; updated title of the excercise.
Usage:
```Python
def excercise_update_title(title):
	return title.replace("12", "14")

excercise = Imports.Excercises.Excercise([tasksinfo1, tasksinfo2], title="Title #12")
excercise.set_title_updater_function(excercise_update_title)
```
This example generates excercise with title, which in generation will be updated with function `excercise_update_title`. It can be used in different situations, where excercise can use different titles.