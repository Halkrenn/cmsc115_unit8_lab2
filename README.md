# Reflection - AI Number Program Lab

## Student Name
Brennan Gonnermann

## GitHub Repository Link
https://github.com/Halkrenn/cmsc115_unit8_lab2

## Iteration 1

What the AI code does:
The first prompt specified the signature but did not define the result. The generated method added all elements and returned the sum.

Tests passed/failed:
testSingleValue passed. testBasicArray, testNegativeNumbers, and testEmptyArray failed.

What surprised you:
The single-value test passed even though the method did the wrong operation. An array with several values made the difference clear.

Commit message:
Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
The new prompt asked for the largest value. The method started with the first element and compared each later element to it.

What improved:
The basic, all-negative, and single-value tests passed.

What still failed and why:
testEmptyArray threw ArrayIndexOutOfBoundsException because the method tried to read the first element of an empty array.

Commit message:
Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
For a nonempty array, the method returns its largest value. For an empty array, it returns Integer.MIN_VALUE.

What was fixed:
An early length check prevents an invalid index on an empty array. All four JUnit tests passed.

What you learned:
A prompt should specify both the intended operation and what to return for edge cases. The test suite verifies both.

Commit message:
Iteration 3: final version passing all tests

## Final Reflection

- The first prompt named the method but left its purpose open. The next prompt specified the maximum, and the final prompt defined the empty-array result.
- Testing showed why a single passing example was insufficient and exposed the need to check the array length before reading index zero.
- Git separated the three implementations so each diff could be compared with the test result for that step.
