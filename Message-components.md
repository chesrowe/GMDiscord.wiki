## **What are message components?**
---
> Message components are a framework for adding interactive elements to the messages your app or bot sends. They're accessible, customizable, and easy to use.
> Components are a new field on the [message object](https://discord.com/developers/docs/resources/channel#message-object), so you can use them whether you're sending messages or responding to a slash command or other interaction.
> The top-level components field is an array of Action Row components.

## **Constructors**
---
### **`discordMessageComponentActionRow(components)`**
[Action rows](https://discord.com/developers/docs/interactions/message-components#action-rows) are containers for other components.
- You can have up to 5 Action Rows per message
- An Action Row cannot contain another Action Row

#### **Parameters**
- **`components`** *(array)*: An array of message components 

#### 
```gml

```

### **`discordMessageComponentButton(customId, label, style, [emoji], [url], [disabled])`**
> Buttons are interactive components that render in messages. They can be clicked by users, and send an interaction to your app when clicked.
>- Buttons must be sent inside an Action Row
>- An Action Row can contain up to 5 buttons
>- An Action Row containing buttons cannot also contain any select menu components

Official docs for buttons [here](https://discord.com/developers/docs/interactions/message-components#buttons).

#### **Buttons styles**
There are 5 different styles of buttons. Use the `DISCORD_BUTTON_STYLE` enum when inputing a style

![Buttons](https://discord.com/assets/7bb017ce52cfd6575e21c058feb3883b.png)

#### **Parameters**

#### **Example**
```gml
//Create the message components
var _testButton = new discordMessageComponentButton("Test Button", "testButton", DISCORD_BUTTON_STYLE.primary);
//Buttons must be contained in an 'actionRow'
var _actionRow = new discordMessageComponentActionRow([_testButton]);

myBot.messageSend("1100867908755783694", "This is a message with a button", -1, [_actionRow]);
```
Result:

![result](https://i.imgur.com/dj2gtAU.png)

### **`discordMessageComponentSelectMenu(type, customId, [options], [channelTypes], [placeholder], [minValues], [maxValues], [disabled])`**
#### **Parameters**

#### **Example**
```gml
var _option1 = new discordMessageComponentSelectOption("Option1", "test", "testing");
var _option2 = new discordMessageComponentSelectOption("Option2", "test2", "testing2");
var _selectMenu = new discordMessageComponentSelectMenu(DISCORD_COMPONENT_TYPE.stringSelect, "testselect", [_option1, _option2], -1, "Selecting", 1, 2);
var _actionRow = new discordMessageComponentActionRow([_selectMenu]);

myBot.messageSend(global.config.errorChannelId, "Select one", -1, [_actionRow]);
```
![result](https://i.imgur.com/Dfs2WoD.png)

### **`discordMessageComponent(type, [style], [label], [customId], [emoji], [url], [components], [options])`**
Constructs a new Discord message component. This constructor is all inclusive for every component type, but you probably want to use the individual constructors like [`discordMessageComponentButton`](# discordmessagecomponentbutton)

#### **Parameters**
- **`type`** *(enum.DISCORD_COMPONENT_TYPE)*: The component type (actionRow, button, selectMenu, etc). 
- **`style`** *(enum.DISCORD_BUTTON_STYLE)*: The button style (Primary, Secondary, Success, Danger, Link).
- `label{string}`: The visible text on the button.
- `customId{string}`: The custom identifier for the component.
- `emoji{struct.emoji}`: The emoji object with "name", "id", and "animated" properties.
- `url{string}`: The URL for the Link button style (Link).
- `components{Array}`:  Array of subcomponents
- `options{Array}`: The options for the Select Menu component (array of discordMessageComponentOption structs with "label", "value", "description", "emoji", and "default" properties).

#### **Example**

```gml
var _testButton = new discordMessageComponent(DISCORD_COMPONENT_TYPE.button, DISCORD_BUTTON_STYLE.primary, "Generate More", -1, "testButton");
var _actionRow = new discordMessageComponent(DISCORD_COMPONENT_TYPE.actionRow, -1, "", -1, "actionRow", "", [_testButton]);
```