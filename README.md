# Reflection - AI Number Program Lab

## Student Name
Brennan Gonnermann

## GitHub Repository Link
Pending publication.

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
-

What was fixed:
-

What you learned:
-

Commit message:
-

## Final Reflection

- How did AI responses change across prompts?
- How did testing affect your changes?
- What did version control help you understand?
