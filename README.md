import sys
import random

score = 0
print(f"\nChoose a table between 1 and 100\n")
table = int(input())
if table >= 101:
    print(f"\nSorry that's not an option\n")
    sys.exit(0)

Questions = 10
for i in range(Questions):
    number = random.randint(1, 10)
    right_answer = number * table
    answer = int(input(f"What is {table} x {number}?"))

    if answer == right_answer:
        print("Right answer!\n")
        score += 1
else:
    print("Wrong answer!\n")
    score += 0
if score > 5:
    print(f"Good job! Your score is {score}!")
else:
    print(f"Ouch, you need some more training. Your score is {score}.")
