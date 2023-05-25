[**Home**](https://github.com/chesrowe/GMDiscord/wiki)

<details>
<summary><a href="https://github.com/chesrowe/GMDiscord/wiki/discordBot()">discordBot()</a></summary>

- Methods
  - [`.messageSend()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagesendchannelid-content-callback-components-embeds-stickerids-files-tts)
  - [`.messageEdit()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messageeditchannelid-messageid-content-callback-components-embeds-files)
  - [`.messageDelete()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagedeletechannelid-messageid-callback)
  - [`.messageDeleteBulk()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagedeletebulkchannelid-messageids-callback)
  - [`.messageGet()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagegetchannelid-messageid-callback)
  - [`.messageGetBulk()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagegetbulkchannelid-messageids-callback)
  - [`.messageGetPinned()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagegetpinnedchannelid-callback)
  - [`.messagePin()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagepinchannelid-messageid-callback)
  - [`.messageUnpin()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messageunpinchannelid-messageid-callback)
  - [`.messageCrosspost()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagecrosspostchannelid-messageid-callback)
  - [`.messageReactionCreate()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagereactioncreatechannelid-messageid-emoji-callback)
  - [`.messageReactionDelete()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagereactiondeletechannelid-messageid-emoji-userid-callback)
  - [`.messageReactionsDeleteAll()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#messagereactionsdeleteallchannelid-messageid-callback)
  - [`.userGet()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#usergetuserid-callback)
  - [`.DMCreate()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#dmcreateuserid-callback)
  - [`.channelCreate()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#channelcreateguildid-type-name-callback)
  - [`.channelDelete()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#channeldeletechannelid-callback)
  - [`.guildcommandCreate()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#guildcommandcreateguildid-command-callback)
  - [`.guildcommandEdit()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#guildcommandeditguildid-commandid-commanddata-callback)
  - [`.guildcommandGet()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#guildcommandgetguildid-commandid-callback)
  - [`.guildMemberBan()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#guildmemberbanguildid-userid-deletemessageseconds-reason-callback)
  - [`.guildMemberKick()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#guildmemberkickguildid-userid-reason-callback)
  - [`.guildMembersGet()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#guildmembersgetguildid-callback)
  - [`.guildChannelsGet()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#guildchannelsgetguildid-callback)
  - [`.triggerTypingIndicator()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#triggertypingindicatorchannelid-callback)
  - [`.interactionResponseSend()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#interactionresponsesendinteractionid-interactiontoken-callbacktype-content-callback-components-embeds-tts)
  - [`.interactionResponseEdit()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#interactionresponseeditapplicationid-interactiontoken-content-callback-components-embeds-attachments-files)
  - [`.interactionResponseDelete()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#interactionresponsedeleteapplicationid-interactiontoken-callback)
  - [`.interactionResponseFollowUp()`](https://github.com/chesrowe/GMDiscord/wiki/discordBot()#interactionresponsefollowupapplicationid-interactiontoken-content-callback-components-embeds-attachments-files)
</details>

<details>
<summary><a href="https://github.com/chesrowe/GMDiscord/wiki/Commands">Commands</a></summary>

- [What are application commands?](https://github.com/chesrowe/GMDiscord/wiki/Commands)
- Constructors
  - [`.discordGuildCommand()`](https://github.com/chesrowe/GMDiscord/wiki/Commands)
  - [`.discordCommandOption()`](https://github.com/chesrowe/GMDiscord/wiki/Commands)
</details>

[Handling Gateway Events](https://github.com/chesrowe/GMDiscord/wiki/handling-gateway-events)

<details>
<summary><a href="https://github.com/chesrowe/GMDiscord/wiki/message-components">Message Components</a></summary>

- Constructors
  - [`discordMessageComponentActionRow()`](https://github.com/chesrowe/GMDiscord/wiki/Message-components#discordmessagecomponentactionrowcomponents)
  - [`discordMessageComponentButton()`](https://github.com/chesrowe/GMDiscord/wiki/Message-components#discordmessagecomponentbuttoncustomid-label-style-emoji-url-disabled)
  - [`discordMessageComponentSelectMenu()`](https://github.com/chesrowe/GMDiscord/wiki/Message-components#discordmessagecomponentselectmenutype-customid-options-channeltypes-placeholder-minvalues-maxvalues-disabled)
  -  [`discordMessageComponent()`](https://github.com/chesrowe/GMDiscord/wiki/Message-components#discordmessagecomponenttype-style-label-customid-emoji-url-components-options)

