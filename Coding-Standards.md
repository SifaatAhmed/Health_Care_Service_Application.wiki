****# Coding Standards: (Python)****
### General
* Avoid using names that are too general or too wordy. Strike a good balance between the two.
* Bad: data_structure, my_list, info_map, dictionary_for_the_purpose_of_storing_data_representing_word_definitions
* Good: user_profile, menu_options, word_definitions
* Don’t be a jackass and name things “O”, “l”, or “I”
* When using CamelCase names, capitalize all letters of an abbreviation (e.g. HTTPServer)

### Variable Name:
Variable name should in lower case. For multiple word variable the should in lower case with underscores. <br/>
# Example: 
i_love_my_country<br/>
for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).<br/>
Examples<br/>
is_student = True<br/>


### Type Variable Names
Names of type variables should normally use CapWords preferring short names: T, AnyStr, Num. It is recommended to add suffixes _co or _contra to the variables used to declare covariant or contravariant behavior correspondingly:<br/>

from typing import TypeVar<br/>

VT_co = TypeVar('VT_co', covariant=True)<br/>
KT_contra = TypeVar('KT_contra', contravariant=True)<br/>


### Global Variable Names
(Let's hope that these variables are meant for use inside one module only.) The conventions are about the same as those for functions.<br/>

Modules that are designed for use via from M import * should use the __all__ mechanism to prevent exporting globals, or use the older convention of prefixing such globals with an underscore (which you might want to do to indicate these globals are "module non-public").

### Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words.<br/>
# Examples
MAX_OVERFLOW<br/>
TOTAL

### Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).


### Method Name:
Method name should in lower case. For multiple word variable the should in lower case with underscores.
# Example: 
def my_function():<br/>
 print("Hello from a function")


### Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in lower case with underscores.
 

### Class Name:
 Class names should normally use the *Pascal Casing* convention.
# Example:
class MyClass:
 x = 7

###  Instance Variables
* Instance variable names should be all lower case
* Words in an instance variable name should be separated by an underscore
* Non-public instance variables should begin with a single underscore
* If an instance name needs to be mangled, two underscores may begin its name
