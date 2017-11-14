# Documentation Overview

This article describes what the Snipe server documentation has to offer:

Getting started

This section contains the articles describing the Snipe server platform and basic steps needed to get it running and operational. It also contains the tutorial to make a bare-bones game project.

  * [[Snipe Platform|SnipePlatform]] - Platform description.
  * [[Server Installation|InstallationServer]] - Describes how to install, compile and run the server.
  * [[Editor Installation|InstallationEditor]] - Shows how to compile and run the editor.
  * [[First Steps|FirstSteps]] - Describes how to create the base server classes and modules, how to compile the servers, what to expect when running them and how to test the code.
  * [[User Registration and Login|RegistrationAndLogin]] - Simplified description of user registration and login.
  * [[Examples|Examples]] - List of available example projects.

Server

This section contains articles that describe low-level Snipe server mechanisms and APIs in depth.

  * [[Server Structure|Structure]] - Describes the logical structure of Snipe server.
  * [[Server Modes of Operation|ModesServer]] - Shows how to use different modes of operation.
  * [[Сonfiguration|ConfigurationServer]] - Describes server configuration files.
  * [[Data Blocks|DataBlocks]] - Shows how to work with server data blocks.
  * [[Cache Server Modules|CacheServerModules]] - Describes the cache server modules functionality, how to make a module, what it can do and how to call its methods from slave servers.
  * [[Slave Server Modules|SlaveServerModules]] - Describes the slave server modules, how to make a module and what it can do.
  * [[Notifications|NotificationsServer]] - Describes the various server notification mechanisms.
  * [[Module Subscriptions|SubscriptionsServer]] - Describes the module subscriptions mechanism.
  * [[Method Subscriptions|MethodSubscriptionsServer]] - Describes the method subscriptions mechanism.
  * [[Stopping the Server|StoppingServer]] - Shows how to properly stop the server.
  * [[Logging|Logging]] - Describes the logging mechanisms.
  * [[Debug Compilation Flags|DebugCompilationFlags]] - Describes the available debug compilation flags.
  * [[Client Migration|ClientMigration]] - Explains how to migrate the clients between different game server threads.

Client

This section contains tutorials to write basic client applications for connecting to the Snipe server.

  * [Unity3D](https://github.com/Mini-IT/SnipeClient/wiki/Basic-client-application:-Unity) - Unity3D client application.
  * [Flash (ActionScript 3)](https://github.com/Mini-IT/SnipeClient/wiki/Basic-client-application:-Flash-(ActionScript-3)) - Flash (ActionScript 3) client application.

Library

This section describes useful APIs and mechanisms that provide additional Snipe server functionality.

  * [[Asynchronous Database Manager|AsyncDatabaseManager]] - Cache server asynchronous database connection manager.
  * [[Asynchronous Worker|AsyncWorker]] - Cache server asynchronous worker thread manager.
  * [[Autosave Manager|Autosave]] - Cache server data autosaving.
  * [[FODS Parser|FODSParser]] - .FODS OpenOffice format parser.
  * [[Generic Containers|Containers]] - Generic map and list classes based on data blocks.
  * [[Logger|Logger]] - Logging facility.
  * [[Macros|Macros]] - Useful macros.
  * [[Real-time Stats|RealtimeStats]] - Real-time statistics.
  * [[Server List|ServerListLibrary]] - Automatic server list.
  * [[Server-side Scripts|ScriptBase]] - Server-side scripts base class.
  * [[Stats|StatsLibrary]] - Describes the statistics gathering tool and access to the statistics in the editor.
  * [[Temp Directory|TempLibrary]] - API to work with the temp directory.
  * [[Timers|Timers]] - Various timers for running tasks on cache or slave servers.
  * [[Thread Names|Threadname]] - Library for naming threads.
  * [[Worker|WorkerLibrary]] - Slave server asynchronous worker.

Tools

This section contains the articles describing the tools that are supplied in the Snipe server package.

  * [[Performance and Stress Testing|PerfTest]] - Describes the Snipe server performance testing tool.
  * [[Script-based Testing|ScriptTest]] - Describes the tool used for script-based server functionality testing and the used script language.

Modules

This section has articles about all core Snipe server modules describing their APIs and functionality.

  * [[Calendar Events|CalendarEventsModule]] - Describes the calendar events module.
  * [[Game Variables|GameVariablesModule]] - Describes the game variables module.
  * [[Items and Bundles|ItemsBundlesModule]] - Describes the ingame items and item bundles modules.
  * [[Localization Support|LocalizationModule]] - Describes the localization support.
  * [[Quests|QuestsModule]] - Describes the game quests and quest chains.
  * [[Shop|ShopModule]] - Describes the ingame shop support.
  * [[Static Tables|TableModule]] - Describes the support for editing and loading static database tables.
  * [[Users|UsersModule]] - Describes the users-related functions and classes.

Packages

This section has links to the descriptions of the additional packages that come bundled witn Snipe server.

  * [[Basic matchmaking|MatchmakingPackage]] - Implements 1v1 server-side user matchmaking.
  * [[Extended matchmaking|MatchmakingExtPackage]] - Customizable server-side user matchmaking that supports any number of users matched.
  * [[Kongregate|KongregatePackage]] - Allows server to login the client into Kongregate SNS.
  * [[Leaderboads|LeaderboardPackage]] - Manages the real-time leaderboads.
  * [[Room Manager|RoomPackage]] - Adds client rooms and API for creating and managing them.
  * [[Test Messages|TestPackage]] - Defines various test messages.
  * [[User Session Length|UserSessionLength]] - Allows the collection and display of average user session length stats.

Editor

This section has everything you need to know about the web editor, from basic configuration to extension APIs to server profiling support.

  * [[Configuration|ConfigurationEditor]] - Describes the editor configuration variables.
  * [[User Authentication|AuthenticationEditor]] - Describes the editor authentication mechanism.
  * [[Modules|ModulesEditor]] - Describes the editor modules, what they can do, and how they can extend functionality provided by the core modules.
  * [[Page Blocks|PageBlocksEditor]] - Describes how the editor draws the page and how do editor modules define that.
  * [[Main Page|MainPageEditor]] - Shows the main editor page API and describes how to add content to it.
  * [[Notifications|NotificationsEditor]] - Describes the editor to server notification and request mechanism.
  * [[Subscriptions|SubscriptionsEditor]] - Shows how the editor modules can subscribe to events produced by the core modules.
  * [[Localization|LocalizationEditor]] - Shows the editor localization mechanism.
  * [[Profiler|ProfilerEditor]] - Describes the internal server profiler and what information it can provide.
  * [[Troubleshooting|TroubleshootingEditor]] - Describes the common problems that can happen with the editor.

Miscellaneous

  * [[Budget Examples|BudgetExamplesMisc]] - Budget examples.
  * [[Player Actions|PlayerActionsKit]] - Describes the player actions functionality.