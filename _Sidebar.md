<details>
<summary>Home</summary>
</details>

<details>
<summary>discordBot()</summary>

- discordBot()
- Methods
  - messageSend()
  - messageEdit()
  - messageDelete()
  - messageDeleteBulk()
  - messageGet()
  - messageGetBulk()
  - messageGetPinned()
  - messagePin()
  - messageUnpin()
  - messageCrosspost()
  - messageReactionCreate()
  - messageReactionDelete()
  - messageReactionsDeleteAll()
  - userGet()
  - DMCreate()
  - channelCreate()
  - channelDelete()
  - guildCommandCreate()
</details>

<details>
<summary>Commands</summary>

- What are application commands?
- Constructors
  - .discordGuildCommand(name, description, type, options, defaultMemberPermissions, [dmPermission], [defaultPermission], [nsfw])
  - .discordCommandOption(type, name, description, required, [choices], [options], [channelTypes], [minValue], [maxValue], [minLength], [maxLength], [autocomplete])
</details>

<details>
<summary>Handling Gateway Events</summary>

- What are gateway events?
- How do they work in GMDiscord?
</details>

<details>
<summary>Message Components</summary>

- What are message components?
- Constructors
  - discordMessageComponentActionRow(components)
  - discordMessageComponentButton(customId, label, style, [emoji], [url], [disabled])
  - discordMessageComponentSelectMenu(type, customId, [options], [channelTypes], [placeholder], [minValues], [maxValues], [disabled])
  - discordMessageComponent(type, [style], [label], [customId], [emoji], [url], [components], [options])
</details>
