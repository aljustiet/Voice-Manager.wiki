## That's what open source is for, babey!

This guide assumes that you know the basics of hosting a bot and know what a token is.

## 1. Download and unpack latest release
Look here - https://github.com/BestMordaEver/Voice-Manager/releases

## 2. Take a look at config.lua file, edit it as you think fit.
* owners - user IDs, that have admin control over the bot. Allows the use of `/shutdown` and `/exec`. Add user by their ID like this - `["188731184501620736"] = true,`
* guildFeed - text channel, that bot will message every time it's invited to a server
* wakeUpFeed - text channel, that bot will message every time it's started up
* statsFeed - text channel, that bot will message every day with current bot stats
* stderr - text channel, that bot will message with errors it gets. If something goes wrong - I most likely won't be able to help without those messages
* heartbeat - an automatic shutdown whenever bot becomes unresponsive. If set to true, bot will attempt to edit a message every minute and will shutdown if it fails five times in a row. If no, will ignore next two settings.
* heartbeatChannel - text channel that contains the heartbeat message from the bot
* heartbeatMessage - any message, previously sent by the bot. Can be sent via `/exec client:getChannel("HEARTBEAT CHANNEL ID"):send("blabla")` after slash commands are set up
* dailyreboot - whether the bot will automatically shutdown after 24 hours. Only happens if there are no active users

## 3. Add your token
Token is stored in token.lua.

## 4. Initialize slash commands
In initSlash.lua, substitute id and guild with your appropriate values. If you want to customize where and how slash commands can be used, scroll to the very end and delete or paste lines of code as needed:

```lua
coroutine.wrap(function ()
	print(CommandManager.overwriteGlobalCommands(commandsStructure))
--1 ^ this will enable all normal commands on all servers that host your bot
	print(CommandManager.overwriteGuildCommands(guild, commandsStructure))
--2 ^ this will enable all normal commands on the server, id of which you pasted above
	for _,command in ipairs(debugCommands) do print(CommandManager.createGuildCommand(guild, command)) end
--3 ^ this will enable `/exec` and `/shutdown` on the server, id of which you pasted above
	for _,command in ipairs(CommandManager.getGuildCommands(guild)) do print(CommandManager.deleteGlobalCommand(command.id)) end
--4 ^ this will remove all slash commands for the bot on all servers that host it
	for _,command in ipairs(CommandManager.getGuildCommands(guild)) do print(CommandManager.deleteGuildCommand(guild, command.id)) end
--5 ^ this will remove slash commands (including `/exec` and `/shutdown`) for the bot on the server, id of which you pasted above
--  ^ this only affects commands created via 2 and 3
end)()
```

Save the file and run the script
On Windows: 
`cd /d c:\path\to\project\VoiceManager
..\luvit.exe initSlash.lua`

On Linux:
`cd /path/to/project/VoiceManager
../luvit initSlash.lua`

## 5. Run bot.lua via luvit
On Windows: 
`cd /d c:\path\to\project\VoiceManager
..\luvit.exe bot.lua`

On Linux:
`cd /path/to/project/
curl -L https://github.com/luvit/lit/raw/master/get-lit.sh | sh
cd VoiceManager
../luvit bot.lua`