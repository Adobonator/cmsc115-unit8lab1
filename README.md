# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Ernesto Rivera Betancourt

## GitHub Repository URL
https://github.com/Adobonator/cmsc115-unit8lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?
- This commit included all the initials files of BuggyProgram with no changes to them.
## What was the purpose of this commit?
- The purpose of this commit was to establish a baseline of the project BuggyProgam.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- The tests in Task1Test that were failing were testEdges() and testGrades(). 

## What was the issue in the code?
- The issue for testEdges() was that it was expecting "Meets" but the actual output was "Does not meet". The method testGrades() was also expecting "Exceeds" but the actual output was "Meets"

## What change did you make to fix it?
- To fix testEdges I changed the > operator on the conditionals to >=. 
And to fix testGrades I changed the first return values to "Exceeds" and the second return value to "Meets".

## How did the tests help guide your fix?
- The tests helped identify the issues by knowing what the Task1Test expected versus the actual output. It was easy to then go the BuggyProgram and follow along the getGrades() method and see where the problem was occurring.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- The tests in Task2Test that were failing were testEmpty(), testOddNumbers() and testSumEvenNumbers(). 
After fixing the array out of bounds error, I then got, expected 0 with actual output of 1 for testEmpty(); expected 0 with actual output of 1 for testOddNumbers(); expected 12 with actual output of 13 for testSumEvenNumbers().  

## What was the issue in the code?
- There was an index out of bounds for all the methods in Task2Test and a wrong value assigned to variable 'sum'.

## What change did you make to fix it?
- On BuggyProgram, I first fixed the for loop conditional operator from '<=' to '<' to fix the array out of bound error. I then changed the initial value of 'int sum' to 0 to fix the rests of the tests in Task2Test.

## How did the tests help guide your fix?
- The test helped identify that if there was an array out of bounds issue to first look in the for loop. After that, the first thing that stood out was the testEmpty() method in Task2Test. Because it was expecting 0 and the 'int sum' variable was initialized with 1, the return value was 1 instead of 0.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- The test in Task3Test that was failing was testSumRangeReverseOrder().

## What was the issue in the code?
- The test was expecting a value of 15 but the actual output was 0. The problem is when the start and end variables values are reversed, meaning start is bigger than end.

## What change did you make to fix it?
- To fix it, I used the Math.min and Math.max methods to assign the highest and lowest values to new variables named 'int high' and 'int low'. I then modified the loop to use high and low variables instead of start and end.

## How did the tests help guide your fix?
- The test helped me identify that the problem lied on the for loop. Because of the values that were passed to sumRange, I could identify that the loop would not run due to the conditional not being met.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- The easies task to fix was Task1Test because it pointed out the strings that were reversed on the BuggyProgram.

## Which task was the most difficult? Why?
- The most difficult task was Task3Test, I knew the problem was the loop conditional was not being met, but it was trying to figure out a way to determine which value out of the 'start' and 'end' variable was the smallest or biggest. 

## How did Git help you track your progress through the debugging process?
- Personally I did not find it helped me through the debugging process per se because each task was its on individual method that did not affect the others. But I can see the usefulness if one method works fine on its own but down the code something else may prevent it from working. If I were not to remember what changes were previously made, Git would definetly halp track the debugging progress.

## Why is it important to make small, frequent commits when debugging code?
- It's important to make small, frequent commits because if you were to try and fix all the problems out once and then commit it, it would be harder to debug down the line or if you wanted to reverse the changes, you would be reversing the entire code.

## What did you learn about using JUnit tests to guide debugging?
- They are essential for breaking down individually each part/section of a code to test/debug. 

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- I completed all the Tasks#Test and made the appropriate fixes for BuggyProgram while also updating the README.md for documenting each problem and how it was resolved. Each task were individually committed to keep everything organize and track each change made to BuggyProgram. I have also completed the overall reflection.

## Why is it useful to document your work after completing a programming task?
- Documenting the work after completing It's important for reminding yourself of what was done or if you ever need to go back for further fixes, you can see what you did previously and not waste time double tapping a completed section of the work. It is also a good way for other people that are collaborating on the same work to verify what was done and pick up where the previous worker left at.
