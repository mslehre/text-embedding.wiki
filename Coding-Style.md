# **Most important** 
- all names and comments in **english**
- **4 spaces** for indentation
- easily readable and testable code
- keep **comments up-to-date**
- all modules, classes, functions and methods have a **docstring in [google style](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)** 
- [typing](https://docs.python.org/3/library/typing.html) for functions
- [PEP8](https://peps.python.org/pep-0008/) as base for this python coding style

# Python Code Layout
We are using [PEP8](https://peps.python.org/pep-0008/) as a base for this python coding style.
## Indentation
- 4 spaces for indentation
- alignment of arguments if linebreaks in the argument list

Example for argument list with correct indents:

    def func(param1: int, param2: int,
             param3: float, param4: str,
             param5: str)

## Imports
- always at the beginning after comments about the module
- new line for each import

## Linebreaks
- blank  lines to structure the code in logic sections
- avoid to many blank lines
- linebreak before binary operators for long expressions

Exapmle for aligning operators and operants:

    income = (gross_wages
              + taxable_interest
              + (dividends - qualified_dividends)
              - ira_deduction
              - student_loan_interest)

## Whitespacing
- avoid unnecessary whitespaces
- **no spaces** before commas, semicolons, colons, opening brackets for argument lists, slicing parameters
- space before and after assignments (=, +=, ...), comparisons(==, !=, ...), booleans (and, or, not)
- **but no spaces** around argument assignments in functions

Example for spacing in different situations:

    A = [[1, 2, 3],
         [4, 5, 6]]  # Align the lines after linebreak

    A[:,0] = A[:,1]  # No spaces around ',' in slicing brackets

    func(matrix=A, axis=0)  # No spaces for argument assignments
    
## Comments
- always **up-to-date**
- each function gets docstring (see below)
- block-comments: aligned with code, each line starts with '#' (also blank lines)
- inline-comments: at least 2 spaces apart from code, startig with '#' and a space   

Example for block- and inline- comment: 

    # Block-comment for entire code starts here.
    # 
    # Use blank lines for logic eperation.
    # Also blank lines get the '#' at the start.
    # Block-comment ends here.

    print('Hello world.')  # Inline-comment if needed

## Variable Names
- **classes**: nouns (capital initial)
- **functions**: verbs (small letters)
- **variables**: as needed (small letters)
- **constants**: as needed (all capital letters)
- underscores allowed if needed
- never use l (small L), O (captital o), I (capital i) as a single character name

Example for names:

    class Example:
        """Docstring in google style ..."""

    def get_sum(param1: int, param2: int) -> int:
        """Docstring in google style ..."""
        return param1 + param 2
    
    count_max = 19

## Docstrings 
We are using docstring with google style, see [examples](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) for explicit information.  
For functions and class methods a docstring could look like this:     

    def func(param1: int, param2: str) -> bool:
        """Example function with types documented in the docstring.

        Args:
            param1 (str): The first parameter.
            param2 (int): The second parameter.

        Returns:
            bool: The return value. True for success, False otherwise.

        """
        return True if string(param1) + param2 > 0 else False
1. first sentence to describe the function
2. list of arguments with name, type and describtion
3. list of returns with name, tape and description      
Do not include the self parameter (for class methods) in the Args section.  

 
Please see [this page](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) for docstrings for classes or more information. 

## Typing
- indicate the types of the arguments ("param_name: type") and returns ( -> type) for each function  
- if more than one type possible: seperate types with '|'
- if no return: set return type to None: -> None

Example for function with several possible types and no return value:
    
    def print_sum(param1: int | float, param2: int | float) -> None:
        """Docstring in google style ..."""
        print(param1 + param2)
     

Please see [this page](https://docs.python.org/3/library/typing.html) for more information on typing and type hints. 

# Keep in Mind

- no redundance
- no surprises in the code
- one class has only one purpose
- classes can be expanded, but not modified excessively
- derived class extends base class without restrictions or changes, derived classes can be used insead of basis class