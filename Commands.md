## What are application commands?
> Application commands are native ways to interact with apps in the Discord client. There are 3 types of commands accessible in different interfaces: the chat input, a message's context menu (top-right menu or right-clicking in a message), and a user's context menu (right-clicking on a user).

Read the offical docs about application commands [here](https://discord.com/developers/docs/interactions/application-commands).

## **`.discordGuildCommand(name, description, type, options, defaultMemberPermissions, [dmPermission], [defaultPermission], [nsfw])`**

Constructs a new guildCommand object.

### Parameters

- **`name`** *(string)*: The name of the command.
- **`description`** *(string)*: The description of the command.
- **`type`** *(real.DISCORD_COMMAND_TYPE)*: The type of the command.
- **`options`** *(Array)*: The options for the command.
- **`defaultMemberPermissions`** (string): The default member permissions for the command. Use DISCORD_PERMISSIONS enum. 
- **`dmPermission`** (bool, optional): Whether the command is available in DMs. Default: false.
- **`defaultPermission`** (bool, optional): Whether the command is enabled by default. Default: true.
- **`nsfw`** (bool, optional): Whether the command is age-restricted. Default: false.
```


    chatInput = 1, //Slash commands; a text-based command that shows up when a user types /
    user,          //A UI-based command that shows up when you right click or tap on a user
    message        //A UI-based command that shows up when you right click or tap on a message