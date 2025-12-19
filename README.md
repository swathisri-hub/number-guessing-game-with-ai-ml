import random

print("Welcome to AI + ML Number Guessing Game")

secret_number = random.randint(1, 100)

attempts = 0
max_attempts = 10
guesses = []

low = 1
high = 100

print("I have chosen a number between 1 and 100.")
print("Try to guess it!\n")

while attempts < max_attempts:
    try:
        guess = int(input("Enter your guess: "))
    except ValueError:
        print("Please enter numbers only!\n")
        continue

    attempts += 1
    guesses.append(guess)

    if guess == secret_number:
        print(f"Correct! You guessed it in {attempts} attempts.")
        break
    elif guess > secret_number:
        print("AI Hint: Too high")
        high = min(high, guess - 1)
    else:
        print("AI Hint: Too low")
        low = max(low, guess + 1)

    ml_prediction = sum(guesses) // len(guesses)

    if ml_prediction < low:
        ml_prediction = low
    elif ml_prediction > high:
        ml_prediction = high

    print(f"AI+ML Suggestion: Try near {ml_prediction}")
    print(f"Learned Range: {low} to {high}\n")

else:
    print("Game Over!")
    print("The secret number was:", secret_number)

