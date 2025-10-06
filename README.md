# bowling-game1
Anyone can see your repo 
cd Desktop/bowling-game
git init
git commit -m "Initial commit: added BowlingGame code"
# test script (not full pytest, just a quick manual test)

game = BowlingGame()

# Roll a gutter game (all zeros)
for _ in range(20):
    game.roll(0)

print("Score for gutter game:", game.score())  # Expected: 0

# Roll a perfect game (12 strikes)
game = BowlingGame()
for _ in range(12):
    game.roll(10)

print("Score for perfect game:", game.score())  # Expected: 300

# Roll a spare then 3 pins
game = BowlingGame()
game.roll(5)
game.roll(5)  # spare
game.roll(3)
for _ in range(17):
    game.roll(0)

print("Score for spare + 3 pins:", game.score())  # Expected: 16 (10 + 3 + 3)

