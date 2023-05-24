## `discordMessageComponentButton`

## `discordMessageComponentActionRow(components)`
Container for other components

## `discordMessageComponentSelectMenu`

## `discordMessageComponent(type, [style], [label], [customId], [emoji], [url], [components], [options])`
Constructs a new Discord message component. This constructor is all inclusive for every component type, but you probably want to use the individual constructors like `discordMessageComponentButton`

### Parameters
- `type{enum.DISCORD_COMPONENT_TYPE}`: The component type (actionRow, button, selectMenu, etc). 
- `style{enum.DISCORD_BUTTON_STYLE}`: The button style (Primary, Secondary, Success, Danger, Link).
- `label{string}`: The visible text on the button.
- `customId{string}`: The custom identifier for the component.
- `emoji{struct.emoji}`: The emoji object with "name", "id", and "animated" properties.
- `url{string}`: The URL for the Link button style (Link).
- `components{Array}`:  Array of subcomponents
- `options{Array}`: The options for the Select Menu component (array of discordMessageComponentOption structs with "label", "value", "description", "emoji", and "default" properties).

### Example

```gml
var _testButton = new discordMessageComponent(DISCORD_COMPONENT_TYPE.button, DISCORD_BUTTON_STYLE.primary, "Generate More", -1, "testButton");
var _actionRow = new discordMessageComponent(DISCORD_COMPONENT_TYPE.actionRow, -1, "", -1, "actionRow", "", [_testButton]);
```