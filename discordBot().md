## **Introduction**
- **DOCS ARE WIP!!**

Almost all interaction is done via a `discordBot()` struct. Here is an example of a simple error logging bot that sends exceptions to a channel in a Discord sever:
```gml
errorLoggingBot = new discordBot(errorBotToken, errorbotApplicationId);

exception_unhandled_handler(function(_error){
	var _errorMessage = "";
	_errorMessage += "**Exception!**\r\n"
	_errorMessage += "Where\r\n"
	_errorMessage += "```\r\n" + _error.script + "\r\n```\r\n";
	_errorMessage += "Error\r\n"
	_errorMessage += "```\r\n" + _error.longMessage + "\r\n```\r\n";
	errorLoggingBot.messageSend(errorChannelId, _errorMessage);		
});
```
# **`discordBot(botToken, applicationId, [useGatewayEvents])`**
## **Parameters**
- **`botToken`**: The token of the Discord application you will be sending requests through. Find it [here](https://discord.com/developers/applications/)
- **`applicationId`**: The application id of the Discord application you will be sending requests through. Find it [here](https://discord.com/developers/applications/)
- **`[useGatewayEvents]`**: Whether or not this bot should connect to the [Discord gateway](https://discord.com/developers/docs/topics/gateway-events#gateway-events) and listen for events. This is the only way to handle [interactions](https://discord.com/developers/docs/interactions/receiving-and-responding#interactions) from Discord. For information on how to listen for events and respond to them, see: [Handling gateway events](https://github.com/chesrowe/GMDiscord/wiki/Handling-gateway-events)
## **Methods**
All methods include an optional callback parameter. This callback is executed in the HTTP async event once a response to your request is received. If there is a problem with your request, the callback will not be executed and Discord's error message will be outputed to the console.

### **`.messageSend(channelId, [content], [callback], [components], [embeds], [stickerIds], [files], [tts])`**

Sends a message to the given Discord channel. The message must include at least one of the following: message content, components, embeds, stickerIds, or files.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that the message is being sent to.
- **`content`** *(string, optional)*: The Message you want to send (Up to 2000 characters). Default: N/A.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.
- **`components`** *(array, optional)*: Array of message component structs to include with the message. Default: -1.
- **`embeds`** *(array, optional)*: Array of embed structs, up to 10 rich embeds (up to 6000 characters). Default: -1.
- **`stickerIds`** *(array, optional)*: Array of snowflakes, IDs of up to 3 stickers in the server to send in the message. Default: -1.
- **`files`** *(array, optional)*: Array of discordFile structs to send in the message. Default: -1.
- **`tts`** *(bool, optional)*: Whether the message content is text-to-speech. Default: false.

#### **Examples**
- **Basic message**
    ```gml
    //Sends "This is a test message" to the given channel
    testBot = new discordBot(testBotToken, testBotApplicationId);
    testBot.messageSend(testChannelId, "This is a test message");
    ```
- **Message with** [**components**](https://github.com/chesrowe/GMDiscord/wiki/Message-components)
    ```gml
    //Create the message components
    var _testButton = new discordMessageComponentButton("Test Button", "testButton", DISCORD_BUTTON_STYLE.primary);
    //Buttons must be contained in an 'actionRow'
    var _actionRow = new discordMessageComponentActionRow([_testButton]);

    myBot.messageSend("1100867908755783694", "This is a message with a button", -1, [_actionRow]);
    ```
    **Result:**

    ![result](https://i.imgur.com/dj2gtAU.png)

- **Message with embeds**
    ```gml

    ```
- **Message with attachments**
    ```gml

    ```

### **`.messageEdit(channelId, messageId, [content], [callback], [components], [embeds], [attachments], [files])`**

Edits a message in the given Discord channel. The edit must include at least one of the following: message content, components, embeds, attachments, or files.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel where the message is located.
- **`messageId`** *(string)*: The id of the message to be edited.
- **`content`** *(string, optional)*: The new message content (Up to 2000 characters). Default: N/A.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.
- **`components`** *(array, optional)*: Array of message component structs to include with the message. Default: -1.
- **`embeds`** *(array, optional)*: Array of embed structs, up to 10 rich embeds (up to 6000 characters). Default: -1.
- **`attachments`** *(array, optional)*: Array of existing attachment objects to keep. This is ONLY used when you are using your files in an embed!! Default: -1.
- **`files`** *(array, optional)*: Array of discordFile structs to send in the message. Default: -1.

### **`.messageDelete(channelId, messageId, [callback])`**

Deletes a message from the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that the message is being deleted from.
- **`messageId`** *(string)*: The id of the message to delete.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.
  
#### **Example**

```gml
// Define the ID of the channel and the message to delete
var _channelId = "1234567890";
var _messageId = "0987654321";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Message Deleted");
};

// Call the method
myBot.messageDelete(_channelId, _messageId, _callback);
```

### **`.messageDeleteBulk(channelId, messages, [callback])`**

Deletes multiple messages in a single request from the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that the messages are being deleted from.
- **`messages`** *(array)*: An array of message ids to delete.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel and the messages to delete
var _channelId = "1234567890";
var _messages = ["0987654321", "1122334455", "6677889900"];

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Messages deleted");
};

// Call the method
myBot.messageDeleteBulk(_channelId, _messages, _callback);
```

### **`.messageGet(channelId, messageId, [callback])`**

Retrieves a specific message in the given Discord channel.

#### Parameters

- **`channelId`** *(string)*: The id of the channel that the message is in.
- **`messageId`** *(string)*: The id of the message you want to get.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### Example

```gml
// Define the ID of the channel and the message to retrieve
var _channelId = "1234567890";
var _messageId = "0987654321";

// Define the callback function to handle the response
var _callback = function() {
    var _requestResponse = async_load[? "result"];
    show_debug_message(_requestResponse);
};

// Call the method
myBot.messageGet(_channelId, _messageId, _callback);
```

### **`.messageGetBulk(channelId, [limit], [callback])`**

Fetches multiple messages in the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel from which to fetch the messages.
- **`limit`**: The number of messages to fetch (between 1 and 100). Default: 50.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel and the number of messages to retrieve
var _channelId = "1234567890";
var _limit = 10;

// Define the callback function to handle the response
// This callback will output the last 10 messages from the given channel
var _callback = function() {
    var _requestResponse = async_load[? "result"]
    var _responseData = json_parse(_requestResponse);

    for (var i = 0; i < array_length(_responseData ); i++) {
        show_debug_message("Message: " + string(_responseData[i].content));
    }
};

// Call the method
myBot.messageGetBulk(_channelId, _limit, _callback);
```

### **`.messageGetPinned(channelId, [callback])`**

Retrieves all pinned messages in the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel from which the pinned messages are being retrieved.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel
var _channelId = "1234567890";

// Define the callback function to handle the response
// This callback will output all the pinned messages from the given channel
var _callback = function() {
    var _requestResponse = async_load[? "result"]
    var _responseData = json_parse(_requestResponse);

    for (var i = 0; i < array_length(_responseData ); i++) {
        show_debug_message("Pinned Message: " + string(_responseData[i].content));
    }
};

// Call the method
myBot.messageGetPinned(_channelId, _callback);
```

### **`.messagePin(channelId, messageId, [callback])`**

Pins a specific message in the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel where the message is located.
- **`messageId`** *(string)*: The id of the message to pin.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel and the message to pin
var _channelId = "1234567890";
var _messageId = "0987654321";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Message pinned.);
};

// Call the method
myBot.messagePin(_channelId, _messageId, _callback);
```
### **`.messageUnpin(channelId, messageId, [callback])`**

Unpins a specific message from the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that the message is being unpinned from.
- **`messageId`** *(string)*: The id of the message to unpin.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel and the message to unpin
var _channelId = "1234567890";
var _messageId = "0987654321";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Message unpinned");
};

// Call the method
myBot.messageUnpin(_channelId, _messageId, _callback);
```

### **`.messageCrosspost(channelId, messageId, [callback])`**

Crossposts a specific message from a News Channel to all following channels.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that the message is being crossposted from.
- **`messageId`** *(string)*: The id of the message to crosspost.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel and the message to crosspost
var _channelId = "1234567890";
var _messageId = "0987654321";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Messaged crossposted.");
};

// Call the method
myBot.messageCrosspost(_channelId, _messageId, _callback);
```
### `.messageReactionCreate(channelId, messageId, emoji, [callback])`

Adds a reaction to a specific message in the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that contains the message.
- **`messageId`** *(string)*: The id of the message to add the reaction to.
- **`emoji`**: The emoji to use for the reaction.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel, the message, and the emoji for the reaction
var _channelId = "1234567890";
var _messageId = "0987654321";
var _emoji = "😀";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Message reaction created.");
};

// Call the method
myBot.messageReactionCreate(_channelId, _messageId, _emoji, _callback);
```
### `.messageReactionDelete(channelId, messageId, emoji, [callback])`

Deletes a reaction from a specific message in the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that contains the message.
- **`messageId`** *(string)*: The id of the message to remove the reaction from.
- **`emoji`**: The emoji to remove.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel, the message, and the emoji for the reaction to remove
var _channelId = "1234567890";
var _messageId = "0987654321";
var _emoji = "😀";  

// Define the callback function to handle the response
// This callback will confirm that the reaction has been removed
var _callback = function() {
    show_debug_message("Reaction removed.");   
};

// Call the method
myBot.messageReactionDelete(_channelId, _messageId, _emoji, _callback);
```

### **`.messageReactionsDeleteAll(channelId, messageId, [callback])`**

Deletes all reactions from a specific message in the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel that contains the message.
- **`messageId`** *(string)*: The id of the message to remove all reactions from.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel and the message
var _channelId = "1234567890";
var _messageId = "0987654321";

// Define the callback function to handle the response
// This callback will confirm that all reactions have been removed
var _callback = function() {
    show_debug_message("All reactions removed.");  
};

// Call the method
myBot.messageReactionsDeleteAll(_channelId, _messageId, _callback);
```
### **`.userGet(userId, [callback])`**

Retrieves a user object for the specified user ID.

#### **Parameters**

- **`userId`** *(string)*: The id of the user you want to get.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the user
var _userId = "1234567890";

// Define the callback function to handle the response
// This callback will display the user's username and discriminator
var _callback = function() {
    var _requestResponse = async_load[? "result"]
    var _responseData = json_parse(_requestResponse);
    var _username = _responseData.username;
    var _discriminator = _responseData.discriminator;
    
    show_debug_message("User: " + _username + "#" + _discriminator);
};

// Call the method
myBot.userGet(_userId, _callback);
```
### **`.DMCreate(recipientId, [callback])`**

Opens a direct message channel with a specific user.

#### **Parameters**

- **`recipientId`** *(string)*: The id of the user to open a direct message with.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the user
var _recipientId = "1234567890";

// Define the callback function to handle the response
// This callback will display the id of the DM channel
var _callback = function() {
    var _requestResponse = async_load[? "result"]
    var _responseData = json_parse(_requestResponse);
    var _channelId = _responseData.id;
    
    show_debug_message("DM Channel ID: " + _channelId);
};

// Call the method
myBot.DMCreate(_recipientId, _callback);
```

### **`.channelCreate(guildId, channelData, [callback])`**

Creates a new guild channel.

#### **Parameters**

- **`guildId`** *(string)*: The id of the guild to create the channel in.
- **`channelData`** *(struct)*: The data for the new channel, a struct for now.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
var _guildId = "1090453953482866738";

var _channelData = {
    name: "my-new-channel",
    type: DISCORD_CHANNEL_TYPE.guildText, 
    topic: "A topic for the new channel",
};

// This callback will display the ID of the newly created channel
var _callback = function() {
    var _requestResponse = async_load[? "result"]
    var _responseData = json_parse(_requestResponse);
    var _channelId = _responseData.id;
    
    show_debug_message("New Channel ID: " + _channelId);	
};

// Call the method
myBot.channelCreate(_guildId, _channelData, _callback);
```

### **`.channelDelete(channelId, [callback])`**

Deletes a specific channel in the server.

#### **Parameters**

- **`channelId`** *(string)*: The id of the channel you want to delete.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel to delete
var _channelId = "1234567890";

// Define the callback function to handle the response
// This callback will confirm that the channel has been deleted
var _callback = function() {
    show_debug_message("Channel deleted successfully."); 
};

// Call the method
myBot.channelDelete(_channelId, _callback);
```

### **`.guildCommandCreate(guildId, command, [callback])`**

Registers a new command for a guild. Note that creating a command with the same name as an existing one will overwrite the old one.

#### **Parameters**

- **`guildId`** *(string)*: The id of the guild where the command will be registered.
- **`command`** *(struct.discordGuildCommand)*: [discordGuildCommand](https://github.com/chesrowe/GMDiscord/wiki/Commands) Struct containing the command's name, description, and options.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**
```gml

```

### **`.guildCommandEdit(guildId, commandId, commandData, [callback])`**

Edits an existing command for a guild.

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild where the command exists.
- **`commandId`** *(string)*: The ID of the command that will be edited.
- **`commandData`** *(struct.discordGuildCommand)*: A struct containing the command's new name, description, and options.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example** 
```gml

```

### **`.guildCommandDelete(guildId, commandId, [callback])`**

Deletes a command for a guild.

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild where the command will be deleted.
- **`commandId`** *(string)*: The ID of the command to delete.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example** 

```gml

```

### **`.guildCommandGet(guildId, commandId, [callback])`**

Retrieves a specific command for a guild. 

#### **Returns**
Returns an [application command object](https://discord.com/developers/docs/interactions/application-commands#application-command-object).

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild where the command will be retrieved from.
- **`commandId`** *(string)*: The ID of the command to be retrieved.
- **`callback`** *(function, optional)*: The function to execute when a response to the request is received.

#### **Example** 

```gml

```

### **`.guildMemberBan(guildId, userId, [deleteMessageDays], [reason], [callback])`**

Bans a guild member.

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild.
- **`userId`** *(string)*: The ID of the user to ban.
- **`deleteMessageDays`** *(real, optional)*: Number of days to delete messages for (0-7). Default: 0.
- **`reason`** *(string, optional)*: The reason for the ban. Default: "".
- **`callback`** *(function)*: The function to execute for the request's response.

#### **Example**

```gml
// Define the ID of the guild and the user to ban
var _guildId = "1234567890";
var _userId = "9876543210";

// Define the number of days to delete messages and the reason for the ban
var _deleteMessageDays = 7;
var _reason = "Violation of server rules";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Member banned successfully.");
};

// Call the method
myBot.guildMemberBan(_guildId, _userId, _deleteMessageDays, _reason, _callback);
```

### **`.guildMemberUnban(guildId, userId, [callback])`**

Unbans a guild member.

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild.
- **`userId`** *(string)*: The ID of the user to unban.
- **`callback`** *(function)*: The function to execute for the request's response.

#### **Example**

```gml
// Define the ID of the guild and the user to unban
var _guildId = "1234567890";
var _userId = "9876543210";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Member unbanned successfully.");
};

// Call the method
myBot.guildMemberUnban(_guildId, _userId, _callback);
```

### **`.guildMemberKick(guildId, userId, [reason], [callback])`**

Kicks a guild member.

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild.
- **`userId`** *(string)*: The ID of the user to kick.
- **`reason`** *(string, optional)*: The reason for the kick. Default: "".
- **`callback`** *(function)*: The function to execute for the request's response.

#### **Example**

```gml
// Define the ID of the guild and the user to kick
var _guildId = "1234567890";
var _userId = "9876543210";

// Define the reason for the kick
var _reason = "Violation of server rules";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Member kicked successfully.");
};

// Call the method
myBot.guildMemberKick(_guildId, _userId, _reason, _callback);
```

### **`.guildMembersGet(guildId, [callback])`**

Fetches the members of a server.

#### **Returns**
Returns an array of [guild member structs](https://discord.com/developers/docs/resources/guild#guild-member-object) that are members of the guild.

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild (server) from which to fetch the members.
- **`callback`** *(function, optional)*: The function to execute for the request's response.

#### **Example**

```gml
// Define the ID of the guild to fetch members from
var _guildId = "1234567890";

// Define the callback function to handle the response
// This will output all of the members of a guild(server)
var _callback = function() {
    var _requestResponse = async_load[? "result"]
    var _responseData = json_parse(_requestResponse);
    
    // Process the member data
    for (var i = 0; i < array_length(_responseData); i++) {
        var _member = _responseData[i];
        var _memberId = _member.user.id;
        var _memberName = _member.user.username;
        
        show_debug_message("Member ID: " + _memberId + ", Member Name: " + _memberName);
    }
};

// Call the method
myBot.guildMembersGet(_guildId, _callback);
```

### **`.guildChannelsGet(guildId, [callback])`**

Fetches the channels of a server.

### **Returns**
Returns an array of [guild channel structs](https://discord.com/developers/docs/resources/channel#channel-object). Does not include threads.

#### **Parameters**

- **`guildId`** *(string)*: The ID of the guild (server) from which to fetch the channels.
- **`callback`** *(function, optional)*: The function to execute for the request's response.

#### **Example**

```gml
// Define the ID of the guild to fetch channels from
var _guildId = "1234567890";

// Define the callback function to handle the response
var _callback = function() {
    var _requestResponse = async_load[? "result"]
    var _responseData = json_parse(_requestResponse);
    
    // Process the channel data
    for (var i = 0; i < array_length(_responseData); i++) {
        var _channel = _responseData[i];
        var _channelId = _channel.id;
        var _channelName = _channel.name;
        
        show_debug_message("Channel ID: " + _channelId + ", Channel Name: " + _channelName);
    }
};

// Call the method
myBot.guildChannelsGet(_guildId, _callback);
```

### **`.triggerTypingIndicator(channelId, [callback])`**

Triggers the typing indicator for the bot in the given Discord channel.

#### **Parameters**

- **`channelId`** *(string)*: The ID of the channel where the typing indicator will be shown.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the ID of the channel to show the typing indicator
var _channelId = "1234567890";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Typing indicator triggered.");
};

// Call the method
myBot.triggerTypingIndicator(_channelId, _callback);
```

### **`.interactionResponseSend(interactionId, interactionToken, callbackType, [content], [callback], [components], [embeds], [tts])`**

Sends a response to the given Discord interaction.

#### **Parameters**

- **`interactionId`** *(string)*: The ID of the interaction you are responding to.
- **`interactionToken`** *(string)*: The token of the interaction you are responding to.
- **`callbackType`** *(real)*: The type of callback. Use the enum DISCORD_INTERATION_CALLBACK_TYPE.
- **`content`** *(string, optional)*: The message you want to send (up to 2000 characters). Default: -1.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.
- **`components`** *(array, optional)*: Array of message component structs to include with the message. Default: -1.
- **`embeds`** *(array, optional)*: Array of embed structs, up to 10 rich embeds (up to 6000 characters). Default: -1.
- **`tts`** *(bool, optional)*: Whether or not the message content is text-to-speech. Default: false.

#### **Example**

```gml
// Define the ID and token of the interaction to respond to
var _interactionId = "1234567890";
var _interactionToken = "abcdefg1234567890";

// Define the callback type (e.g., DISCORD_INTERATION_CALLBACK_TYPE.ChannelMessageWithSource)
var _callbackType = DISCORD_INTERATION_CALLBACK_TYPE.ChannelMessageWithSource;

// Define the content of the response
var _content = "Hello, world!";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Response sent successfully.");
};

// Call the method
myBot.interactionResponseSend(_interactionId, _interactionToken, _callbackType, _content, _callback);
```

### **`.interactionResponseEdit(applicationId, interactionToken, [content], [callback], [components], [embeds], [attachments], [files])`**

Edits the initial response to an Interaction. Must include at least one of the following: message, components, embeds, attachments, or files.

#### **Parameters**

- **`applicationId`** *(string)*: The ID of the application.
- **`interactionToken`** *(string)*: The token for the Interaction.
- **`content`** *(string, optional)*: The new message content (up to 2000 characters).
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.
- **`components`** *(array, optional)*: Array of message component structs to include with the message. Default: -1.
- **`embeds`** *(array, optional)*: Array of embed structs, up to 10 rich embeds (up to 6000 characters). Default: -1.
- **`attachments`** *(array, optional)*: Array of existing attachment objects to keep. Default: -1.
- **`files`** *(array, optional)*: Array of discordFile structs to send.

#### **Example**

```gml
// Define the application ID and interaction token
var _applicationId = "1234567890";
var _interactionToken = "abcdefg1234567890";

// Define the new content of the response
var _content = "Updated message content";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Response edited successfully.");
};

// Call the method
myBot.interactionResponseEdit(_applicationId, _interactionToken, _content, _callback);
```

### **`.interactionResponseDelete(applicationId, interactionToken, [callback])`**

Deletes the initial response to an Interaction.

#### **Parameters**

- **`applicationId`** *(string)*: The ID of the application.
- **`interactionToken`** *(string)*: The token for the Interaction.
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.

#### **Example**

```gml
// Define the application ID and interaction token
var _applicationId = "1234567890";
var _interactionToken = "abcdefg1234567890";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Response deleted successfully.");
};

// Call the method
myBot.interactionResponseDelete(_applicationId, _interactionToken, _callback);
```

### **`.interactionResponseFollowUp(applicationId, interactionToken, content, [callback], [components], [embeds], [attachments], [files])`**

Sends a new follow-up message to an Interaction. Must include a message.

#### **Parameters**

- **`applicationId`** *(string)*: The ID of the application.
- **`interactionToken`** *(string)*: The token for the Interaction.
- **`content`** *(string)*: The new message content (up to 2000 characters).
- **`callback`** *(function, optional)*: The function to execute for the request's response. Default: -1.
- **`components`** *(array, optional)*: Array of message component structs to include with the message. Default: -1.
- **`embeds`** *(array, optional)*: Array of embed structs, up to 10 rich embeds (up to 6000 characters). Default: -1.
- **`attachments`** *(array, optional)*: Array of existing attachment objects to keep. Default: -1.
- **`files`** *(array, optional)*: Array of discordFile structs to send.

#### **Example**

```gml
// Define the application ID and interaction token
var _applicationId = "1234567890";
var _interactionToken = "abcdefg1234567890";

// Define the content of the follow-up message
var _content = "This is a follow-up message";

// Define the callback function to handle the response
var _callback = function() {
    show_debug_message("Follow-up message sent successfully.");
};

// Call the method
myBot.interactionResponseFollowUp(_applicationId, _interactionToken, _content, _callback);
```