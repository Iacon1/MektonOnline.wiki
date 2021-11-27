This page specifies the usage of commands as defined by different areas of the code.

# As defined in [GameServer.runCommand](https://github.com/Iacon1/MektonOnline/blob/main/src/GameEngine/Server/GameServer.java)
Commands are case-insensitive.
## [command \#1]**;** [command \#2]
This denotes multiple commands are to be executed simultaneously.
# As defined in [Account.runCommand](https://github.com/Iacon1/MektonOnline/blob/main/src/GameEngine/Server/Account.java)
## **@x** [command]
This denotes that the command should be forwarded to a specific entity, with id _x_.
Note that this only works for values of _x_ corresponding to GUI elements owned by the running account or to the account's possessee.

# As defined in [BaseModule's ParsingCommand](https://github.com/Iacon1/MektonOnline/blob/main/src/Modules/BaseModule/Commands/ParsingCommand.java)
## [command] **-x** y
This denotes that the command should run with parameter _x_ set to value _y_.
## [command] **-x**
This denotes that the command should run with flag _x_ enabled.