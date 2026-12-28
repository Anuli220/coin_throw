# import random

sides = ["heads", "tails"]
streak = 0
bestStreak = 0

print("Welcome to the coin toss game! You have to guess which side the coin will land on")
print("If you're wrong, you lose! Type [QUIT] to quit")

while True:
  guess = input("Which side will the coin land on?").lower()
  if guess == "quit":
    break
  
  
  if guess not in sides:
     print("error")
     continue
  
  result = random.choice(sides)
  
  if guess == result:
    streak += 1
    print("correct! Current streak:", streak)
    if streak > bestStreak:
      bestStreak = streak
  else:
    print("wrong! It was actually", result)
    streak = 0


print("Game Over")
  
