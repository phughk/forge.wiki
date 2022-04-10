AI is best with Aggro and midrange decks

Poor to Ok in control decks

And pretty bad for most combo decks

# AI matches from command line

Syntax: forge.exe sim -d <deck1[.dck]> ... <deckX[.dck]> -n [N] -f [F]
- sim - stands for simulation mode
- deck1 (or deck2,...,X) - constructed deck name or filename (has to be quoted when contains multiple words)
- deck is treated as file if it ends with a dot followed by three numbers or letters
- N - number of games, defaults to 1
- F - format of games, defaults to constructed

Basically, what you do is open up a cmd window in the folder where you have Forge. And run it like this:

.\forge.exe sim -d deck1 deck2 -n 3

It's not really setup to work in "first to X wins" matches right now, although since the AI doesn't sideboard running 3 games should give you what you're looking for. Additionally, it'll run in the background (not print to the command line) and outputs to the standard forge.log as it plays. It's fairly rudimentary, but each game ends with an announcement of the winner, and the current status of the match.
