# Instructions for Agents

Write Python resembling BARR-C's coding style, e.g.,

```python
def foo(x: int) -> int:
    """
    This is a Google-style docstring that describes the function.

    Args:
        x (int): The input to the function.

    Returns:
        int: The result of the function.
    """
    for i in range(x):
        do_something()
        do_something_else()

        yield i
    
    do_something_here()
    y = 100
    do_whatever_else(y)
    
    for i in range(x):  # vertical space because this followed a statement
        for j in range(x):  # no vertical space between contiguous, nested control flow blocks
            do_something_else()

            for k in range(x):  # vertical space because this followed a statement
                yield i
    
    for i in range(x):  # no vertical space between contiguous control flow blocks
        if i % 2 == 0:
            yield i
        else:
            yield i * 2
            break
        
        if i % 3 == 0:  # vertical space between non-contiguous, peer-level control flow blocks
            yield i * 3
    else:
        do_something_else()
        
    return x  # space before return if not directly below function definition
```

Do not use too many comments. Use a line length of 120 characters. Do not import annotations from future; assume Python 3.13+ by default. Recall that you can use the following constructs:

```python
class MyGenericClass[T]:  # generic class syntax
    def __init__(self, x: T):
        self.x = x

    def my_method[U](self, item: U) -> T:  # generic method
        return self.x + item  # no space if return directly below method definition
    
    def my_other_method(self, item: int | str | float | None = None) -> None: 
        match item:  # match statement allowed
            case int():
                ...
            case str():
                ...
            case _:
                raise ValueError(f"Invalid item: {item}")
        
        try:
            if y := my_method(item):  # walrus operator allowed
                ...
        except Exception as e:
            ...

    def my_third_method(self, items: list[int]) -> None:  # new container type hinting syntax preferred
        ...
```

The package file structure should be as follows:

```
my_library/
├── __init__.py
├── py.typed  # a marker file for type checking
├── _globals.py  # a module containing global constants, variables, etc.
├── model/  # a public package
│   ├── __init__.py  # imports all the public stuff from the subpackages
│   ├── _base.py  # a base module containing the base classes, functions, etc., if applicable
│   ├── ...
│   └── _middleware.py  # example module -- the leading underscore indicates it's not part of the public API
├── data/  # a public package
...
└── _internal/
    ├── __init__.py
    ├── base.py  # because the parent has a leading underscore, everything under is private so no need to specify underscore
    └── other_module.py
```