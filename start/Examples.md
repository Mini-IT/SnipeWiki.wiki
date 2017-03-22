# Examples

This is a list of projects available in the "examples/" directory with a short description of each one of them.

### Basic Game

This is an implementation of a generic game based on completing the single-player game levels used for performance testing. Players can buy items from the ingame shop and use them while playing the levels. Player profile is also implemented. The "test/" directory contains a script emulating the average player session (without the delays).

Location: **examples/basicGame/**

### First Steps

This is a project from the [[First Steps|FirstSteps]] article. Allows the client to start a battle with the monster and hit it using client requests until it dies. The monster hits back every time. Upon winning the battle, the player receives some money as a reward that is stored in his record in database. If the player loses, he receives less money. If the player disconnects during the battle, he loses automatically. Player life is restored to maximum on each battle start.

Location: **examples/firstSteps/**

### Stats Server

This is the example stats collection server. Stats collection is described in [[Stats|StatsLibrary]] article.

Location: **examples/stats/**

### Test Project

This is a project from the [[Server Modes of Operation|ModesServer]] article. Does not do anything useful apart from showing how to compile the same project in both normal and uniserver server modes.

Location: **examples/testProject/**

### Basic tic-tac-toe

This is a basic tic-tac-toe multiplayer game implementation with matchmaking done through the [[Basic matchmaking|MatchmakingPackage]] package. The implementation is limited to a single game server thread.

Location: **examples/tictactoe/**

### Advanced tic-tac-toe

This is an advanced tic-tac-toe multiplayer game implementation. Matchmaking is done through the [[Basic matchmaking|MatchmakingPackage]] package. Upon starting the game a game room (see the [[Room Manager|RoomPackage]] package article) is created. If the clients are on different game server threads, one of them will be migrated before the game starts by using the [[Client Migration|ClientMigration]].

Location: **examples/tictactoeRoom/**

