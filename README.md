# Timer Clock

**Author:** Avhurhi Ufuoma

## Overview

The **Timer Clock** is a Python project that implements a 24-hour digital clock using object-oriented programming (OOP). The project demonstrates how to create and manipulate objects, use private attributes, implement special methods, and perform time calculations.

The `Timer` class stores hours, minutes, and seconds, displays the current time in the `hh:mm:ss` format, and provides methods to increment or decrement the time by one second while correctly handling rollovers.

---

## Features

* Displays time in `hh:mm:ss` format.
* Automatically adds leading zeros to single-digit values.
* Advances the timer by one second.
* Moves the timer backward by one second.
* Correctly wraps around the 24-hour clock.
* Uses private attributes to protect the timer's state.
* Supports input validation for integer values.

---

## Technologies Used

* Python 3
* Object-Oriented Programming (OOP)

---

## Project Structure

```text
.
├── timer.py
└── README.md
```

---

## How It Works

### Helper Function: `two_digits()`

The `two_digits()` function formats a number as a two-digit string.

Example:

```python
print(two_digits(5))
print(two_digits(12))
```

Output:

```text
05
12
```

This function is used by the `Timer` class whenever the time needs to be displayed.

---

## The `Timer` Class

The `Timer` class represents a digital clock.

### Constructor

```python
Timer(hours=0, minutes=0, seconds=0)
```

#### Parameters

| Parameter | Description   | Default |
| --------- | ------------- | ------- |
| `hours`   | Hour (0–23)   | `0`     |
| `minutes` | Minute (0–59) | `0`     |
| `seconds` | Second (0–59) | `0`     |

Example:

```python
timer = Timer(23, 59, 59)
```

---

## Private Attributes

The class stores time using private attributes:

```python
self.__hours
self.__minutes
self.__seconds
```

These attributes cannot be accessed directly outside the class, helping to protect the object's internal state.

---

## Methods

### `__str__()`

Returns the timer as a string in the format:

```text
hh:mm:ss
```

Example:

```python
timer = Timer(7, 5, 9)
print(timer)
```

Output:

```text
07:05:09
```

---

### `next_second()`

Increments the timer by one second.

Example:

```python
timer = Timer(23, 59, 58)

print(timer)

timer.next_second()
print(timer)

timer.next_second()
print(timer)
```

Output:

```text
23:59:58
23:59:59
00:00:00
```

---

### `prev_second()`

Decrements the timer by one second.

Example:

```python
timer = Timer(0, 0, 1)

print(timer)

timer.prev_second()
print(timer)

timer.prev_second()
print(timer)
```

Output:

```text
00:00:01
00:00:00
23:59:59
```

---

## Example Program

```python
timer = Timer(23, 59, 59)

print(timer)

timer.next_second()
print(timer)

timer.prev_second()
print(timer)
```

Output:

```text
23:59:59
00:00:00
23:59:59
```

---

## Input Validation

To prevent invalid input, validate the constructor arguments.

Example:

```python
class Timer:
    def __init__(self, hours=0, minutes=0, seconds=0):
        if not all(isinstance(value, int)
                   for value in (hours, minutes, seconds)):
            raise ValueError(
                "Hours, minutes, and seconds must all be integers."
            )

        self.__hours = hours
        self.__minutes = minutes
        self.__seconds = seconds
```

Example:

```python
try:
    timer = Timer(12, "30", 45)
except ValueError as e:
    print(e)
```

Output:

```text
Hours, minutes, and seconds must all be integers.
```

---

## Concepts Demonstrated

This project demonstrates the following Python concepts:

* Classes and Objects
* Constructors (`__init__`)
* Encapsulation
* Private Attributes
* Special Methods (`__str__`)
* Helper Functions
* String Formatting
* Conditional Statements
* Nested `if` Statements
* Exception Handling
* State Management
* Time Arithmetic

---

## Possible Improvements

Future versions of the project could include:

* Validation that hours remain within `0–23`.
* Validation that minutes and seconds remain within `0–59`.
* Add methods to increment or decrement by any number of seconds.
* Add methods to increment or decrement minutes and hours.
* Support for 12-hour (AM/PM) format.
* Comparison operators (`==`, `<`, `>`).
* Ability to reset the timer.
* Unit tests using Python's `unittest` framework.
* Support for initializing the timer from a string such as `"13:45:30"`.

---

## Learning Objectives

This project is an excellent exercise for beginners learning Python because it reinforces:

* Creating and using classes
* Working with object attributes
* Understanding encapsulation
* Writing reusable helper functions
* Using special methods
* Managing object state
* Solving real-world problems with algorithms
* Applying logical thinking through nested conditions

---

## License

This project is provided for educational purposes. You are free to modify, improve, and use it for learning and personal projects.

---

## Author

**Avhurhi Ufuoma**

GitHub: **https://github.com/avhurhiufuoma**
