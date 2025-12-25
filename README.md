import random

secret_number = random.randint(1, 10)
attempts = 0
guess = None
max_attempts = 5

while secret_number != guess and attempts < max_attempts:
 try:
    guess = int(input("Guess a number: "))
    attempts += 1

    if guess == secret_number:
        print("You guessed the number!")
    elif guess < secret_number:
        print("Too low!")
    else:
        print("Too high!")

 except ValueError:
    print("invalid input!")

if guess != secret_number:
    print("You have reached the limit!")
