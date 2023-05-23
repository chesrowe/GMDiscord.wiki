## `discordMessageComponent(type, [style], [label], [customId], [emoji], [url], [components], [options])`
Constructs a new Discord message component.

### Parameters
- `type`: {enum.DISCORD_COMPONENT_TYPE} The component type (ActionRow, Button, SelectMenu).
- {enum.DISCORD_BUTTON_STYLE} style - The button style (Primary, Secondary, Success, Danger, Link).
- {string} label - The visible text on the button.
- {string} customId - The custom identifier for the component.
- {struct.emoji} emoji - The emoji object with "name", "id", and "animated" properties.
- {string} url - The URL for the Link button style (Link).
- {Array} components Array of sub-components
- {Array} options - The options for the Select Menu component (array of discordMessageComponent structs with "label", "value", "description", "emoji", and "default" properties).

### Example

```gml

```