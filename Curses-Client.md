# Curses Client
## Running the Client
The Curses client is a frontend for the game designed using the [Curses library](https://docs.python.org/3/howto/curses.html). Curses allows for a GUI-like experience to be overlaid over any terminal emulator.

When the repository is built, the curses-client.py script is copied into build/bin/curses-client.py. That can be called as a normal executable file:
```
$ build/bin/curses-client.py
```
You will prompted for a username and unique player id number (UPID). These can be decided arbitrarily if you've never played the game before. After your first game, you should recall the username/UPID pair so that your win/loss stats will be represented accurately.

If the UPID you choose initially is already taken, no further action is required on your part. The server will assign you an unused PID, which the client will inform you of both in the main interface and in the win/loss message at the end of the game.

## Main Screen
Once the game launches, the top right side of the screen should display "The game will begin shortly..."

If the game has already connected to a full client pair, that section will display the username, UPID, and win/loss/tie statistics for the currently logged-in player. The window to the extreme left is the move input panel. The window in the center is the chat system, which spans the entire system through which any client connected to the server is able to communicate with all of the other clients connected to the server. The window to the right-hand side of the interface simply displays the game board. This will update with every move sent or received.

### Commands
When the game begins, the player is unable to interact with the interface unless it is their turn. When it is their turn, the chat will inform them of that and unlock the game for them. They then have the option of three main commands - Move, Chat, or Quit. Each of these is mapped to a key that switches the client to that input mode. 'q' ends the game completely, 'm' puts the client in the correct mode to send a move to the server, and 'c' sets the client up to send chat messages to the chat server.
