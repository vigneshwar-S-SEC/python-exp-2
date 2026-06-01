# MODULE-2

---

# EXP NO:1 PYTHON PROGRAM TO CALCULATE THE FACTORIAL OF A NUMBER

## AIM:
To write a Python program that calculates the factorial of a given number using a while loop.

## Algorithm:
1. Start.
2. Read an integer from the user and store it in the variable `num`.
3. Initialize `fact` to 1 and `count` to 1.
4. Check if `num` is less than 0. If true, print that the factorial does not exist for negative numbers.
5. If `num` is exactly 0, print that the factorial is 1.
6. If `num` is greater than 0, use a while loop that runs as long as `count` is less than or equal to `num`.
7. Inside the loop, multiply `fact` by `count` and update `fact`.
8. Increment `count` by 1.
9. Once the loop finishes, print the calculated factorial.
10. Stop.

## PROGRAM:

```python
num = int(input())
fact = 1
count = 1
if num < 0:
    print("Factorial of a negative number {} does not exist".format(num))
elif num == 0:
    print("Factorial is 1")
else:                                                                                                                                                                                                                                                                                                                                                                                                                               
    while count <= num:
        fact = fact * count
        count = count + 1
    print("Factorial of the given number {} is {}".format(num, fact))
```

## Output:

<img width="912" height="207" alt="image" src="https://github.com/user-attachments/assets/93e9c534-0fe1-4d54-b574-32ebeffa6718" />


## RESULT:
Thus, the Python program to calculate the factorial of a number using a while loop was executed and verified successfully.

---


---

# EXP NO:2 PYTHON PROGRAM TO CHECK FOR A STRONG NUMBER

## AIM:
To write a Python program that determines whether a given number is a strong number using functions and loops.

## Algorithm:
1. Start.
2. Define a function `factorial` that takes a digit and calculates its factorial.
3. Define a function `check_strong` that takes a number to evaluate.
4. Inside `check_strong`, initialize a sum variable to 0 and store the original number in a temporary variable.
5. Use a while loop to iterate through each digit of the temporary variable.
6. Extract the last digit, calculate its factorial using the `factorial` function, and add it to the sum.
7. Remove the last digit from the temporary variable.
8. Once the loop ends, compare the total sum to the original number. If they match, print "The number is a strong number". Otherwise, print "The number is not a strong number".
9. Read an integer input from the user and pass it to the `check_strong` function.
10. Stop.

## PROGRAM:

```python
def factorial(digit):
    fact = 1
    for step in range(1, digit + 1):
        fact *= step
    return fact

def check_strong(number):
    total_sum = 0
    temp = number
    while temp != 0:
        total_sum += factorial(temp % 10)
        temp //= 10
    if number == total_sum:
        print("The number is a strong number")
    else:
        print("The number is not a strong number")

number = int(input())
check_strong(number)
```

## Output:

<img width="888" height="268" alt="image" src="https://github.com/user-attachments/assets/8b0bf445-274b-49fe-a05d-f37ef811f345" />


## RESULT:
Thus, the Python program to check if a number is a strong number was executed and verified successfully.

---


---

# EXP NO:3 PYTHON PROGRAM TO FIND UNIQUE ELEMENTS IN A LIST

## AIM:
To write a Python function that takes a list as input and returns a new list containing only the unique elements.

## Algorithm:
1. Start.
2. Define a function `unique_list` that accepts `input_list` as a parameter.
3. Initialize an empty list named `result_list` to store the unique values.
4. Iterate through each `item` in the `input_list` using a for loop.
5. Inside the loop, check if the current `item` is not already present in `result_list`.
6. If the `item` is not present, append it to `result_list`.
7. Once the loop is complete, return the `result_list`.
8. Stop.

## PROGRAM:

```python
def unique_list(input_list):
    result_list=[]
    for item in (input_list):
        if (item not in result_list):
            result_list.append(item)
    return(result_list)
```

## Output:

<img width="911" height="185" alt="image" src="https://github.com/user-attachments/assets/40b8c103-4516-4ce3-94f8-6f01981c48e5" />


## RESULT:
Thus, the Python program to find and return unique elements from a list was executed and verified successfully.

---

---

# EXP NO:4 PYTHON PROGRAM TO CALCULATE FACTORIAL USING FOR LOOP

## AIM:
To write a Python program that calculates the factorial of a given number using a function and a for loop.

## Algorithm:
1. Start.
2. Define a function `factorial` that accepts a parameter `num`.
3. Initialize a variable `fact` to 1.
4. Use a for loop to iterate a variable `step` from 1 up to `num`.
5. In each iteration, multiply `fact` by `step` and update `fact`.
6. Print the calculated factorial value.
7. Read an integer from the user and store it in the variable `num`.
8. Call the `factorial` function with `num` as the argument.
9. Stop.

## PROGRAM:

```python
def factorial(num):
    fact = 1
    for step in range(1, num + 1):
        fact *= step
    print("Factorial is", fact)

num = int(input())
factorial(num)
```

## Output:

<img width="519" height="214" alt="image" src="https://github.com/user-attachments/assets/339d26bb-5d3d-4332-a560-e69ce526c1f5" />


## RESULT:
Thus, the Python program to calculate the factorial of a number using a for loop was executed and verified successfully.

---

---

# EXP NO:5 PYTHON PROGRAM TO PRINT FLOYD'S TRIANGLE PATTERN

## AIM:
To write a Python program that generates and prints a right-angled triangle pattern of consecutive numbers (Floyd's Triangle) based on the number of rows provided by the user.

## Algorithm:
1. Start.
2. Read an integer from the user representing the number of rows and store it in the variable `rows`.
3. Initialize a variable `val` to 1, which will keep track of the numbers to be printed.
4. Use an outer for loop to iterate `row` from 0 to `rows - 1`.
5. Inside the outer loop, use an inner for loop to iterate `col` from 0 to `row`.
6. Within the inner loop, print the current `val` followed by a space, and then increment `val` by 1.
7. After the inner loop completes for a given row, print a newline character to move the output to the next line.
8. Stop.

## PROGRAM:

```python
rows = int(input())
val = 1
for row in range(rows):
    for col in range(row + 1):
        print(val, end=" ")
        val += 1
    print("\n", end="")
```

## Output:

<img width="611" height="541" alt="image" src="https://github.com/user-attachments/assets/7e4ccd00-cbc9-4228-945b-2c7c2e08ad24" />


## RESULT:
Thus, the Python program to print a number pattern (Floyd's Triangle) was executed and verified successfully.

---
