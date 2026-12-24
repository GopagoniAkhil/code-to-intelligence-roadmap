# 01 · Python and Object-Oriented Programming

**Prerequisite:** none. **Goal:** write, debug and test functions that process real data.

## From basic to advanced

| Level | Topics | Evidence of understanding |
| --- | --- | --- |
| Foundation | Variables, numbers, strings, booleans, None; input/output; operators | Explain type conversion and avoid comparing strings with numbers |
| Control flow | if/elif/else, for, while, break, continue | Iterate records, validate inputs, skip invalid entries |
| Collections | list, tuple, dict, set; slicing; comprehensions | Select a container based on ordering, mutability and membership |
| Functions | Parameters, return values, scope, default arguments, type hints | Separate parsing from calculation and return a predictable result |
| Files and errors | with, CSV/JSON, try/except, raise, pathlib | Handle missing files and invalid records without hiding bugs |
| OOP | Classes, objects, instance methods, encapsulation, inheritance, polymorphism, composition | Model a reusable component and explain why it is a class |
| Advanced | Iterators/generators, decorators, context managers, concurrency, dependency management, testing | Process a large file lazily, design a testable module |

## Understand the essentials

Python is dynamically typed: a variable refers to an object, and objects have types. Lists and tuples are ordered; lists are mutable, tuples immutable. Dictionaries associate keys and values; sets support membership tests and eliminate duplicates. A function gives a meaningful name to a reusable operation. Prefer clear functions to unnecessarily complex classes.

OOP models related data and behavior together. Encapsulation protects invariants through a clear interface. Inheritance expresses an "is-a" relationship, while composition combines objects that collaborate. Polymorphism means different objects can be used through the same interface.

### Example — expense summary

```python
from decimal import Decimal

def summarize(rows: list[dict[str, str]]) -> dict[str, Decimal]:
    totals = {}
    for row in rows:
        category = row["category"]
        amount = Decimal(row["amount"])
        if amount < 0:
            raise ValueError("Expense amount must be nonnegative")
        totals[category] = totals.get(category, Decimal("0")) + amount
    return totals

rows = [{"category": "food", "amount": "120.50"},
        {"category": "travel", "amount": "80.00"},
        {"category": "food", "amount": "29.50"}]
print(summarize(rows))
assert summarize(rows)["food"] == Decimal("150.00")
```

Expected food total: 150.00; travel total: 80.00. Decimal avoids inappropriate floating-point rounding for money. In a real dataset, validate missing fields and invalid decimals separately.

### Example — a testable OOP component

```python
from dataclasses import dataclass

@dataclass
class ColumnRule:
    column: str

    def accepts(self, record: dict) -> bool:
        return record.get(self.column) is not None

rule = ColumnRule("price")
assert rule.accepts({"price": 0})
assert not rule.accepts({"price": None})
```

A data validation pipeline could compose several rules instead of putting every check inside one giant class. For large files, a generator yields records one by one instead of creating a huge list in memory.

## Practice ladder
1. Write a function that counts occurrences of words; use a dictionary.
2. Read expenses from a CSV, validate them, and export aggregated totals as JSON.
3. Add tests for empty data, a missing column, and negative amounts.
4. Build a class that validates records against multiple rules. Compare with a function-only design.
5. Explain the difference between equality and identity; test aliases and copies of lists.

**Interview question:** What is a generator, and when would you use one? It returns an iterator that yields values progressively, useful when loading every record at once would use too much memory.

## Resources
- [Python tutorial](https://docs.python.org/3/tutorial/)
- [Decimal](https://docs.python.org/3/library/decimal.html)
- [unittest](https://docs.python.org/3/library/unittest.html)
